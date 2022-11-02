Welcome to the `Centro Notifiche` wiki! Please feel free to make any changes you want and put it out.

# Index

* [What This Is](#what-this-is)
* [What It Does](#what-it-does)
* [How this works](#how-this-works)
* [Requirements](#requirements)
* [How to install](#Installation)
* [File](#file)
  * [Secret (Configuration)](#secret)
  * [HUB Main](#hub-main)
  * [HUB Alexa](#hub-alexa)
  * [HUB Google](#hub-google)
  * [HUB Build Message](#hub-build-message)
* [Variables Event Hub (script.my_notify)](#variables)
  * [Alexa](#alexa)
    * [Supported Language & Voice](#alexa-supported-language-and-voice)
    * [Examples](#examples-alexa)
  * [Google](#google)
    * [Examples](#examples-google)
  * [Mobile](#mobile)
    * [Examples](#examples-mobile)
  * [Discord](#discord)
  * [Notify](#notify)
    * [Examples](#examples-notify)
* [Lovelace](#lovelace)
* [Utility](#utility)
  * [Sensor Home Assistant Start](#sensor-home-assistant-start)
* [Automations Examples](#automations-examples)
  * [Start, stop, restart](#start)
  * [Login attempts failed](#login)
  * [Google Auto Volume](#volume)
* [Scripts Examples](#scripts-examples)
* [Configuration.yaml Examples](#configuration-yaml-examples)
* [FAQ](#FAQ)

&nbsp;
&nbsp;

# New Features

* Alexa - Added automatic SSML. - Ability to use entity_id, friendly_name or both for the media_player option. - Mobile Push and Dropin notification (not work during dnd mode).
* Added support for multimedia content (used media_extractor component for Google).
* Added management of Whatsapp messages. ([How to configure it](https://www.callmebot.com/blog/free-api-whatsapp-messages/))
* Added HTML management in Telegram messages.

* Improvments in menagement of companion app messages: it's possible to send images, TTS messages and more
* Added management of Email, Pushover and Pushbullet messages
* Initial support of Discord messages
* Google Home: added "beta" resume stream function after TTS
* Actionable Notifications with Companion app and Telegram (BETA)
* Messages to multiple notification service

&nbsp;

# What This Is

Notification Center is a package for Home Assistant, which works together with the [Notifier][notifier] App in [AppDaemon][appdaemon].

&nbsp;

# What It Does

It is used to send text messages (Telegram, Push...),
TTS Google and Alexa, Voip notifications to you and/or your devices such as Pcs, smartphones, pads, etc.

&nbsp;

# How this works

In summary, you send notifications with the script service ( `script.my_notify` ) via variables.
The script creates an event in Home Assistant, with the name " `HUB` " and with all the data set in the variables.
Appdaemon’s Notifier application, which listens to the HUB event, distributes text, audio,
and persistent notifications on the various devices based on the received data.
The package must be configured with the secret file,
essential to get the right information and avoid continuous changes in case of future updates.

&nbsp;

# Requirements

Before installing this package, you must install the following requirements.

* [AppDaemon][appdaemon] - [Addon][addon-ad]
* [Notifier][notifier] _([Guida HassioHelp][hh_appdaemon])_
* [Home Assistant Community Store][hacs] _([Gudia HassioHelp][hh_hacs])_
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

# Installation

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

# [File][package]

In the package folder, you will find all the files you need for the Notification Center to work properly.

## [Secret][secret]

The file '**secrets.yaml**' must be created in the folder 'packages'.
Here are the entries related to the entities present in the package.

<details>
<summary>How to compile the secret file - Click to expand</summary>

* ### Section 1

#### In this section there are entities read by Home Assistant

#### Input Select `Notify` [Required]

  > For text notifications to use as Default.<br>
  > Enter your text notification services with SERVICE_NAME ( `object_id` see notes at the end)
  > E.g. notify.nome_del_notificatore will be either "Name del notificatore" or "Name Del notificatore"
  > notify.geronimo will be "Geronimo", notify.family will be "Family", notify.telegram will be "Telegram"
  > motify.telegram_caio will be "Telegram Caio" or "TELEGRAM CAIO" or "TELEGRAM Caio" (case insensitive).

```yaml
  # (Ref. `input_select.text_notify` in `hub_main.yaml` file)
  text_notify_hub:
    - Telegram
    - News
    - Pushover
    - Android
    - Pushbullet
    - Test Nome NOTIFICA
    - Mobile App Oneplus 5t
    - Mobile App Oneplus A5010
  ```

#### Input Select `Alexa` Media Player

  > Media Player Alexa to use as Default.
  > Enter your 'media_player' and/or 'group' and/or Sensor devices with `friendly_name` .
  > NB: If you do not have Alexa devices, you can delete the file `hub_alexa.yaml` and the code below.

```yaml
  # (Ref. `input_select.notification_media_player_alexa` in `hub_alexa.yaml`)
  notification_media_player_alexa_hub:
    - Sala
    - Studio
    - Echo Dot di Caio
    - Gruppo Alexa
    - Last Alexa
  ```

#### Input Select `Google` Media Player

  > Media Player Google to use as Default.
  > Enter your 'media_player' and/or 'group' and/or Sensor devices with the `friendly_name` .
  > NB: If you do not have Google devices, you can delete the file `hub_google.yaml` and the code below.

```yaml
  # (Ref. `input_select.notification_media_player_google` in `hub_google.yaml`)
  notification_media_player_google_hub:
    - Red
    - Black
    - Black2
    - Gruppo Casa
    - Gruppo Google
    - Gruppo Google Notte
  ```

* ### Section 2

  **In this section there are other services read by the Notifier app**
  **NB: These options can be commented, deleted or set with `Null` if not used**

  > Data should be entered in the following way: <br>
  > SERVICE: SERVICE*NAME ( `object_id` see notes at the end) or SERVICE PARAMETER
  > Examples: <br>
  > the service " `tts.google_say` " will be set thus **`tts_google: google_say`**<br>
  > the service " `tts.google_translate_say` " (\_default*) **`tts_google: tts.google_translate_say`**
  > Each service uses different names and parameters and according to your configuration in configuration.yaml
  > Check your services, for each I have also included the link for configuration and/or information

  [TTS Integration][tts] - [Google Translate][gtranslate]

```yaml
  # Services
  tts_google: google_translate_say # or google_say or as you called the service.
  ```

  Google Assistant Addon - ([@AndBobsYourUncle][gassistant1]) ~ ([@marcelveldt][gassistant2]) ~ ([@Apipa169][gassistant3])

```yaml
  notify_google: google_assistant
  ```

  [Google Cloud][googlecloud]

```yaml
  tts_google_cloud: google_cloud_say
  ```

  [ReversoTTS component for HomeAssistant][reverso]

```yaml
  reverso_tts: reversotts_say
  ```

  [Dss Voip Notifier by @sdesalve][dssvoip] ([Gudia HassioHelp](https://hassiohelp.eu/2019/08/28/ricevere-chiamate-da-homeassistant-dss-voip-notifier/))

```yaml
  sip_server_name: fritz.box:5060
  ```

* ### NOTE

  > entity_id - domain - [object_id][stateobj] - friendly_name
  > For example, a device tracker of the type `device_tracker.oneplus_a5010` is thus subdivided
  >
  >

```yaml
  > device_tracker.oneplus_a5010
  > \____________/.\___________/
  > ^       ^       ^
  > |       |       |
  > domain +  dot  + object_id = entity_id (device_tracker.oneplus_a5010)
  > ```

  >
  > Format: `domain>. object_id>` . Example: light.kitchen is an entity_id. Normally the dot identifies an entity_id.
  > It is often confused with the "name" of the entity `object_id>` and the descriptive name `friendly_name`

  > A descriptive name is something that a human being can easily read and remember ; O)
  > instead of a numerical code or address and/or identifier.
  > An entity_id that corresponds to " `light.kitchen` " may have as its descriptive name " `Chandelier Kitchen` "
  > and as the name of the entity_id (better known as the object ID) " `kitchen` ".
  > entity_id must always be written in lowercase, with the underscore instead of space and the point of division between domain and object.

  Lists can be written in one of the following ways:

  

```yaml
  # Modo 1
  notification_media_player_alexa_hub: [
    "Sala",
    "Studio",
    "Gruppo Alexa",
    "Last Alexa"
  ]

  # Modo 2
  notification_media_player_alexa_hub:
    - Sala
    - Studio
    - Gruppo Alexa
    - Last Alexa
  ```

  </details>

## [Hub Main][hubmain]

This is the main file needed to create the HUB event via the my_notify script ( `script.my_notify` ).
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

## [Hub Alexa][hubgoogle]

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

## [Hub Google][hubgoogle]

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

## [Hub Build Message][hubbuild]

<details>
<summary>Some Examples - Click to expand</summary>

#### Credits for inspiration and mechanics

[Janet (The Good Place) (@Lentron)][lentron]

[Speech Engine (@CCOSTAN)][ccostan]

[Notifications (@mf-social)][mf-social]

[Notification Center (@3vasi0n89)][3vasi0n89]

[my-home-automation (@happyleavesaoc)][happyleavesaoc]

</details>

&nbsp;

# Variables

> Always remember that these options override those set by default (UI)
>
> Below the `data:` we will enter all the parameters that relate to our notification, including the actual message, if we do not enter any
> parameter but only the `message` the notification center will use all the default settings that we have set in the frontend. I'll leave you a list
> Complete with the parameters and their operation

| Options       | Type           | Requirement | Default                           | Description |
| ------------- | -------------- | ----------- | --------------------------------- | ----------- |
| message       | string         | Required    |                                   | Message to be sent. |
| title         | string         | Optional    | None                              | Title for text notifications |
| [Notify](#notify) | string<br>bool | Optional    | input_select<br>text_notify       | **0**, **False**, **Off**, **No**<br>does not send the text notification.<br>**Notify name or entity_id** <br> send notification to a device other than the default one. <br> Multiple notification service is allowed |
| caption       | string         | Optional    | Message                           | Text other than `message` |
| image         | string         | Optional    |                               | The file to attach to message or remote path to an image. |
| link          | string         | Optional    |                               | Add link in text notification [Example HassioHelp](https://hassiohelp.eu/). |
| called_number | int            | Optional    | input_text<br>phone_called_number | telephone number [DssVoip][dssvoip]<br>username o number [CallMeBot][callmebot]<br>if different from default. |
| priority      | bool           | Optional    | False                             | **1**, **True**, **On**, **Yes**<br>by-pass DND (do not disturb) and all switches or booleans. |
| no_show       | bool           | Optional    | False                             | **1**, **True**, **On**, **Yes**<br>disables persistent notification. |
| location      | string         | Optional    | All                               | **home**: send notification only if at home. <br> **not_home**: send notification only if you are away from home. |
| [Alexa](#alexa)         | bool/dict      | Optional    | False                             | **1**, **True**, **On**, **Yes**<br>enable alexa and send the main message.<br>[Other parameters see below in dictionary mode](#alexa) |
| [Google](#google)        | bool/dict      | Optional    | False                             | **1**, **True**, **On**, **Yes**<br>enable google and send the main message.<br>[Other parameters see below in dictionary mode](#google) |
| [Mobile](#mobile)        | dict           | Optional    | False                             | **All data under**<br>[Mobile App](https://companion.home-assistant.io/) |
| [Discord](#discord)        | dict           | Optional    | False                             | **All data under**<br>[Discord](https://www.home-assistant.io/integrations/discord/) |

&nbsp;

# [Alexa](#alexa)

| Options               | Type   | Requirement | Default                                         | Description |
| --------------------- | ------ | ----------- | ----------------------------------------------- | ----------- |
| mode                  | bool   | Optional    | False                                           | **1**, **True**, **On**, **Yes**<br>Useful to use as a [switch](#how-to-use-mode) with templates. |
| message_tts / message | string | Optional    | Main message                                    | For alexa you can also use message instead of message_tts<br>overwrites the main message anyway and does not pass to the build message template. |
| media_player          | string | Optional    | input_select<br>notification_media_player_alexa | **entity_id**,**friendly_name** or both, <br>for media player, sensor or group.<br>(es. Last Alexa, Studio, media_player.sala)                   |
| volume                | float  | Optional    | None                                            | Set the volume to a value between 0 and 1 (e.g. 0.3)                                                                                             |
| method                | string | Optional    | input_select<br>default_alexa_method            | all, speak                                                                                                                                       |
| type                  | string | Optional    | input_select<br>default_alexa_type              | tts, announce, push, dropin, dropin_notification                                                                                                 |
| title                 | string | Optional    | None                                            | Title for the push service (not valid for dropin notification)                                                                                   |
| push                  | bool   | Optional    | False                                           | **1**, **True**, **On**, **Yes**<br>Send a push notification in addition to the tts message                                                      |
| wait_time             | float  | Optional    | input_number<br>tts_wait_time                   | Estimated time to end the message before moving on to the next.<br>Value expressed in seconds (e.g. -2 or 8)                                     |
| ssml_switch           | bool   | Optional    | input_boolean<br>alexa_ssml                     | **1**, **True**, **On**, **Yes**<br>By-pass switch SSML. Turn on or off ssml [SSML][ssml] mode                                                   |
| audio                 | string | Optional    | None                                            | Audio file to play. [see below examples Alexa](#examples-alexa)                                                                                  |
| language              | string | Optional    | input_select<br>language                        | The format is xx-XX (e.g. en-GB) see [supported language](#alexa-supported-language-and-voice) table                                             |
| rate                  | float  | Optional    | input_number<br>alexa_prosody_rate              | min value **20** max **200**                                                                                                                     |
| pitch                 | float  | Optional    | input_number<br>alexa_prosody_pitch             | min value **-33.3** max **50**                                                                                                                   |
| ssml_volume           | float  | Optional    | input_number<br>alexa_prosody_volume            | min value **-50** max **4.08**                                                                                                                   |
| voice                 | string | Optional    | input_select<br>alexa_voice                     | See supported voice-id table                                                                                                                     |
| whisper               | bool   | Optional    | False                                           | **1**, **True**, **On**, **Yes**<br>whispers                                                                                                     |
| notifier              | string | Optional    | alexa_media                                     | Alexa services                                                                                                                                   |
| media_content_id      | string | Optional    | None                                            | Es. amzn_sfx_doorbell_chime_01, Alexa. GoodMorning. Play                                                                                           |
| media_content_type    | string | Optional    | None                                            | sound, sequence, image, TUNEIN, AMAZON_MUSIC, SPOTIFY, APPLE_MUSIC ...                                                                           |

## Alexa supported language and Voice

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

## Examples Alexa

<details>
<summary>How to use parameters - Click to expand</summary>

### Activate alexa and send a custom message only for Alexa

```yaml
service: script.my_notify
data:
  alexa:
    message_tts: Speak only Alexa
```

### (Alexa Boolean option) Activate Alexa and send the same message as the text notifications

```yaml
service: script.my_notify
data:
  message: Primary message for text notifications.
  alexa: True
```

### You can use wait_time to increase the pause between messages

```yaml
service: script.my_notify
data:
  alexa:
    wait_time: 1
    push: true
    title: Segnale Orario
    message: >
      Cucù! Sono le {{now().strftime("%H:%M")}},  accipicchia!
    audio: soundbank://soundlibrary/foley/amzn_sfx_clock_ticking_01
```

### Send a sound from home assistant ([Note the following requirements and limitations][ssmlaudio])

The file used for this test can be found in the [sounds folder][assets]

```yaml
service: script.my_notify
data:
  alexa:
    message: test
    audio: https://YOURDOMAIN.duckdns.org/local/comic.mp3
```

### In this example, you need the [sensor.last_alexa](#Utility) and see [Amazon Sounds][amazonsounds]

```yaml
service: script.my_notify
data:
  alexa:
    message_tts: "Attenzione! Allerta Temporali"
    media_player: Last Alexa
    audio: >
      <audio src="soundbank://soundlibrary/weather/thunder/thunder_01"/>
```

### Send tts and push message at the same time

```yaml
service: script.my_notify
data:
  alexa:
    message_tts: Alpha one-two, this is X-ray two-three, ROGER, OUT
    push: true
```

### How to use language and voice-id

```yaml
service: script.my_notify
data:
  alexa:
    message: "Houston, we have a problem! "
    language: en-US
    voice: Matthew
```

```yaml
service: script.my_notify
data:
  alexa:
    message: "Houston, we have a problem, here!"
    language: en-US
    voice: Joey
```

### How to use prosody and whisper

```yaml
service: script.my_notify
data:
  alexa:
    message: >
      Parlo piano e a bassa voce. Sono le 11 Buonanotte e sogni d'oro!
    whisper: true
    rate: 80
    ssml_volume: 4.1
    type: tts
    volume: 0.4
```

### For now, the media content is out of the message queue. There is no way to know the duration or the end of the playback

```yaml
service: script.my_notify
data:
  alexa:
    media_content_id: Alexa.GoodMorning.Play
    media_content_type: sequence
    media_player: studio, last alexa
```

```yaml
service: script.my_notify
data:
  alexa:
    media_content_id: Alexa.FlashBriefing.Play
    media_content_type: sequence
    notifier: alexa_media_sala
```

</details>

&nbsp;

# [Google](#google)

| Options            | Type   | Requirement | Default                                          | Description                                                                                       |
| ------------------ | ------ | ----------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| mode               | bool   | Optional    | Optional                                         | **1**, **True**, **On**, **Yes**<br>Useful to use as a [switch](#how-to-use-mode) with templates. |
| message_tts        | string | Optional    | Message                                          | Alternative message to the main one                                                               |
| media_player       | string | Optional    | input_select<br>notification_media_player_google | **entity_id** (comma separated list).                                                             |
| volume             | float  | Optional    | None                                             | Volume with a value between 0 to 1 (e.g. 0.9)                                                     |
| media_content_id   | float  | Optional    | None                                             | xxxxxxx                                                                                           |
| media_content_type | string | Optional    | None                                             | xxxxxxx                                                                                           |

## Examples Google

<details>
<summary>How to use parameters - Click to expand</summary>

### (Google Boolean option) Activate `google:` TTS and send the same message as the text notifications

```yaml
service: script.my_notify
data:
  message: Message for text and google
  google: true
```

### (Google Dictonary options) Send a custom message for multiple Google player and set volume

```yaml
service: script.my_notify
data:
  google:
    message_tts: test more Google.
    media_player: media_player.red,media_player.black2
    volume: 0.5
```

### Send separate messages for TTS and Text notifications

```yaml
service: script.my_notify
data:
  notify: telegram
  message: Message only for telegram
  google:
    message_tts: Message only for Google.
    media_player: media_player.red
    volume: 0.6
```

### Activate `google:` and send a custom message only for Google

```yaml
service: script.my_notify
data:
  notify: 0
  google:
    message_tts: Speek only Google.
    volume: 0.6
```

```yaml
service: script.my_notify
data:
  notify: 0
  message: Speek only Google.
  google: true
```

</details>

&nbsp;

# [Mobile](#mobile)

## Examples Mobile

<details>
<summary>How to use parameters - Click to expand</summary>

### Mobile notification with TTS - Mode 1

```yaml
service: script.my_notify
data:
  title: Attenzione casa a fuoco
  message: Prova tts App
  notify: mobile_app_claudio # CHANGE ME
  call_no_annuncio: 1
  mobile:
    tts: true
    ttl: 0
    priority: high
    media_stream: alarm_stream
```

### Mobile notification with TTS - Mode 2

```yaml
service: script.my_notify
data:
  title: Attenzione casa a fuoco
  message: Prova tts App
  notify: mobile_app_claudio # CHANGE ME
  call_no_annuncio: 1
  mobile:
    tts_text: Prova TTS casa a fuoco
    ttl: 0
    priority: high
    media_stream: alarm_stream
```

### Mobile critical notification

```yaml
service: script.my_notify
data:
  title: Attenzione
  message: 'Attenzione casa a fuoco'
  notify: mobile_app_XXX # CHANGE ME
  mobile:
    ttl: 0
    priority: high
    media_stream: alarm_stream
```

### Mobile actionable notifications

```yaml
service: script.my_notify
data:
  title: Attenzione
  message: 'Attenzione casa a fuoco'
  notify: mobile_app_XXX # CHANGE ME
  mobile:
    actions:
      - action: "ALARM" # The key you are sending for the event
        title: "Sound Alarm" # The button title
```

</details>

&nbsp;

# [Discord](#discord)

&nbsp;

# [Notify](#notify)

## Examples Notify

<details>
<summary>How to use parameters - Click to expand</summary>

### Multiple notification (friendly name)

```yaml
service: script.my_notify
data:
  title: Attenzione
  message: 'Attenzione casa a fuoco'
  notify: mobile app mi 9, telegram # CHANGE ME
```

### Multiple notification (entity_id)

```yaml
service: script.my_notify
data:
  title: Attenzione
  message: 'Attenzione casa a fuoco'
  notify: notify.mobile_app_mi_9, notify.telegram # CHANGE ME
```

### Image + Multiple notification

```yaml
service: script.my_notify
data:
  title: Test Data
  message: 'Invio immagine'
  notify: notify.mobile_app_claudio, telegram # CHANGE ME
  call_no_annuncio: 1
  image: >-
    https://hassiohelp.eu/wp-content/uploads/2020/11/Notifer-3.0-00-2-2048x1451.jpg
```

</details>

&nbsp;

# [Lovelace][lovelace]

## Create a card Lovelace with the help of jinja in dev-tools (for example the card for Alexa)

```yaml
type: entities
title: Alexa
entities:
{%- for state in states -%}
{% if 'centro notifiche' in state.attributes.package|lower and 'alexa' in
state.attributes.version|lower%}
  - entity: {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```

&nbsp;

# Utility

Here you find other sensors that are not strictly related to the package, but which I use in some example automations.

<details>
<summary>Click to expand</summary>

## Sensor Home Assistant Start

```yaml
sensor:
  - platform: command_line
    name: HA Start
    command: grep -m1 'Home Assistant initialized' home-assistant.log | awk '{ print $6, $7, $8, $9, $10 }'
############################################################################

## In order to use sensor.ha_start, set the info logs in this way

############################################################################
logger:
  default: warn
  logs:
    homeassistant.bootstrap: info
```

## [Sensor Last Alexa][lastalexa]

```yaml
# Old and Classic Last Alexa sensor
- platform: template
  sensors:
    last_alexa:
      value_template: >
        {{ states.media_player | selectattr('attributes.last_called','eq',True) | map(attribute='entity_id') | first }}

# Sensor Last Alexa based on the group.media_player_alexa (see hub extra)
- platform: template
  sensors:
    last_alexa:
      value_template: >
        {{ expand(states.group.media_player_alexa) | selectattr('attributes.last_called','eq',True) | map(attribute='entity_id') | first }}
```

</details>

&nbsp;

# [Automations Examples][automation]

## Start

<details>
<summary>Click to expand</summary>

```yaml
automation:
  #----------------------------------------------------------------------------------------------------#
  # Home Assistant Start/Final Write/Close/Stop/Restart
  #----------------------------------------------------------------------------------------------------#
  - alias: Home Assistant Start Stop Hub
    description: "Notification Home Assistant Start/Final Write/Close/Stop/Restart"
    initial_state: true
    mode: queued
    max_exceeded: silent
    trigger:
      - platform: homeassistant
        event: start
      - platform: homeassistant
        event: shutdown
      - platform: event
        event_type: homeassistant_final_write
      - platform: event
        event_type: homeassistant_close
      - platform: event
        event_type: call_service
        event_data:
          domain: homeassistant
          service: restart
    variables:
      notification_service: "{{states('input_select.text_notify')|replace(' ','_')|lower}}"
    action:
      - variables:
          title: '{{trigger.description|regex_replace(find="\W|_|event", replace=" ")|trim|capitalize}}'
          time: "{{(now().time()|string)[:-4]}}"
          icon: >
            {% if 'stop' in title %}🛑
            {% elif 'final' in title %}🛡️
            {% elif 'close' in title %}⛔
            {% elif 'start' in title %}👍
            {% else %}📞
            {% endif %}
      - choose:
          - conditions: "{{title is defined}}"
            sequence:
              - service: "notify.{{notification_service}}"
                data:
                  title: "{{icon}} {{title}}"
                  message: |
                    ➡️ {{time}}
              - choose:
                  - conditions: "{{'start' in title}}"
                    sequence:
                      - service: homeassistant.update_entity
                        entity_id: sensor.ha_start
                      - wait_for_trigger:
                          - platform: state
                            entity_id: sensor.centro_notifiche
                            to: "on"
                        timeout: 60
                        continue_on_timeout: true
                      - service: script.my_notify
                        data:
                          title: "HomeAssistant Start!"
                          notify: "{{notification_service}}"
                          message: |
                            Centro Notifiche operativo! 👍
                            {{states('sensor.ha_start')}}
                          alexa:
                            message_tts: &tts_start >-
                              Il sistema è operativo!.
                            voice: Giorgio
                            type: tts
                          google:
                            message_tts: *tts_start
        default:
          - service: "notify.{{notification_service}}"
            data:
              message: " DEFAULT: {{icon}} {{title}}"
```

</details>

## Login

<details>
<summary>Click to expand</summary>

```yaml
---
#----------------------------------------------------------------------------------------------------#
# Login attempts failed
#----------------------------------------------------------------------------------------------------#
- alias: "Accesso fallito"
  description: "Notification Message Too many login attempts"
  mode: queued
  initial_state: true
  trigger:
    - platform: state
      entity_id: persistent_notification.http_login
  condition: "{{trigger.to_state.state != 'None' and trigger.to_state.entity_id is defined}}"
  action:
    - service: script.my_notify
      data:
        title: "⛔ Home Assistant Accesso Fallito. "
        message: "Tentativo di accesso o richiesta con autenticazione non valida."
        priority: 1
        notify: alert
        alexa:
          message_tts: &tts_login "Attenzione. Home Assistant Accesso Fallito"
        google:
          message_tts: *tts_login
        link: >-
          {% set message = state_attr('persistent_notification.http_login','message') %}
          {{'http://www.ip-tracker.org/locator/ip-lookup.php?ip=' ~ message.split('from ')[1] if message }}
```

</details>

## Volume

<details>
<summary>Click to expand</summary>

```yaml
---
#----------------------------------------------------------------------------------------------------#
# Google Auto Volume
#----------------------------------------------------------------------------------------------------#
- alias: Auto Volume Hub
  mode: queued
  initial_state: true
  trigger:
    - platform: state
      entity_id: sensor.period_of_day_volume
    - platform: homeassistant
      event: start
  action:
    - variables:
        volume: "{{states('sensor.period_of_day_volume')|float}}"
    - service: media_player.volume_set
      data:
        entity_id: all
        volume_level: "{{(volume|round(2))/100}}"
    - service: input_number.set_value
      data:
        entity_id:
          - input_number.intercom_message_volume
          - input_number.default_restore_volume
        value: "{{volume}}"
```

</details>

&nbsp;

# Scripts Examples

## Alarm Control Panel

```yaml
script:
  centro_notifiche_alexa_test:
    alias: "Centro Notifiche Alexa Test"
    sequence:
      - variables:
          my_variable: >
            {% if is_state('alarm_control_panel.home_alarm', 'triggered') 
            and is_state('input_boolean.allarme_silenzioso', 'off')-%}
            1 {% else -%} 0 {%- endif %}
      - service: script.my_notify
        data:
          message: "Alert"
          "{{'alexa' if my_variable else ''}}":
            message: "Houston, we have a problem! "
            language: en-US
            voice: Matthew
```

## How to use `mode`

```yaml
script:
  centro_notifiche_test:
    alias: "Centro Notifiche: Test"
    sequence:
      - variables:
          vocale: >-
            {{is_state('switch.shelly_shsw_25_c48c2b_2', 'on')}}
      - service: script.my_notify
        data:
          call_no_annuncio: 1
          title: test 2
          message: >-
            messaggio con audio condizionato
          alexa:
            mode: "{{vocale}}"
            message_tts: >-
              test 2 messaggio con audio condizionato
            type: announce
            media_player: last alexa
```

&nbsp;

# Configuration yaml Examples

<details>
<summary>Configuration.yaml - Click to expand</summary>

## TTS

```yaml
tts:
  - platform: google_translate
    language: 'it'
    cache: true
    cache_dir: /config/www/tts
    time_memory: 300
    base_url: !secret internal_url #external_url

  - platform: reversotts
    language: "Fabiana-Italian"
    bitrate: "128k"
    pitch: "100"

  - platform: reversotts
      language: 'Chiara-Italian'
      pitch: "100"
      bitrate: "22k"

  - platform: google_cloud
    key_file: text-to-speech.json
    voice: it-IT-Standard-B
    encoding: linear16
    speed: 0.9
    pitch: -2.5
    gain: 3.0
    profiles:
      - small-bluetooth-speaker-class-device
```

## NOTIFY

> In order to better manage the various notification services, it is recommended to use the service name and optionally a specific name.
> Why this? Because, for example, the service for sending an image can change from one notification service to another.

```yaml
notify:
  ### PUSHBULLET
  - name: pushbullet
    platform: pushbullet
    api_key: !secret pushbullet_api

  ### PUSHOVER
  - name: pushover
    platform: pushover
    api_key: !secret pushover_api
    user_key: !secret pushover_user

  ### TELEGRAM
  - name: telegram
    platform: telegram
    chat_id: !secret telegram_chatid

  - name: telegram_micasa
    platform: telegram
    chat_id: !secret telegram_micasa

  - name: telegram_news
    platform: telegram
    chat_id: !secret telegram_news

  - name: Telegram Test Nome NOTIFICA
    platform: telegram
    chat_id: !secret telegram_test

  ### GRUPPO NOTIFICHE
  - name: alert
    platform: group
    services:
      - service: telegram
      - service: pushover
      - service: pushbullet

  ### GOOGLE ASSISTANT WEB SERVER
  - name: Google Assistant
    platform: rest
    resource: http://192.168.1.3:5000/broadcast_message

  - name: Google Assistant Command
    platform: rest
    resource: http://192.168.1.3:5000/command

  ### ASSISTANT RELAY
  - name: Google Assistant
    platform: rest
    resource: http://192.168.1.101:3000/assistant
    headers:
      Content-Type: application/json
    method: POST_JSON
    message_param_name: command
    data:
      user: USER
      broadcast: true

  ### WHATSAPP
  - name: WhatsApp
    platform: rest
    resource: https://api.callmebot.com/whatsapp.php
    data:
      source: HA
      phone: !secret whatsapp_phone
      apikey: !secret whatsapp_apikey
```

</details>

&nbsp;

# FAQ

## Generic

* > How can I quickly try sending notifications?

  From the development tools select script.my_notify and enter the parameters.

```yaml
service: script.my_notify
data:
  notify: false
  alexa:
    whisper: true
    push: true
    message_tts: I want to tell you a secret.
    volume: 0.5
```

## TTS

* > I get the messages, but Alexa or Google don't work

  Please check first if Alexa and Google services works, sending a message from dev-tools.

```yaml
# Alexa service
service: notify.alexa_media
data:
  # replace 'echo' with your own media player
  target: media_player.echo
  data:
    type: tts
  message: >
    I think send messages is the best. This is my mind.
```

```yaml
# Google service
service: tts.google_translate_say
data:
  # replace 'red' with your own media player
  entity_id: media_player.red
  message: I think send messages is the best. This is my mind.

```

  Please! Check the secret file carefully and make sure the services are correct.

  For Alexa, if the service work, try sending this message from dev-tools using scrript.my_notify

```yaml
service: script.my_notify
data:
  notify: false
  alexa:
    message: Were you planning on sending messages, here?
    media_player: test
```

## Phone Manager

* > When I try to forward a call with callmebot I get an error in the log: `Error in phone notification`

  You need to authorize CallMeBot to contact you **[here](https://api2.callmebot.com/txt/auth.php)**. This is required to avoid spam.

## User Interface

* > Assistant name status unknown. I can’t write to the input_text.

  Click on the left icon, popup window will open, write the name here.
  Alternative, go to the /developer-tools/state (in the left menu) search input_text.personal_assistant_name,
  write the name in state and then click Set State.

## Notify Telegram

* > With the telegram service, I do not receive the images.
  > You did not put the telegram name in the notification service. Please look [Configuration.yaml Examples](#configuration-yaml-examples).

&nbsp;

# License

MIT

[![N|Solid](https://avatars1.githubusercontent.com/u/24454580?s=400&u=4d6b36443980882e973bccdc4e1a280f7afdffda&v=4)](https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/wiki)

<!-- AppDaemon Reference -->

[notifier]: https://github.com/jumping2000/notifier
[appdaemon]: https://appdaemon.readthedocs.io/en/stable/index.html
[addon-ad]: https://github.com/hassio-addons/repository

<!-- Centro Notifiche Reference -->

[package]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/
[secret]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/secrets.example
[hubmain]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/centro_notifiche/hub_main.yaml
[hubalexa]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/centro_notifiche/hub_alexa.yaml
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

[timedate]: https://www.home-assistant.io/integrations/time_date/
[workday]: https://www.home-assistant.io/integrations/workday/
[tts]: https://www.home-assistant.io/integrations/tts/
[ttsservice]: https://www.home-assistant.io/integrations/tts/#configuration-variables
[gtranslate]: https://www.home-assistant.io/integrations/google_translate/
[stateobj]: https://www.home-assistant.io/docs/configuration/state_object/
[packages]: https://www.home-assistant.io/docs/configuration/packages/#create-a-packages-folder
[hacs]: https://hacs.xyz/
[googlecloud]: https://www.home-assistant.io/integrations/google_cloud/

<!-- Alexa Media Reference -->

[customalexa]: https://github.com/custom-components/alexa_media_player
[wikialexa]: https://github.com/custom-components/alexa_media_player/wiki
[lastalexa]: https://github.com/custom-components/alexa_media_player/wiki#creating-sensorlast_alexa

<!-- Addons -->

[gassistant1]: https://github.com/AndBobsYourUncle/hassio-addons
[gassistant2]: https://github.com/marcelveldt/hassio-addons-repo/tree/master/google-assistant-webserver
[gassistant3]: https://github.com/Apipa169/Assistant-Relay-for-Hassio
[dssvoip]: https://github.com/sdesalve/hassio-addons/tree/master/dss_voip

<!-- Others & Custom Components-->

[callmebot]: https://www.callmebot.com/telegram-call-api/
[reverso]: https://github.com/rt400/ReversoTTS-HA

<!-- Template -->

[lentron]: https://community.home-assistant.io/t/janet-the-good-place/38904
[ccostan]: https://github.com/CCOSTAN/Home-AssistantConfig/blob/master/config/script/speech_engine.yaml
[mf-social]: https://github.com/mf-social/Home-Assistant/blob/master/homeassistant/packages/interactive/notifications.yaml
[3vasi0n89]: https://github.com/3vasi0n89/home-assistant-config-files/blob/master/packages/notification_center.yaml
[happyleavesaoc]: https://github.com/happyleavesaoc/my-home-automation/blob/master/homeassistant/packages/briefings.yaml

<!--  ~~barrato~~
[ interrogare alexa vocalmente su micro argomenti (alexa controlla le finestre, alexa controlla i riscaldamenti, etc...)](https://forum.hassiohelp.eu/showthread.php?tid=276&pid=1681#pid1681) -->
