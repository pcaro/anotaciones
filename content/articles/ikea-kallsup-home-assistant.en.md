Title: IKEA Kallsup in Home Assistant: from €5 Bluetooth speaker to voice assistant
Date: 2026-12-21 11:50
Category: Herramientas
Tags: home-assistant, esphome, bluetooth, esp32, ikea, domotica, audio
Slug: ikea-kallsup-home-assistant
Lang: en
featured_image: /images/ikea-kallsup-ha.jpg
Summary: Two ways to bring the €4.99 IKEA Kallsup into Home Assistant: stock via Bluetooth + MPD for TTS notifications, or gutted with an ESP32-S3 and ESPHome as a local voice assistant.

The **IKEA Kallsup** costs **€4.99** and sounds surprisingly decent for that price. Nobody is buying it for its looks (it's a plain plastic cube, though 3D-printed Marshall-style shells exist), but as cheap hardware to get audio into Home Assistant it's hard to beat.

![IKEA Kallsup Bluetooth speaker](/images/ikea-kallsup-ha.jpg)

Depending on how far you want to take it, there are two very different routes.

## 1. The fast route: stock Bluetooth in HA (no soldering)

If you just want TTS announcements or audio playback without opening the case, [Aguacatec's guide](https://aguacatec.es/integrar-altavoces-via-bluetooth-en-ha/) solves it with an add-on. The only requirement is Bluetooth on the host running Home Assistant (built-in or USB dongle; if HA runs in a Proxmox VM, pass the USB device through under *Hardware > Add > USB Device* and reboot).

Add this custom add-on repository in HA:

```text
https://github.com/scyto/ha-bluetooth-audio-manager
```

From there it's four steps:

- Install and start **Bluetooth Audio Manager** (enable the sidebar toggle for `BT Audio`).
- Put the Kallsup into pairing mode and pair it via `Add Device`.
- Open the speaker's `Settings` (three-dot menu), enable **MPD Media Player**, and copy the `Host` identifier.
- Go to *Settings > Devices & Services > Add Integration*, add **Music Player Daemon (MPD)**, and paste that `Host`.

It shows up straight away under *Media* as a target for TTS messages.

## 2. The full route: local voice assistant with ESP32-S3 and ESPHome

If you're willing to open it up and turn it into a proper local smart speaker, [uamphome/ikea_kallsup_voice_assistant](https://github.com/uamphome/ikea_kallsup_voice_assistant) replaces the Kallsup's internals with an **ESP32-S3** running **ESPHome**.

The repo covers two builds:

- **Custom PCB**: includes Gerbers, BOM, and pick-and-place files ready for JLCPCB (you only hand-solder the mic board socket), reusing both the stock speaker and battery. The play button handles play/pause and the Bluetooth button triggers an HA action or fires an `esphome.kallsup_pcb_button` event.
- **Off-the-shelf modules**: an ESP32-S3 + **MAX98357A** amp + **INMP441** I2S mic. Watch the board choice: an ESP32-S3 Super Mini only fits the basic builds (`speaker_only` or `raw_mic`); echo cancellation (`esp_aec`) and noise suppression (`esp_afe`) need more PSRAM, so pick a **Waveshare ESP32-S3-Zero** or a **Seeed Studio XIAO ESP32S3**.

The firmware ships with *"Okay Nabu"* and *"Hey Kallsup"* wake words, plus a Kaggle-ready `microWakeWord` notebook if you want to train your own.

For a €5 speaker: five minutes over Bluetooth if you just want HA to talk, or a neat ESPHome build if you want a local voice satellite.

*Original sources*: [Aguacatec — Integrar altavoces vía Bluetooth en HA](https://aguacatec.es/integrar-altavoces-via-bluetooth-en-ha/) and [uamphome/ikea_kallsup_voice_assistant](https://github.com/uamphome/ikea_kallsup_voice_assistant)
