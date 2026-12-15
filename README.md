# Home Assistant Voice Timer Announcement

A Home Assistant automation blueprint that announces finished timers by name or duration through a Linux Voice Assistant (LVA) satellite.

> [!IMPORTANT]
> **Compatibility: [Linux Voice Assistant](https://github.com/OHF-Voice/linux-voice-assistant) satellites only.**
>
> This blueprint relies on the dedicated timer playback architecture introduced in recent Linux Voice Assistant updates.
>
> LVA uses a dedicated `alarm_player` for timer alarms, separate from its `tts_player` and `music_player`. This allows TTS announcements to play through the MPV media player without interrupting an actively ringing timer.
>
> **Traditional ESPHome satellites (ESP32) including the [Home Assistant Voice Preview Edition](https://www.home-assistant.io/voice-pe), do not yet support this behavior.**
> Support for announcing timer names on VPE is being tracked in [ESPHome Voice PE issue #676](https://github.com/esphome/home-assistant-voice-pe/issues/676). Until the necessary playback behavior is implemented, TTS announcements may interrupt or replace the timer's ringing audio.
>
> Support for these satellites depends on future ESPHome timer playback improvements.

## Features

- Announces the timer name when a named timer finishes.
- Announces the duration when a timer has no name.
- Repeats announcements while the timer ringing switch is on.
- Configurable Timer List entity and ringing switch.
- Configurable announcement repeat interval.
- Customizable TTS announcement message.

## Default announcements

| Timer | Announcement |
|---|---|
| Pizza | Pizza timer finished |
| Unnamed, 5 minutes | 5-minute timer finished |
| Unnamed, 1 hour | 1-hour timer finished |

## Requirements

- Home Assistant
- Timer List integration
- Linux Voice Assistant satellite using the latest version
- Assist Satellite integration

## Installation

[![Open your Home Assistant instance and show the blueprint import dialog](https://my.home-assistant.io/badges/blueprint_import.svg)](h[ttps://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FYOUR_GITHUB_USERNAME%2Fhome-assistant-voice-timer-announcement%2Fblob%2Fmain%2Fblueprints%2Fautomation%2FYOUR_GITHUB_USERNAME%2Fvoice_timer_announcement.yaml](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https:%2F%2Fgithub.com%2Fomaramin-2000%2Fha-voice-timer-announcement%2Fblob%2Fmain%2Fvoice_timer_announcement.yaml))

### Manual installation

1. Open the YAML blueprint file on GitHub.
2. Copy its URL.
3. In Home Assistant, go to **Settings → Automations & scenes → Blueprints**.
4. Select **Import Blueprint**, paste the URL, and follow the prompts.

## Configuration

The blueprint allows you to configure:

- Timer List entity
- Timer ringing switch
- Assist satellite
- Announcement repeat interval
- Announcement message template

## License

MIT
