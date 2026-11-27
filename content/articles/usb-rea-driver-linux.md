Title: usb-rea: generar un driver Linux para un gadget USB que solo tiene app de Windows
Date: 2026-11-27
Tags: usb, linux, python, libusb, reverse-engineering, drivers
Slug: usb-rea-driver-linux
Lang: es
Featured_image: /images/usb-rea.png
Summary: usb-rea captura el tráfico de la app de Windows de un dispositivo USB, deduce el protocolo con evidencias y escribe un driver pyusb para Linux.
Category: Linux

Si tienes un cajón con cacharros USB que solo funcionan con una app de Windows (un controlador RGB, la pantalla de un AIO, una lámpara "smart"), el problema es siempre el mismo: la app habla con el dispositivo, el protocolo no está documentado en ningún sitio y en Linux no hay nada. La salida clásica es Wireshark + usbmon + mirar bytes a mano y rezar.

[usb-rea](https://github.com/emirmrkaljevic/usb-rea) hace justo el paso siguiente a Wireshark: lee la captura, deduce la estructura de los comandos y te escribe un informe y un driver `pyusb` funcionando.

![usb-rea en GitHub](/images/usb-rea.png)

## Qué hace exactamente

- Captura tráfico con **usbmon** (Linux) o **USBPcap** (Windows) mientras pulsas cosas en la app del fabricante.
- Tú vas marcando lo que haces (`brightness 0%`, `mode turbo`) y con eso etiqueta los paquetes.
- Infiere constantes, contadores, campos de valor, tablas de lookup y checksums (CRC16, sum8, xor8...).
- Escribe `report.md` con **cada afirmación enlazada al número de frame de Wireshark**, un driver `pyusb` independiente y hasta un disector Lua para Wireshark.
- También arranca como **servidor MCP**, para que un agente lo maneje.

Lo interesante no es que genere código, es que el informe sea verificable: si dice que el byte 6 es un CRC16 Modbus, te da el frame donde se ve.

## Instalación

El README dice `pip install`, pero aquí uso `uv` para todo:

```bash
uv tool install usb-rea
usb-rea --version
```

## Probarlo sin hardware

Hay un modo demo que fabrica una captura sintética y ejecuta todo el pipeline. Es la mejor forma de ver si te sirve antes de pelearte con `usbmon`:

```bash
usb-rea demo --device fan
```

La salida (resumida) es esta:

```
mode         100%  0x5a | counter (+1 per message) | 0x30 | lookup 1→0x11, 2→0x22, 3→0x47 | 0x00 | 0x00 | u16le crc16_modbus(bytes[0:6])
fan          100%  0x5a | counter (+1 per message) | 0x10 | u16be round(value * 1 + 0) | 0x00 | u16le crc16_modbus(bytes[0:6])
color        100%  0x5a | counter (+1 per message) | 0x20 | RGB bytes | u16le crc16_modbus(bytes[0:6])
  color only sent while mode 3: the driver sets it first

handshake (3 messages sent once when the app opens the device):
  1. 5a 00 01 00 00 00 0d 1d -> a5 01 ?? ?? ?? ?? ??
  2. 5a 00 02 38 b4 e6 52 1e 1e -> a5 02 ?? ??
  3. 5a 00 03 01 00 00 5d 65 -> a5 03 01 ??

device replies:
poll 1       7/7  0xa5 | = query byte 2 (0x40) | u16le rpm = raw, seen 800..4011 | u8 temp = raw, seen 35..38 | mode: 0x11 = silent, 0x22 = balanced, 0x47 = turbo
```

Fíjate en el detalle: **"color only sent while mode 3: the driver sets it first"**. Eso no está en ningún byte, es una dependencia de orden entre comandos que ha deducido de la captura. Y en el handshake detecta que el byte 2 de la respuesta ramifica lo que envía después la app.

De ahí salen tres ficheros: `report.md`, `fan_driver.py` y `fan.lua`.

## El flujo real con un dispositivo

Primero, comprobar si alguien ya documentó ese VID:PID. Ahorra la tarde entera:

```bash
usb-rea lookup 1e71:170e
```

```
1e71:170e  NZXT Kraken X (X42, X52, X62 or X72) (NZXT)
  protocol: documented
  - liquidctl: https://github.com/liquidctl/liquidctl/blob/main/liquidctl/driver/kraken2.py (fan/pump duty, lighting, status)
  - OpenRGB: https://github.com/CalcProgrammer1/OpenRGB/blob/master/Controllers/NZXTKrakenController/NZXTKrakenControllerDetect.cpp (RGB lighting)
  note: A matching USB ID alone does not prove your unit speaks the same protocol; check the project's notes.
```

Si no está en la tabla, toca capturar (`usbmon` necesita el módulo cargado y permisos de root):

```bash
sudo modprobe usbmon
usb-rea capture start -o lamp.pcapng
usb-rea mark -m lamp.pcapng.actions.json "brightness 0%"
# ahora cambias la app a 0%
usb-rea mark -m lamp.pcapng.actions.json "brightness 50%"
usb-rea mark -m lamp.pcapng.actions.json "brightness 100%"
usb-rea capture stop
usb-rea report lamp.pcapng -o report.md
usb-rea scaffold lamp.pcapng -o lamp_driver.py
```

Tres valores mínimo por ajuste, si no no puede distinguir un campo lineal de una constante. Si capturas en Windows con USBPcap no hay marcas: le pasas la lista de acciones en orden y parte el tráfico por las pausas.

## Limitaciones que importan

- Está en **alpha** (v0.7.14). Los ajustes lineales pasan una validación leave-one-out; si no aguantan, cae a tabla de lookup y lo dice.
- Las **tablas de lookup solo cubren los valores capturados**. Si el RGB tiene 16 modos y capturaste 3, tienes 3.
- Que el VID:PID coincida no implica el mismo protocolo (hay revisiones de firmware que cambian bytes).
- Enviar paquetes a hardware real es tu problema: `replay` existe pero pide `--yes`.

El proyecto está validado contra protocolos ya documentados por `liquidctl` y `rivalcfg` (recupera el comando de ventilador del Kraken X byte a byte) y contra capturas públicas de Wireshark. El autor pide capturas de dispositivos nuevos en [una discusión del repo](https://github.com/emirmrkaljevic/usb-rea/discussions/1).

## ¿Cuándo tiene sentido?

El caso típico: dispositivo barato, app de Windows fea, cero documentación y ganas de usarlo en Linux sin montar una VM con passthrough. Lo normal en esa situación es dejarlo sin usar, porque la alternativa (escribir el driver a mano después de horas mirando hexadecimales en Wireshark) es demasiado cara. Esto ya te saca el protocolo, y con un poco de vibe coding tienes el dispositivo funcionando en un rato.

Si el udev te da guerra después, recuerda que los dispositivos `hidraw` en Linux necesitan reglas de permisos, como conté en [configurar permisos udev para Vial](/vial-linux-udev).

_Fuente original_: [usb-rea en GitHub](https://github.com/emirmrkaljevic/usb-rea) y [CNX Software](https://www.cnx-software.com/2026/11/27/usb-rea-generates-a-linux-driver-for-your-windows-only-usb-gadget/)
