$$\textbf{\color{green} \huge Welcome \color{lightgray} To \color{red} Centro Notifiche \color{gray} Wiki}$$
<p align="center"> Please feel free to make any changes you want and put it out. </p>

- [About](#about)
- [Requirements](#requirements)
- [Recommended](#recommended)
- [Installation](#installation)
  - [Enable Packages in Home Assistant](#enable-packages-in-home-assistant)
  - [AppDaemon](#appdaemon)
    - [Home Assistant add-on](#home-assistant-add-on)
    - [Other installation methods supported](#other-installation-methods-supported)
  - [HACS](#hacs)
  - [Notifier App](#notifier-app)
    - [Use HACS](#use-hacs)
    - [Manually Without HACS](#manually-without-hacs)
  - [Blueprint](#blueprint)
    - [Use import blueprint](#use-import-blueprint)
    - [Manually by copying the blueprint](#manually-by-copying-the-blueprint)
  - [Create and configure the automation](#create-and-configure-the-automation)
  - [Dashboard](#dashboard)
  - [Package](#package)
    - [Automatic download](#automatic-download)
    - [Manual Download](#manual-download)
  - [Restart AppDaemon](#restart-appdaemon)
- [Uninstall](#uninstall)
- [File structure](#file-structure)
  - [Hub Main File](#hub-main-file)
  - [Hub Alexa File](#hub-alexa-file)
  - [Hub Google File](#hub-google-file)
  - [Hub Customize File](#hub-customize-file)
  - [Hub Build Message File](#hub-build-message-file)
    - [Credits for inspiration and mechanism](#credits-for-inspiration-and-mechanism)
- [Script Variables](#script-variables)
- [Alexa](#alexa)
  - [Alexa SSML options](#alexa-ssml-options)
  - [Alexa supported language and Voice](#alexa-supported-language-and-voice)
    - [Please see the Examples Alexa](#please-see-the-examples-alexa)
- [Google](#google)
    - [Please see the Examples Google](#please-see-the-examples-google)

# About

Notification Center is a package for Home Assistant, which works together with the [Notifier][notifier] App in [AppDaemon][appdaemon].

It is used to send, in one place, text messages (Telegram, Push...),
TTS Google and Alexa, Voip notifications to you and/or your devices such as Pcs, smartphones, pads, etc.

In summary, you send notifications with the script service ( `script.my_notify` ) via variables.
The script creates an event in Home Assistant, with the name `notifier` and with all the data set in the variables.
Appdaemon’s Notifier application, which listens to the `notifier` event, distributes text, audio,
and persistent notifications on the various devices based on the received data.
The package must be configured with the [blueprints][blueprint_notifier_startup_configuration] file,
essential to get the right information and avoid continuous changes in case of future updates.

Some references in Italian:

* [Since 2018/19 - Guida Centro Notifiche HassioHelp 1][guida1]
* [Guida Centro Notifiche HassioHelp 2][guida2]
* [Guida Centro Notifiche HassioHelp 3][guida3]
* [Forum][forum]

> **⚠ WARNING:** Before installing this package, you must install the following requirements.

# Requirements

* [Packages Folder][packages]
* [AppDaemon][appdaemon] - [Addon][appdaemon_addon] or [Container][appdaemon_container]
* [Notifier][notifier]
* [Alexa Media Player Custom Component][customalexa]. Only for Alexa device ([wiki!][wikialexa])

# Recommended

* [HACS - Home Assistant Community Store][hacs]
* [Home Assistant Community Add-ons](https://addons.community/)
* [Person Integration][person] - [Device tracker][device_tracker]
* [Sensor Workday][workday]

# Installation

The complete installation, including the requirements, is described below.
In some cases, you can choose whether to continue manually or use the various tools provided (simple and fast). (example [My Home Assistant][my])

## Enable Packages in Home Assistant

First of all you need to enable [Packages Folder][packages] in Home Assistant.
```yaml
homeassistant:
  packages: !include_dir_named packages
```
_[IT Guida HassioHelp][hh_packages]_

## AppDaemon

### Home Assistant add-on

1. Click the Home Assistant My button below to open the add-on on your Home
   Assistant instance.

   [![Open this add-on in your Home Assistant instance.][addon-badge]][my_addon_appdaemon]

2. Click the "Install" button to install the add-on.
3. Start the "AppDaemon" add-on
4. Check the logs of the "AppDaemon" add-on to see if everything went well.

- Please, if you don't find the AppDaemon add-on in the Home Assistant add-on store, follow these [instructions to import Home Assistant Community Add-ons](https://addons.community/)

- <details>
  <summary>Video Install Addon appDaemon</summary>

  ![Add Addon Appdaemon](./assets/videos/addon_install_appdaemon_1.gif)

  ![Install Addon Appdaemon 1](./assets/videos/addon_install_appdaemon_2.gif)

  ![Check Logs Addon Appdaemon 1](./assets/videos/addon_install_appdaemon_3.gif)

  </details>

  _[IT Guida HassioHelp][hh_appdaemon]_

### Other installation methods supported

  - [Docker][appdaemon_container]
  - [pip](https://appdaemon.readthedocs.io/en/latest/INSTALL.html#pip-install)

## HACS

- The Notifier app is best installed using [HACS](https://hacs.xyz/) (Home Assistant Community Store), so that you can easily track and download updates.
Please follow the installation instructions on the official page [HACS download](https://hacs.xyz/docs/setup/download)

- Make sure you have the option [Enable AppDaemon apps discovery & tracking](https://hacs.xyz/docs/categories/appdaemon_apps#enable-appdaemon-apps-in-hacs). This is located in: [Configuration -> Integrations -> HACS (CONFIGURE)](https://my.home-assistant.io/redirect/integration/?domain=hacs).

  <details>
  <summary>Video Option - Enable AppDaemon</summary>

  ![HACS](./assets/videos/hacs_enable_appdaemon.gif)

  </details>

  _[IT Guida HassioHelp][hh_hacs]_

## Notifier App

### Use HACS

> **⚠ WARNING:** Any AppDaemon app downloaded with HACS is stored in appdaemon/apps/ in your Home Assistant configuration directory.

🚨 Breaking changes for addon-appdaemon v0.15.0 [Migrate AppDaemon config out of Home Assistant config folder](https://github.com/hassio-addons/addon-appdaemon/releases/tag/v0.15.0)

If you want to use HACS and keep your apps up to date, you need to edit the [appdaemon configuration file](https://appdaemon.readthedocs.io/en/latest/CONFIGURE.html#appdaemon), and point to a different directory for apps.
To do this, you can use for example, Home Assistant Add-on File editor. See Home Assistant [Advanced configuration](https://www.home-assistant.io/getting-started/configuration/)

Why wont the file editor allow me to navigate out of config/?
If you have a look at the app (configurator/file editor) there is an option that says enforce basepath, change that to false. Then restart the app.

Below, a complete example, for those who use the AppDaemon addon. `/addon_configs/a0d7b954_appdaemon/appdaemon.yaml`

```
---
secrets: /homeassistant/secrets.yaml
appdaemon:
  app_dir: /homeassistant/appdaemon/apps
  latitude: !secret latitude_home
  longitude: !secret longitude_home
  elevation: !secret elevation_home
  time_zone: Europe/Rome
  plugins:
    HASS:
      type: hass
http:
  url: http://127.0.0.1:5050
hadashboard:
admin:
api:

# Optional
logs:
  main_log:
    filename: /homeassistant/logs/appdaemon/appdaemon.log
  access_log:
    filename: /homeassistant/logs/appdaemon/access.log
  error_log:
    filename: /homeassistant/logs/appdaemon/error.log
  diag_log:
    filename: /homeassistant/logs/appdaemon/diag.log
    log_generations: 1
    log_size: 1024
```

- Click the button below to add the custom repository into hacs and download it

  [![image](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=jumping2000&repository=notifier&category=appdaemon)

- <details>
  <summary>Video Install Notifier App</summary>

  ![HACS](./assets/videos/hacs_notifier_install_repository.gif)

  </details>

### Manually Without HACS
  - Download the notifier directory from inside the apps directory [here][notifier] to your local apps directory. That's all.

## Blueprint

> 📌 Please note, that usually blueprints are able to create multiple automations with different parameters. 
> This is not the case for this project, you only need to create **one automation** from the blueprint.

- <details>
  <summary>Video. Manage your configuration with a simple interface.</summary>

  ![Blueprint Configuration](./assets/videos/blueprint_centro_notifiche_configuration_and_changes.gif)

  </details>

### Use import blueprint

1. 👇 Click the Home Assistant My button below to open the import blueprint on your Home Assistant instance. 

    [![][blueprint_import_shield]][blueprint_notifier_startup_configuration]
   
### Manually by copying the blueprint

1. ⏬ Download the [blueprint file][blueprint_file] to your local blueprints directory, under `/blueprints/automation/caiosweet/`
2. 🔄 Reload automation.

## Create and configure the automation

1. 👉 [Go to Settings > Automations & Scenes > Blueprints.][ui_blueprints]
2. ✍🏻 Create and configure the automation `Centro Notifiche - Configurazione Avvio`.
3. 🛠 To review or change the configuration, simply edit the [automation][ui_automation] you just created. (please, not the blueprint)

## Dashboard

1. 👀 Configure your [dashboard][dashboards]. Some basic examples to start using the app can be found [Here][lovelace]

## Package

### Automatic download

1. If you want the package to be downloaded automatically, don't forget to activate the [download switch](./assets/videos/blueprint_switch_download.gif), at the end of the configuration, and press Save.
2. Wait for a few seconds, if it doesn't work, [restart AppDaemon](./assets/videos/addon_restart.gif).

> **✅ Note:** don't worry, the hub_build_message and hub_customize files, if already present, will be renamed to .old and you won't lose your personal changes.

> **⚠ WARNING:** If you have permission problems, or download errors, with other installation systems (e.g. ha-supervised, ha-container), alternatively, you can download the package manually (see [Manual Download](#manual-download)).

### Manual Download

If you want to download manually, see below, but be careful. I assume `packages` is the name of the [packages][packages] folder.

```bash
mkdir -p packages/centro_notifiche
cd packages/centro_notifiche
wget https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/releases/latest/download/centro_notifiche.zip
unzip -j centro_notifiche.zip "packages/centro_notifiche/*"
rm centro_notifiche.zip
```

## Restart AppDaemon

To do this [Go to Settings > Add-ons > AppDaemon](https://my.home-assistant.io/redirect/supervisor_addon/?addon=a0d7b954_appdaemon) 
and wait a few seconds for it to start and try to send a text from Intercom

<details>
<summary>Video Restart AppDaemon</summary>

![Addon Restart](./assets/videos/addon_restart.gif)

</details>

# Uninstall

1. Turn off the download switch.
1. Delete the `centro_notifiche` folder.
1. Reload all yaml configuration.
1. You will see a persistent notification like this: Purge Notification Center PURGE DATABASE
1. Now you can also delete the automation and blueprint.
1. If you used hacs, don't forget to remove the repository `Notifier`.
1. If you manually installed the app, don't forget to delete the `Notifier` folder.

# [File structure][hub_packages]

In the config folder, you will find all the files you need.

- The Notifier app in the `appdaemon/apps` directory
- The blueprint in the `blueprints/automation/caiosweet` directory
- The package in the `packages/centro_notifiche` directory

```bash
.
└── addons/
└── backup/
├── config/
│   ├── appdaemon/
│   │   └── apps/
│   │       └── notifier/
│   │           ├── alexa_manager.py
│   │           ├── alexa_manager.yaml
│   │           ├── gh_manager.py
│   │           ├── gh_manager.yaml
│   │           ├── helpermoduler.py
│   │           ├── notification_manager.py
│   │           ├── notification_manager.yaml
│   │           ├── notifier_dispatch.py
│   │           ├── notifier_dispatch.yaml
│   │           ├── phone_manager.py
│   │           └── phone_manager.yaml
│   │
│   ├── blueprints/
│   │   └── automation/
│   │       └── caiosweet/
│   │           └── notifier_startup_configuration.yaml
│   │
│   ├── packages/
│   │   └── centro_notifiche/
│   │       ├── hub_main.yaml
│   │       ├── hub_alexa.yaml
│   │       ├── hub_google.yaml
│   │       ├── hub_customize.yaml
│   │       └── hub_build_message.yml # <-- DO NOT MODIFY THE .yml EXTENSION
│   │
│   └── home-assistant.log
│  
└── share/
└── ssl/
```

## [Hub Main File][hub_main]

This is the main file needed to create the `notifier` event via the my_notify script ( `script.my_notify` ).
Contains numerous entities, from sensors to calculate the time of day,
to the sensor for DND (Do Not Disturb), to the various switches to control
priority of messages, text, tts, holidays and more. [See: Entities, Pictures, Jinja helper and Full description](./Hub-Main)

## [Hub Alexa File][hub_alexa]

This file contains all the entities used for Alexa.
If you don’t have any Amazon Alexa devices, you can delete it,
saving useless entities in the system. [See: Entities, Pictures, Jinja helper and Full description](./Hub-Alexa)

## [Hub Google File][hub_google]

This file contains all entities used for Google.
If you don’t have any Google devices, you can delete it,
saving useless entities in the system. [See: Entities, Pictures, Jinja helper and Full description](./Hub-Google)

## [Hub Customize File][hub_customize]

[Manual Customization][manual_customization]

Entities are not supported or you can't customize what you need through the UI, you can do it manually from the hub_customize.yaml file. 
This, to avoid as much as possible, to change the entity ID, which have reference in appdaemon, and to guarantee the functioning with the app notifier. [See: Jinja helper and Full description](./Hub-Customize)

## [Hub Build Message File][hub_build]

You could define macros or import them from [custom templates][custom_templates]

### Credits for inspiration and mechanism

<details>
<summary>Some Examples - Click to expand</summary>

[Janet (The Good Place) (@Lentron)][lentron]

[Speech Engine (@CCOSTAN)][ccostan]

[Notifications (@mf-social)][mf-social]

[Notification Center (@3vasi0n89)][3vasi0n89]

</details>

# [Script Variables](#script-variables)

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

> __Note__ 
> Valid boolean value can be **1**, **True**, **On**, **Yes** or **0**, **False**, **Off**, **No**, even in lowercase letters.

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

# [Alexa](#alexa)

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

## Alexa [SSML][ssml] options

| Options     | Type   | Default | Description                                                                                           |
| ----------- | ------ | ------- | ----------------------------------------------------------------------------------------------------- |
| audio       | string | None    | Audio file to play.                                                                                   |
| language    | string | it-IT   | The format is xx-XX (e.g. en-GB) see [supported language](#alexa-supported-language-and-voice) table. |
| pitch       | float  | 0.0     | Raise or lower the tone (pitch) of the speech. min value **-33.3** max **50**.                        |
| rate        | float  | 100     | Modify the rate of the speech. min value **20** max **200**.                                          |
| ssml_volume | float  | 0.0     | Change the volume for the speech. min value **-50** max **4.08**.                                     |
| voice       | string | Alexa   | Speak the text with the specified Amazon Polly voice. See supported voice-id table.                   |
| whisper     | bool   | False   | If true, applies a whispering effect to the speech.                                                   |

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

### [Please see the Examples Alexa](./Examples-Alexa)

# [Google](#google)

| Name               | Type        | Default      | Description                                   |
| ------------------ | ----------- | ------------ | --------------------------------------------- |
| message            | string      | Main Message | Alternative message to the main one           |
| media_player       | string/list | selected     | **entity_id** comma separated list.           |
| volume             | float       | None         | Volume with a value between 0 to 1 (e.g. 0.9) |
| media_content_id   | float       | None         | xxxxxxx                                       |
| media_content_type | string      | None         | xxxxxxx                                       |
| mode               | bool        | Optional     | Useful to use as a switch with templates.     |
| priority           | bool        | False        | By-pass Alexa switch and dnd.                 |

### [Please see the Examples Google](./Examples-Google)

___

<!-- AppDaemon Reference -->

[notifier]: https://github.com/jumping2000/notifier
[appdaemon]: https://appdaemon.readthedocs.io/en/stable/index.html
[appdaemon_addon]: https://github.com/hassio-addons/addon-appdaemon
[appdaemon_container]: https://hub.docker.com/r/acockburn/appdaemon
[addon-badge]: https://my.home-assistant.io/badges/supervisor_addon.svg
[my_addon_appdaemon]: https://my.home-assistant.io/redirect/supervisor_addon/?addon=a0d7b954_appdaemon&repository_url=https%3A%2F%2Fgithub.com%2Fhassio-addons%2Frepository

<!-- Centro Notifiche Reference -->

[blueprint_notifier_startup_configuration]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fcaiosweet%2FPackage-Notification-HUB-AppDaemon%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fcaiosweet%2Fnotifier_startup_configuration.yaml
[blueprint_file]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/blob/main/blueprints/automation/caiosweet/notifier_startup_configuration.yaml

[hub_packages]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/
[hub_main]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/centro_notifiche/hub_main.yaml
[hub_alexa]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/centro_notifiche/hub_alexa.yaml
[hub_google]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/centro_notifiche/hub_google.yaml
[hub_customize]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/centro_notifiche/hub_customize.yaml
[hub_build]: https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/main/packages/centro_notifiche/hub_build_message.yml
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

<!-- Alexa Media Reference -->

[customalexa]: https://github.com/custom-components/alexa_media_player
[wikialexa]: https://github.com/custom-components/alexa_media_player/wiki
[lastalexa]: https://github.com/custom-components/alexa_media_player/wiki#creating-sensorlast_alexa
[alexaactions]: https://github.com/keatontaylor/alexa-actions

<!-- Home Assistant Reference -->

[dashboards]: https://www.home-assistant.io/dashboards
[my]: https://www.home-assistant.io/integrations/my/
[workday]: https://www.home-assistant.io/integrations/workday/
[discord]: https://www.home-assistant.io/integrations/discord/
[pushover]: https://www.home-assistant.io/integrations/pushover/
[telegram]: https://www.home-assistant.io/integrations/telegram/
[person]: https://www.home-assistant.io/integrations/person/
[device_tracker]: https://www.home-assistant.io/integrations/device_tracker/
[packages]: https://www.home-assistant.io/docs/configuration/packages/#create-a-packages-folder
[custom_templates]: https://www.home-assistant.io/docs/configuration/templating/#reusing-templates
[manual_customization]: https://www.home-assistant.io/docs/configuration/customizing-devices/#manual-customization
[mobile_app]: https://companion.home-assistant.io/

<!-- UI REDIRECT -->
[ui_blueprints]: https://my.home-assistant.io/redirect/blueprints/
[ui_blueprints_shield]: https://my.home-assistant.io/badges/blueprints.svg
[blueprint_import_shield]: https://my.home-assistant.io/badges/blueprint_import.svg

[ui_automation]: https://my.home-assistant.io/redirect/automations/
[ui_automation_shield]: https://my.home-assistant.io/badges/automations.svg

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

<!-- Video/Gif -->

[Aaddon_install_appdaemon_1]: ./assets/videos/addon_install_appdaemon_1.gif
[addon_install_appdaemon_2]: ./assets/videos/addon_install_appdaemon_2.gif
[addon_install_appdaemon_3]: ./assets/videos/addon_install_appdaemon_3.gif
[hacs_enable_appdaemon]: ./assets/videos/hacs_enable_appdaemon.gif
[hacs_notifier_install_repository]: ./assets/videos/hacs_notifier_install_repository.gif
[blueprint_centro_notifiche_configuration_and_changes]: ./assets/videos/blueprint_centro_notifiche_configuration_and_changes.gif
[Aaddon_restart]: ./assets/videos/addon_restart.gif
[blueprint_switch_download]: ./assets/videos/blueprint_switch_download.gif
[hacs_automation_beta_version]: ./assets/videos/hacs_automation_beta_version.gif

<!--  ~~barrato~~
[ interrogare alexa vocalmente su micro argomenti (alexa controlla le finestre, alexa controlla i riscaldamenti, etc...)](https://forum.hassiohelp.eu/showthread.php?tid=276&pid=1681#pid1681) -->

<!--  other

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=jumping2000&repository=https%3A%2F%2Fgithub.com%2Fjumping2000%2Fnotifier&category=appdaemon)

&nbsp;

[![][black-shield]][black]
[black]: http://github.com/psf/black
[black-shield]: https://img.shields.io/badge/code%20style-black-black.svg?style=for-the-badge&labelColor=gray

[![][ui_blueprints_shield]][ui_blueprints] 

-->
