Welcome to the `Centro Notifiche` wiki. Please feel free to make any changes you want and put it out.

# Index

- [Index](#index)
  - [What This Is](#what-this-is)
  - [What It Does](#what-it-does)
  - [How this works](#how-this-works)
  - [Requirements](#requirements)
  - [Installation](#installation)
  - [File structure](#file-structure)
    - [Secrets](#secrets)
    - [Hub Main](#hub-main)
    - [Hub Alexa](#hub-alexa)
    - [Hub Google](#hub-google)
    - [Hub Build Message](#hub-build-message)
      - [Credits for inspiration and mechanism](#credits-for-inspiration-and-mechanism)
  - [Script Variables](#script-variables)
  - [Alexa](#alexa)
    - [Alexa SSML options](#alexa-ssml-options)
    - [Alexa supported language and Voice](#alexa-supported-language-and-voice)
  - [Google](#google)
  - [License](#license)

&nbsp;

## What This Is

Notification Center is a package for Home Assistant, which works together with the [Notifier][notifier] App in [AppDaemon][appdaemon].

&nbsp;

## What It Does

It is used to send, in one place, text messages (Telegram, Push...),
TTS Google and Alexa, Voip notifications to you and/or your devices such as Pcs, smartphones, pads, etc.

&nbsp;

## How this works

In summary, you send notifications with the script service ( `script.my_notify` ) via variables.
The script creates an event in Home Assistant, with the name " `notifier` " and with all the data set in the variables.
Appdaemon’s Notifier application, which listens to the `notifier` event, distributes text, audio,
and persistent notifications on the various devices based on the received data.
The package must be configured with the secret file,
essential to get the right information and avoid continuous changes in case of future updates.

&nbsp;

## Requirements

Before installing this package, you must install the following requirements.

* [AppDaemon][appdaemon] - [Addon][addon-ad]
* [Notifier][notifier] _([Guida HassioHelp][hh_appdaemon])_
* [Home Assistant Community Store][hacs] _([Guida HassioHelp][hh_hacs])_
* [Person Integration](https://www.home-assistant.io/integrations/person/), [Device tracker platform](https://www.home-assistant.io/integrations/device_tracker/)
* [Sensor Time & Date][timedate]

  <details>
  <summary>Example - Click to expand</summary>

  ```yaml
        sensor:
          - platform: time_date
            display_options:
              - "time"
              - "date"
              - "date_time"
              - "date_time_utc"
              - "date_time_iso"
              - "time_date"
              - "time_utc"
              - "beat"
  ```

  </details>

* [Sensor Workday][workday]
  <details>
  <summary>Example - Click to expand</summary>

  ```yaml
    binary_sensor:
      - platform: workday
        country: IT
        workdays: [mon, tue, wed, thu, fri]
        excludes: [sat, sun, holiday]
        add_holidays:
          - "2021-08-31"
          - "2022-08-31"
          - "2023-08-31"
          - "2024-08-31"
          - "2025-08-31"
  ```

  </details>

* [Packages Folder][packages] _([Guida HassioHelp][hh_packages])_
  <details>
  <summary>Example configuration.yaml- Click to expand</summary>

  ```yaml
    homeassistant:
      packages: !include_dir_named packages
  ```

  </details>

* [Alexa Media Player Custom Component][customalexa]. Only for Alexa device ([wiki!][wikialexa])

&nbsp;

## Installation

1. Download [the last release from the release page][latest].
   * Initialize the download by clicking on the "Source code(zip)" link at the bottom of the [page][latest].
2. Unzip the file you downloaded wherever you prefer.
3. Copy the `packages` folder to the Home Assistant configuration folder (usually `/config/`).
4. Compile the [secret](#secret) file with your data.
5. Restart Home Assistant.
6. Configure your [Lovelace](#lovelace) GUI. [Here][lovelace] some examples and [here][extra] my configuration in yaml mode.

* [Guida Installazione][guida3]
* [Altre info][guida1]
* [Forum][forum]

&nbsp;

## [File structure][package]

In the package folder, you will find all the files you need for the Notification Center to work properly.

```bash
.
└── addons/
└── backup/
├── config/
│   │
│   ├── packages/
│   │   └── centro_notifiche/
│   │       ├── hub_main.yaml
│   │       ├── hub_alexa.yaml
│   │       ├── hub_google.yaml
│   │       └── hub_build_message.yml # <-- DO NOT MODIFY THE .yml EXTENSION
│   │
│   ├── home-assistant.log
│   └── secrets.yaml
└── share/
└── ssl/
```

### [Secrets][secrets_examples]

The file [**secrets.yaml**][secrets] must be created in your Home Assistant configuration directory, if you don’t already have one.

Here are the entries related to the entities present in the package.
[How to compile the Secrets file](./Secrets)

&nbsp;

### [Hub Main][hubmain]

This is the main file needed to create the `notifier` event via the my_notify script ( `script.my_notify` ).
Contains numerous entities, from sensors to calculate the time of day,
to the sensor for DND (Do Not Disturb), to the various switches to control
priority of messages, text, tts, holidays and more.

<details>
<summary>To know all the package entities, use this jinja code in dev-tools templates - Click to expand</summary>

```yaml
{% for state in states if 'package' in state.attributes -%}
{% if 'centro notifiche' in state.attributes.package|lower %}
- {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```

</details>

<details>
<summary>Jinja code to show all HubMain entities - Click to expand</summary>

```yaml
{% for state in states if 'package' in state.attributes -%}
{% if 'centro notifiche' in state.attributes.package|lower
  and 'main' in state.attributes.version|lower %}
- {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```

</details>

&nbsp;

### [Hub Alexa][hubgoogle]

This file contains all the entities used for Alexa.
If you don’t have any Amazon Alexa devices, you can delete it,
saving useless entities in the system.

<details>
<summary>Jinja code to show all HubAlexa entities - Click to expand</summary>

```yaml
{% for state in states if 'package' in state.attributes -%}
{% if 'centro notifiche' in state.attributes.package|lower
  and 'alexa' in state.attributes.version|lower %}
- {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```

</details>

&nbsp;

### [Hub Google][hubgoogle]

This file contains all entities used for Google.
If you don’t have any Google devices, you can delete it,
saving useless entities in the system.

<details>
<summary>Jinja code to show all HubGoogle entities - Click to expand</summary>

```yaml
{% for state in states if 'package' in state.attributes -%}
{% if 'centro notifiche' in state.attributes.package|lower
  and 'google' in state.attributes.version|lower %}
- {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```

</details>

&nbsp;

### [Hub Build Message][hubbuild]

<details>
<summary>Some Examples - Click to expand</summary>

#### Credits for inspiration and mechanism

[Janet (The Good Place) (@Lentron)][lentron]

[Speech Engine (@CCOSTAN)][ccostan]

[Notifications (@mf-social)][mf-social]

[Notification Center (@3vasi0n89)][3vasi0n89]

[my-home-automation (@happyleavesaoc)][happyleavesaoc]

</details>

&nbsp;

## [Script Variables](#script-variables)

```yaml
service: script.my_notify
data:
  <parameter>
```

> Below the `data:` we will enter all the parameters that relate to our notification, including the actual message, if we do not enter any
> parameter but only the `message` the notification center will use all the default settings that we have set in the frontend. I'll leave you a list
> Complete with the parameters and their operation
>
> Always remember that these options override those set by default.

&nbsp;

**N.B.** Valid boolean value can be **1**, **True**, **On**, **Yes** or **0**, **False**, **Off**, **No**, even in lowercase letters.

| Name          | Type        | Default  | Description                                                                                                                |
| ------------- | ----------- | -------- | -------------------------------------------------------------------------------------------------------------------------- |
| title         | string      | None     | Title for text notifications                                                                                               |
| message       | string      | Greeting | Message to be sent. Including build message template.                                                                      |
| target        | -           | None     | Not yet implemented :-/                                                                                                    |
| called_number | string      | default  | Telephone number for [DssVoip][dssvoip] or username/number for [CallMeBot][callmebot].                                     |
| caption       | string      | Message  | Comment accompanying an image. If missing, `message` is used.                                                              |
| html          | bool        | False    | True, format text in HTML instead of markdown.                                                                             |
| image         | string      | None     | The local path of an image to attach to the notification or a url.                                                         |
| link          | string      | None     | A web address to attach to the text notification. Will not be considered by TTS.                                           |
| location      | string      | None     | Send notification only if you are at home (**home**) or away (**not_home**).                                               |
| no_show       | bool        | False    | True, disables persistent notification.                                                                                    |
| notify        | bool/string | default  | The notify service to send the notification. Multiple notification service is allowed, comma-separated. False not to send. |
| priority      | bool        | False    | True, by-pass DND (do not disturb).                                                                                        |
| alexa         | bool/dict   | None     | True, enable Alexa and send the main message. [Other parameters see below in dictionary mode](#alexa).                     |
| google        | bool/dict   | None     | True, enable Google and send the main message. [Other parameters see below in dictionary mode](#google).                   |
| discord       | dict        | None     | All data under [Discord][discord].                                                                                         |
| mobile        | dict        | None     | All data under [Mobile App][mobile_app].                                                                                   |
| pushover      | dict        | None     | All data under [Pushover][pushover].                                                                                       |
| telegram      | dict        | None     | All data under [Telegram][telegram].                                                                                       |
| whatsapp      | dict        | None     | All data under [Whatsapp addon][whatsapp_addon] (whatsapp.send_message).                                                   |

&nbsp;

## [Alexa](#alexa)

| Name               | Type        | Default      | Description                                                                                                   |
| ------------------ | ----------- | ------------ | ------------------------------------------------------------------------------------------------------------- |
| message            | string      | Main message | You can also use message, overwrites the main message anyway and does not pass to the build message template. |
| media_player       | string/list | group        | **entity_id**, **friendly_name** or **both**, for media player, sensor or group. (comma separated list)       |
| volume             | float       | 0.1          | Set the volume to a value between 0 and 1 (e.g. 0.3)                                                          |
| method             | string      | all          | all, speak.                                                                                                   |
| type               | string      | tts          | tts, announce, push, dropin_notification or dropin, it's the same.                                            |
| title              | string      | Main title   | Title for the push service (not valid for dropin notification).                                               |
| push               | bool        | False        | Send a push notification in addition to the tts message.                                                      |
| wait_time          | float       | 3.0          | Estimated time to finish the message before moving on to the next. Value expressed in seconds (e.g. -2 or 8). |
| ssml               | bool        | off          | By-pass switch [SSML][ssml] mode. (see [Alexa SSML options](#alexa-ssml-options))                             |
| notifier           | string      | alexa_media  | Alexa services.                                                                                               |
| media_content_id   | string      | None         | Ex. amzn_sfx_doorbell_chime_01, Alexa. GoodMorning. Play...                                                   |
| media_content_type | string      | None         | sound, sequence, image, TUNEIN, AMAZON_MUSIC, SPOTIFY, APPLE_MUSIC...                                         |
| mode               | bool        | False        | Useful to use as a switch with templates.                                                                     |
| priority           | bool        | False        | By-pass Alexa switch and dnd.                                                                                 |
| event_id           | string      | None         | [Alexa Actions custom skill][alexaactions].                                                                   |

### Alexa [SSML][ssml] options

| Options     | Type   | Default | Description                                                                                           |
| ----------- | ------ | ------- | ----------------------------------------------------------------------------------------------------- |
| audio       | string | None    | Audio file to play.                                                                                   |
| language    | string | it-IT   | The format is xx-XX (e.g. en-GB) see [supported language](#alexa-supported-language-and-voice) table. |
| pitch       | float  | 0.0     | Raise or lower the tone (pitch) of the speech. min value **-33.3** max **50**.                        |
| rate        | float  | 100     | Modify the rate of the speech. min value **20** max **200**.                                          |
| ssml_volume | float  | 0.0     | Change the volume for the speech. min value **-50** max **4.08**.                                     |
| voice       | string | Alexa   | Speak the text with the specified Amazon Polly voice. See supported voice-id table.                   |
| whisper     | bool   | False   | If true, applies a whispering effect to the speech.                                                   |

### Alexa supported language and Voice

<details>
<summary>Table - Click to expand</summary>

| Language             |  Code   | Voice-id                                                     |
| -------------------- | :-----: | ------------------------------------------------------------ |
| Italian              | `it-IT` | Carla, Giorgio, Bianca                                       |
| English US           | `en-US` | Ivy, Joanna, Joey, Justin, Kendra, Kimberly, Matthew, Salli, |
| English Canada       | `en-CA` |                                                              |
| English Australia    | `en-AU` | Nicole, Russell,                                             |
| English UK           | `en-GB` | Amy, Brian, Emma,                                            |
| English India        | `en-IN` | Aditi, Raveena,                                              |
| French France        | `fr-CA` | Chantal,                                                     |
| French Canada        | `fr-FR` | Celine, Lea, Mathieu,                                        |
| German               | `de-DE` | Hans, Marlene, Vicki,                                        |
| Hindi                | `hi-IN` | Aditi,                                                       |
| Japanese             | `ja-JP` | Mizuki, Takumi,                                              |
| Portuguese Brazilian | `pt-BR` | Vitoria, Camila, Ricardo,                                    |
| Spanish US           | `es-US` | Penelope, Lupe, Miguel,                                      |
| Spanish Spain        | `es-ES` | Conchita, Enrique, Lucia,                                    |
| Spanish Mexico       | `es-MX` | Mia                                                          |

</details>

[See Examples Alexa](./Examples-Alexa)

&nbsp;

## [Google](#google)

| Name               | Type        | Default      | Description                                   |
| ------------------ | ----------- | ------------ | --------------------------------------------- |
| message            | string      | Main Message | Alternative message to the main one           |
| media_player       | string/list | selected     | **entity_id** comma separated list.           |
| volume             | float       | None         | Volume with a value between 0 to 1 (e.g. 0.9) |
| media_content_id   | float       | None         | xxxxxxx                                       |
| media_content_type | string      | None         | xxxxxxx                                       |
| mode               | bool        | Optional     | Useful to use as a switch with templates.     |
| priority           | bool        | False        | By-pass Alexa switch and dnd.                 |

[See Examples Google](./Examples-Google)

&nbsp;

## License

MIT

[![N|Solid](https://avatars1.githubusercontent.com/u/24454580?s=400&u=4d6b36443980882e973bccdc4e1a280f7afdffda&v=4)](https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/wiki)

<!-- AppDaemon Reference -->

[notifier]: https://github.com/jumping2000/notifier
[appdaemon]: https://appdaemon.readthedocs.io/en/stable/index.html
[addon-ad]: https://github.com/hassio-addons/repository

<!-- Centro Notifiche Reference -->

[package]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/
[secrets_examples]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/secrets.example
[hubmain]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/centro_notifiche/hub_main.yaml
[hubgoogle]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/centro_notifiche/hub_google.yaml
[hubbuild]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/centro_notifiche/hub_build_message.yml
[automation]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/examples/hub_automations.yaml
[lovelace]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/lovelace/
[extra]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/extra/
[assets]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/assets/
[latest]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/releases/latest
[guida1]: https://hassiohelp.eu/2019/04/18/assistente-personale-e-centro-notifiche/
[guida2]: https://hassiohelp.eu/2019/12/25/notifer/
[guida3]: https://hassiohelp.eu/2020/11/09/centro-notifiche-3-0-appdaemon/

<!-- HassioHElp Reference -->

[hh_appdaemon]: https://hassiohelp.eu/2019/12/23/appdaemon-automazioni-al-massimo/
[hh_hacs]: https://hassiohelp.eu/2019/10/06/hacs-guida-allinstallazione/
[hh_packages]: https://hassiohelp.eu/2018/11/30/package-configurazione/
[forum]: https://forum.hassiohelp.eu/d/481-centro-notifiche-appdaemon-notifier

<!-- Amazon Alexa Reference -->

[amazonsounds]: https://developer.amazon.com/it-IT/docs/alexa/custom-skills/ask-soundlibrary.html
[ssml]: https://developer.amazon.com/it-IT/docs/alexa/custom-skills/speech-synthesis-markup-language-ssml-reference.html#about-ssml
[ssmlaudio]: https://developer.amazon.com/it-IT/docs/alexa/custom-skills/speech-synthesis-markup-language-ssml-reference.html#audio

<!-- Home Assistant Reference -->
[secrets]: https://www.home-assistant.io/docs/configuration/secrets/#using-secretsyaml
[timedate]: https://www.home-assistant.io/integrations/time_date/
[workday]: https://www.home-assistant.io/integrations/workday/
[packages]: https://www.home-assistant.io/docs/configuration/packages/#create-a-packages-folder
[discord]: https://www.home-assistant.io/integrations/discord/
[mobile_app]: https://companion.home-assistant.io/
[pushover]: https://www.home-assistant.io/integrations/pushover/
[telegram]: https://www.home-assistant.io/integrations/telegram/

<!-- Alexa Media Reference -->

[customalexa]: https://github.com/custom-components/alexa_media_player
[wikialexa]: https://github.com/custom-components/alexa_media_player/wiki
[lastalexa]: https://github.com/custom-components/alexa_media_player/wiki#creating-sensorlast_alexa
[alexaactions]: https://github.com/keatontaylor/alexa-actions

<!-- Addons -->

[dssvoip]: https://github.com/sdesalve/hassio-addons/tree/master/dss_voip
[whatsapp_addon]: https://github.com/giuseppecastaldo/ha-addons/tree/main/whatsapp_addon

<!-- Others & Custom Components-->

[callmebot]: https://www.callmebot.com/telegram-call-api/
[hacs]: https://hacs.xyz/


<!-- Template -->

[lentron]: https://community.home-assistant.io/t/janet-the-good-place/38904
[ccostan]: https://github.com/CCOSTAN/Home-AssistantConfig/blob/master/config/script/speech_engine.yaml
[mf-social]: https://github.com/mf-social/Home-Assistant/blob/master/homeassistant/packages/interactive/notifications.yaml
[3vasi0n89]: https://github.com/3vasi0n89/home-assistant-config-files/blob/master/packages/notification_center.yaml
[happyleavesaoc]: https://github.com/happyleavesaoc/my-home-automation/blob/master/homeassistant/packages/briefings.yaml

<!--  ~~barrato~~
[ interrogare alexa vocalmente su micro argomenti (alexa controlla le finestre, alexa controlla i riscaldamenti, etc...)](https://forum.hassiohelp.eu/showthread.php?tid=276&pid=1681#pid1681) -->
