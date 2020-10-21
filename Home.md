# work in progress

Welcome to the Package-Notification-HUB-AppDaemon wiki! 

[![N|Solid](https://avatars1.githubusercontent.com/u/24454580?s=400&u=4d6b36443980882e973bccdc4e1a280f7afdffda&v=4)](https://github.com/caiosweet/Package-Notification-HUB-AppDaemon)

# Package Notification HUB

- [What This Is](#what-this-is)
- [What It Does](#what-it-does)
- [How this works](#how-this-works)
- [Variables](#variables)
  * [Alexa](#alexa)
  * [Google](#google)
- [File](#file)
  * [HUB Main](#hub-main)
  * [HUB Alexa](#hub-alexa)
  * [HUB Google](#hub-google)
  * [Build Messages](#build-messages)
- [Automations Examples](#automations-examples)
  * [Examples](#examples)
    + [Examples](#examples-1)
      - [Examples](#examples-2)
      - [Examples](#examples-3)

# What This Is

Centro Notifiche è un package che funziona insieme all'app [Notifier](https://github.com/jumping2000/notifier) in AppDaemon,

# What It Does

Serve per inviare messaggi di testo (Telegram, Push...), 
TTS Google e Alexa, notifiche VoIP a te e / o ai tuoi dispositivi come PC, smartphone, pad, ecc.

Allows for control of ...:

- One
- Two:
  - Two A

# How this works

How this works

  - list 1
  - list 2
  - list 3

# New Features!

  - Added auto SSML
  - Added support for media content id and type.

# Variables

Sotto “data:” andremo ad inserire tutti i parametri che riguardano la nostra notifica, compreso il messaggio vero e proprio, se non inseriamo nessun parametro ma soltanto il “message” il centro notifiche utilizzerà tutte le impostazioni di default che abbiamo settato nel frontend. Vi lascio una lista completa dei parametri data da noi previsti ed il loro funzionamento:

| Options               | Type      | Requirement   | Default   | Description |
| --------------------- | --------- | ------------- | --------- | ----------- |
| message | string  | Required    | xxxxxxx | inserite qui il testo racchiuso tra ” ” per il messaggio vero e proprio |
| title   | string  | Optional    | ???? | inserite qui il testo racchiuso tra " " per dare un titolo alla vostra notifica testuale |
| notify  | string  | Optional    | True/input_select.text_notify| 0 non verrà inviata alcuna notifica testuale, ricordate sempre che queste opzioni 
| caption  | string | Optional | Message | se lasciato vuoto il testo della funzione “message:” viene inserito nell’immagine, altrimenti potete scrivere il testo direttamente qui |
| file  | string | Optional | ???? | inserite il link di un file da inviare, funziona solo con i servizi notifiche che permettono di inviarle. |
| url  | string | Optional | ???? |  inserite il link di un immagine da inviare, funziona solo con i servizi notifiche che permettono di inviarle. |
| link  | string | Optional | ???? |  https://hassiohelp.eu/ per inviare il link nella notifica testuale. |
| called_number  | int | Optional | False/input_text.phone_called_number | Inserite il numero da chiamare se usate l’addon voip, oppure l’user name telegram se usate call me bot |
| priority  | bool | Optional | False | by-passa il DND (do not disturb), utile per tutte quelle notifiche di emergenza che vogliamo siano riprodotte anche quando stiamo dormendo. |
| no_show  | bool | Optional | True | disabilita la notifica persistente per questo messaggio. |
| location  | string | Optional | True | se non specificato invia in entrambi i casi home: per inviare le notifiche di testo soltanto quando siete a casa. not_home: per inviare le notifiche di testo soltanto quando non siete a casa. |
| alexa   | dict | Optional | False | [see below](#alexa) |
| google  | dict | Optional | False | [see below](#google) |

#### Alexa

| Options               | Type      | Requirement   | Default   | Description |
| --------------------- | --------- | -----------   | -------   | ----------- |
| mode                  | bool      | Required      | False  | xxxxxxx |
| message_tts           | string      | Optional      | Message | xxxxxxx |
| media_player          | string      | Optional      | input_select.notification_media_player_alexa | xxxxxxx |
| volume                | float      | Optional    | ??? | xxxxxxx |
| method                | string      | Optional      | input_select.default_alexa_method | xxxxxxx |
| type                  | string      | Optional      | input_select.default_alexa_type | xxxxxxx |
| push                  | bool      | Optional      | False | xxxxxxx |
| wait_time             | float      | Optional      | input_number.tts_wait_time | xxxxxxx |
| ssml_switch           | bool      | Optional      | False | xxxxxxx |
| audio                 | string      | Optional      | None | xxxxxxx |
| language              | string      | Optional      | input_select.language | xxxxxxx |
| rate                  | float      | Optional      | input_number.alexa_prosody_rate | xxxxxxx |
| pitch                 | float      | Optional      | input_number.alexa_prosody_pitch | xxxxxxx |
| ssml_volume           | float      | Optional      | input_number.alexa_prosody_volume | xxxxxxx |
| voice                 | string      | Optional      | input_select.alexa_voice | xxxxxxx |
| whisper               | bool      | Optional      | False | xxxxxxx |
| notifier              | string      | Optional      | alexa_media | Services Alexa|
| media_content_id      | string      | Optional      | None | xxxxxxx |
| media_content_type    | string      | Optional      | None | xxxxxxx |


#### Google

| Options               | Type      | Requirement   | Default   | Description |
| --------------------- | --------- | -----------   | -------   | ----------- |
| mode                  | bool      | Required      | Optional  | xxxxxxx |
| message_tts           | string      | Optional      | Message | xxxxxxx |
| volume                | float     | Optional      | Optional  | xxxxxxx |
| media_content_id      | float     | Optional      | Optional  | xxxxxxx |
| media_content_type    | string      | Optional      | Optional | xxxxxxx |


# File

## [HUB Main][HubMain]
<details>
<summary>All Entities - Click to expand</summary>

  #### AUTOMATION

  ```yaml
    automation.create_notification_automation_group_hub
    automation.guest_mode_hub
    automation.notification_repeat_last_message_hub
    automation.send_intercom_message_hub
  ```
  #### BINARY SENSOR
  ```yaml
    binary_sensor.dnd
  ```
  #### GROUP
```yaml
    group.automations_notification_hub
    group.location_tracker
```
  #### INPUT BOOLEAN
```yaml
    input_boolean.guest_mode
    input_boolean.holidays
    input_boolean.last_message
    input_boolean.phone_notifications
    input_boolean.priority_message
    input_boolean.screen_notifications
    input_boolean.speech_notifications
    input_boolean.text_notifications
```
  #### INPUT DATETIME
```yaml
    input_datetime.start_morning
    input_datetime.start_afternoon
    input_datetime.start_evening
    input_datetime.start_night
```
  #### INPUT NUMBER
```yaml
    input_number.morning_volume
    input_number.afternoon_volume
    input_number.evening_volume
    input_number.night_volume
    input_number.default_restore_volume
    input_number.intercom_message_volume
    input_number.tts_wait_time
```
  #### INPUT SELECT
```yaml
    input_select.language
    input_select.phone_notify
    input_select.text_notify
```
  #### INPUT TEXT
```yaml
    input_text.phone_called_number
    input_text.last_message
    input_text.intercom_message_hub
    input_text.personal_assistant_name
```
  #### SCRIPT
```yaml
    script.my_notify
```
  #### SENSOR
```yaml
    sensor.period_of_day
    sensor.period_of_day_volume
```
</details>

## [HUB Alexa][HubAlexa]

<details>
<summary>All Entities - Click to expand</summary>
 
  ## AUTOMAZIONI
```yaml
    automation.alexa_volume_automatico
```
  ## INPUT 
```yaml
    input_boolean.alexa_switch
    input_boolean.alexa_ssml
    input_number.alexa_prosody_rate
    input_number.alexa_prosody_pitch
    input_number.alexa_prosody_volume
    input_select.alexa_voice
    #input_select.alexa_language
    input_select.notification_media_player_alexa
    input_select.default_alexa_method
    input_select.default_alexa_type
```
  ## SCRIPT
```yaml
    script.ssml_reset
```
  ## SENSOR
```yaml
    #sensor.last_alexa
    sensor.media_player_alexa
```
</details>

## [HUB Google][HubGoogle]

<details>
<summary>All Entities - Click to expand</summary>

</details>

## [Build Messages][HubBuild]

<details>
<summary>Examples - Click to expand</summary>

</details>

## Secret


### [Automations Examples][AutoEx]

<details>
<summary>Click to expand</summary>

```yaml
  #----------------------------------------------------------------------------------------------------#
  # Home Assistant Start/Final Write/Close/Stop/Restart
  #----------------------------------------------------------------------------------------------------#
  - alias: Notifica di avvio
    description: 'notifiche Home Assistant_hub'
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
      notification_service: "{{states('input_select.text_notify')|lower}}"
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
                      to: 'on'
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
                      message_tts: >-
                        Il sistema è operativo!.
                      voice: Giorgio
                      type: tts
                    google: 
                      media_content_id: https://actions.google.com/sounds/v1/cartoon/cartoon_boing.ogg
                      # Examples sound library https://developers.google.com/assistant/tools/sound-library
```

```yaml
  #----------------------------------------------------------------------------------------------------#
  # Accesso Fallito # Banned IP persistent_notification.ip_ban title: Banning IP address
  # message: Too many login attempts from xxx.xxx.xxx.xxx
  #----------------------------------------------------------------------------------------------------#
  - alias: "Accesso fallito"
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
          message_tts: &tts_login "Attenzione. Accesso Fallito"
          message: "Tentativo di accesso o richiesta con autenticazione non valida."
          link: >-
            {% set message = state_attr('persistent_notification.http_login','message') %}
            {{'http://www.ip-tracker.org/locator/ip-lookup.php?ip=' ~ message.split('from ')[1] if message }}
          notify: alert
          priority: 1
          alexa:
            message_tts: *tts_login
          google:
            message_tts: *tts_login
```


```yaml
notify: False
alexa:
  message: "Houston, we have a problem! "
  language: en-US
  voice: Matthew
```


```yaml
alexa:
  message: "Houston, we have a problem, here!"
  language: en-US
  voice: Joey 
```

</details>

You can also:
  - AAAAA

Markdown 

> Test ok
> Syntax ok
> Etcetc

This text...

### Todos

 - Write MORE MORE AND MORE :O)
 - Add xx Mode

### FAQ

License
----

MIT


**Free Software**

   [HubMain]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/packages/centro_notifiche/hub_main.yaml>
   [HubAlexa]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/packages/centro_notifiche/hub_alexa.yaml>
   [HubGoogle]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/packages/centro_notifiche/hub_google.yaml>
   [HubBuild]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/packages/centro_notifiche/hub_build_message.yml>
   [AutoEx]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/packages/centro_notifiche/examples/hub_automations.yaml>
