Title: Flashear un Boyue Likebook a Android 8.1 desde Linux con un parche ELF de 6 bytes
Date: 2026-12-18
Tags: linux, rockchip, android, reverse-engineering, ereader, usb, python
Slug: likebook-android-8-linux-patch
Lang: es
Featured_image: /images/likebook-android-8-linux-patch.jpg
Summary: Cómo arreglar el bloqueo USB de upgrade_tool v2.22 en Linux parcheando 6 bytes del binario ELF para actualizar un Boyue Likebook Muses (RK3368) de Android 6.0.1 a Android 8.1 en 79 segundos sin VM de Windows.
Category: Linux

Tenía un **Boyue Likebook Muses** (`T78D`, SoC Rockchip RK3368, 32 GB de eMMC Samsung, lápiz Wacom EMR, sin microSD) atascado en Android 6.0.1 (`BYRead-V2.3.3-2020042011`). Cada reinicio lo devolvía a chino (`ro.product.locale=zh-CN`) y llevaba un KOReader de 2020 (`v1.4`).

El firmware oficial de Android 8.1 existe desde 2021, pero si buscas cómo flashearlo desde Linux, todos los hilos de MobileRead y [el artículo de Terence Eden sobre el Likebook Ares](https://shkspr.mobi/blog/2021/02/upgrading-the-boyue-likebook-ares-on-linux/) acaban en la misma conclusión: en Linux no funciona, monta una máquina virtual de Windows con `AndroidTool.exe`.

Al final resultó que el bloqueo que lleva cinco años mandando a la gente a Windows se resuelve cambiando **6 bytes** en el binario de Rockchip `upgrade_tool`.

![Comparativa antes y después del parche ELF de 6 bytes en upgrade_tool](/images/likebook-android-8-linux-patch.jpg)

## Primero, no confundir el modelo

Boyue reutilizó casi la misma carcasa en varios lectores con hardware distinto:

- `T78D`: Likebook **Muses** (lápiz Wacom, 32 GB, sin microSD)
- `T80D`: Likebook **Mars** (sin lápiz, con microSD)
- `K78` / `K78W`: Likebook **Ares** (lápiz Wacom, 32 GB, con microSD)

Antes de bajar nada conviene comprobar qué tienes delante con `adb shell getprop ro.product.device` y verificar que la imagen (`update-534.img` en mi caso) trae `ro.product.device=T78D`. Un firmware cruzado aquí te deja un pisapapeles con pantalla de tinta electrónica.

## El muro de los cinco años en Linux

Con las herramientas oficiales de Rockchip en Linux te encuentras con dos callejones sin salida según la versión que uses:

- **`upgrade_tool v1.21`** (la vieja que aparece en guías antiguas) revienta al escribir las imágenes sparse de Android 8.1 (`system.img`, `vendor.img`, `oem.img`) y deja el lector en un bucle infinito de *"erasing"*.
- **`upgrade_tool v2.22`** (SHA-256 `1e5ae18432087dfa7f03704efd9c2a4d383f82edd031850b2ab536a2d22e7cad`) funciona perfecta en todos los comandos de solo lectura (`td`, `rci`, `rfi`, `rsn`, `pl`). De hecho, con ella volqué sin problemas 125 MB de particiones críticas antes de tocar nada, incluida `wbf` (la calibración de onda de la pantalla E-Ink). Pero en cuanto lanzas `uf` para flashear, muere al instante:

```text
Test Device Start
Test Device Success
Check Chip Start
Check Chip Fail
Note:Communication issues,Certainly please check usb,Completely please check device
```

## Qué pasa realmente por el cable USB

La pista estaba en el log que deja la propia herramienta en `~/upgrade_tool/log/Log2026-12-18.txt`. Entre `Test Device Success` y `Check Chip Start` hay un salto exacto de cinco segundos:

```text
12:58:12  Test Device Start
12:58:12  Test Device Success
12:58:17  Error:RKU_Read_EX failed,err=-7
12:58:17  ERROR:ReadCapability-->RKU_ReadCapability failed,err(-4)
12:58:17  Check Chip Start
12:58:22  Error:RKU_Write failed,err=-7
12:58:22  ERROR:CheckChip-->RKU_ReadChipInfo failed,RetCode(-3)
12:58:22  Check Chip Fail
```

La suerte es que `upgrade_tool v2.22` viene **sin strip** (con toda la tabla de símbolos `.symtab` intacta). Pasándole `objdump -d -C` se ve todo en dos minutos:

1. Al ejecutar `uf`, `upgrade_tool` llama a `CRKUsbComm::RKU_ReadCapability(unsigned char*)` (en `0x44e750`, offset de fichero `0x4e750`), que envía el opcode USB CBW `0xAA` de Rockchip y espera 5 segundos (`0x1388` ms) en `libusb_bulk_transfer`.
2. El MiniLoader de Android 6.0 que trae el Boyue no implementa el opcode `0xAA`. Ignora la petición, `libusb` salta por timeout (`err=-7`) y el endpoint bulk del lector queda colgado. El siguiente comando (`CheckChip -> RKU_ReadChipInfo`) ni siquiera puede escribir (`err=-7`, `RetCode(-3)`).
3. El giro absurdo está en la función llamante, `CRKAndroidDevice::ReadCapability()` (en `0x444770`): **ya gestiona un retorno `-4` sin ningún problema** y sigue adelante en modo LBA estándar.

El flasheo no fallaba porque faltase una capacidad en el hardware. Fallaba únicamente porque el paquete `0xAA` salía por el cable y dejaba tieso al MiniLoader.

## El parche de 6 bytes

Si `CRKUsbComm::RKU_ReadCapability` devuelve `-4` nada más entrar, `0xAA` nunca toca el bus USB y el MiniLoader ni se entera. Respetando la instrucción `endbr64` del prólogo (`0x4e750`), solo hay que sobrescribir 6 bytes en el offset `0x4e754` con `b8 fc ff ff ff c3`:

```objdump
000000000044e750 <CRKUsbComm::RKU_ReadCapability(unsigned char*)>:
  44e750: f3 0f 1e fa           endbr64
  44e754: b8 fc ff ff ff        mov    $0xfffffffc,%eax   ; -4 (no soportado)
  44e759: c3                    ret
```

He dejado el parcheador en Python puro (sin dependencias externas, lee directamente el ELF64 y busca `_ZN10CRKUsbComm18RKU_ReadCapabilityEPh` en `.symtab`) junto con la guía paso a paso en [github.com/pcaro/likebook-linux-flash](https://github.com/pcaro/likebook-linux-flash). No alojo binarios propietarios ni firmwares, solo el parcheador y las reglas.

```bash
python3 patch_upgrade_tool.py ./upgrade_tool ./upgrade_tool_nocap
```

## Dos trucos de Linux que ahorran disgustos

**Regla udev para el reinicio a mitad del flasheo**: tras escribir el nuevo MiniLoader (`Download IDB`), el lector se reinicia y vuelve a enumerarse en USB durante `Wait For Loader`. Si ejecutas sin root o con permisos temporales, ahí se te corta el flasheo. Como ya comenté con [los permisos udev para Vial](/vial-linux-udev), lo limpio es dejar una regla en `/etc/udev/rules.d/99-rockchip.rules`:

```text
SUBSYSTEM=="usb", ATTR{idVendor}=="2207", MODE="0666", TAG+="uaccess"
```

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=usb --attr-match=idVendor=2207
```

**Desatascar un Loader colgado sin reiniciar**: si antes probaste el `upgrade_tool` sin parchear y el endpoint USB ya se quedó bloqueado (`Test Device Fail!`), no hace falta forzar el apagado del lector. Un `ioctl` con `USBDEVFS_RESET` (`21780`) desde Python resetea el dispositivo en caliente:

```bash
DEV=$(lsusb | awk '/2207:/ {printf "/dev/bus/usb/%s/%s", $2, substr($4,1,3)}')
python3 -c "import fcntl, os; fd = os.open('$DEV', os.O_WRONLY); fcntl.ioctl(fd, 21780, 0); os.close(fd)"
```

## El flasheo real: 79 segundos

Con el lector en modo Loader (`adb reboot bootloader`), primero comprobé que `rcb` fallaba al instante sin colgar el siguiente `td` y volqué las particiones críticas (`lba0_loader_param`, `wbf`, `resource`, `kernel`, `boot`, `recovery`). Después, a por la imagen:

```bash
./upgrade_tool_nocap uf update-534.img
```

El log habla solo. Cero segundos de espera en `ReadCapability`, `Check Chip Success` inmediato y las diez particiones de Android 8.1 escritas del tirón entre las `13:11:26` y las `13:12:45` desde Ubuntu 24.04 (Slimbook OS 24):

```text
13:11:26  Test Device Success
13:11:26  ERROR:ReadCapability-->RKU_ReadCapability failed,err(-4)
13:11:26  Check Chip Start
13:11:26  Check Chip Success
13:11:26  INFO:CS(1)  (29856MB)  (SAMSUNG)
13:11:26  Download IDB Start
13:11:29  Download IDB Success
13:11:29  Reset Device Success
13:11:31  Wait For Loader Success
13:11:31  Download Firmware Start
13:11:31  ERROR:ReadCapability-->RKU_ReadCapability failed,err(-4)
13:11:31  INFO:Start download image,total=3305184300,band=64,DirectLBA=0,First4Access=0,Gpt=0,Env=0
...
13:12:45  Download Firmware Success
```

En **79 segundos** arrancó en Android 8.1 (`BYRead-V3.0.4-2021012818`). Desde ahí, copia del `update.zip` final por ADB y actualización local hasta `BYRead-V3.1.1-2021081711`:

```bash
adb push Muses-V3.1.1-update-712.zip /storage/emulated/0/update.zip
```

El número de serie (`T78DACT219100128`) y la partición `wbf` quedaron intactos, el idioma español (`es-ES`) por fin aguanta los reinicios y KOReader pasó de la versión de 2020 a `v2026.07.1`. Todo sin tocar Windows.

_Repositorio_: [pcaro/likebook-linux-flash](https://github.com/pcaro/likebook-linux-flash) · _Contexto previo_: [Upgrading the Boyue Likebook Ares on Linux (Terence Eden)](https://shkspr.mobi/blog/2021/02/upgrading-the-boyue-likebook-ares-on-linux/)
