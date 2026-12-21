Title: IKEA Kallsup en Home Assistant: de altavoz Bluetooth de 5 € a asistente de voz
Date: 2026-12-21 11:50
Category: Herramientas
Tags: home-assistant, esphome, bluetooth, esp32, ikea, domotica, audio
Slug: ikea-kallsup-home-assistant
Lang: es
featured_image: /images/ikea-kallsup-ha.jpg
Summary: Dos formas de integrar el IKEA Kallsup (4,99 €) en Home Assistant: sin abrirlo vía Bluetooth + MPD para avisos TTS, o destripándolo con un ESP32-S3 y ESPHome para convertirlo en asistente de voz.

El **IKEA Kallsup** cuesta **4,99 €** y, por ese precio, suena sorprendentemente decente. Bonito no es (un cubo de plástico sin mucha gracia, aunque hay carcasas 3D estilo Marshall por ahí), pero como hardware barato para meter audio en Home Assistant tiene difícil rival.

![Altavoz Bluetooth IKEA Kallsup](/images/ikea-kallsup-ha.jpg)

Dependiendo de lo que quieras montar, hay dos caminos muy distintos.

## 1. La vía rápida: Bluetooth directo en HA (sin abrirlo)

Si solo lo quieres para avisos por voz (TTS) o reproducir audio sin tocar un soldador, [la guía de Aguacatec](https://aguacatec.es/integrar-altavoces-via-bluetooth-en-ha/) lo resuelve con un add-on. El único requisito es que la máquina donde corre Home Assistant tenga Bluetooth (integrado o dongle USB; si va en una VM de Proxmox, toca hacer passthrough del USB desde *Hardware > Agregar > Dispositivo USB* y reiniciar).

El repositorio a añadir en *Configuración > Aplicaciones > Repositorios* es:

```text
https://github.com/scyto/ha-bluetooth-audio-manager
```

A partir de ahí son cuatro pasos:

- Instalar e iniciar **Bluetooth Audio Manager** (activando el acceso en el panel lateral, `BT Audio`).
- Poner el Kallsup en modo emparejamiento y añadirlo desde `Add Device`.
- Entrar en `Settings` del altavoz (icono de los tres puntos), activar **MPD Media Player** y copiar el identificador de `Host`.
- Ir a *Configuración > Dispositivos y servicios > Añadir integración*, elegir **Music Player Daemon (MPD)** y pegar ese `Host`.

Con eso ya aparece como reproductor en *Medios* listo para recibir mensajes TTS.

## 2. La vía completa: asistente de voz con ESP32-S3 y ESPHome

Si te apetece abrirlo y convertirlo en un altavoz inteligente local de verdad, el proyecto [uamphome/ikea_kallsup_voice_assistant](https://github.com/uamphome/ikea_kallsup_voice_assistant) sustituye la electrónica del Kallsup por un **ESP32-S3** corriendo **ESPHome**.

Hay dos montajes documentados en el repo:

- **Con PCB custom**: incluye los ficheros listos para pedir la placa montada en JLCPCB (solo hay que soldar a mano el conector del micrófono) y reutiliza tanto el altavoz como la batería originales. El botón de play hace play/pause y el de Bluetooth lanza una acción o el evento `esphome.kallsup_pcb_button` en HA.
- **Con módulos sueltos**: un ESP32-S3 + amplificador **MAX98357A** + micrófono I2S **INMP441**. Ojo al elegir placa: un ESP32-S3 Super Mini solo da para los modos básicos (`speaker_only` o `raw_mic`); para cancelación de eco (`esp_aec`) y supresión de ruido (`esp_afe`) hace falta más PSRAM, así que conviene ir a un **Waveshare ESP32-S3-Zero** o un **Seeed Studio XIAO ESP32S3**.

El firmware trae configuradas las wake words *"Okay Nabu"* y *"Hey Kallsup"*, además de un notebook de `microWakeWord` adaptado a Kaggle por si quieres entrenar tu propia palabra de activación.

Por 5 € el altavoz: cinco minutos por Bluetooth si solo buscas que HA hable, o un proyecto muy redondo de ESPHome si te pica el gusanillo del asistente de voz local.

*Fuentes originales*: [Aguacatec — Integrar altavoces vía Bluetooth en HA](https://aguacatec.es/integrar-altavoces-via-bluetooth-en-ha/) y [uamphome/ikea_kallsup_voice_assistant](https://github.com/uamphome/ikea_kallsup_voice_assistant)
