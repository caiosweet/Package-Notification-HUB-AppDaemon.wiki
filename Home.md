# work in progress

Welcome to the Package-Notification-HUB-AppDaemon wiki! 

[![N|Solid](https://avatars1.githubusercontent.com/u/24454580?s=400&u=4d6b36443980882e973bccdc4e1a280f7afdffda&v=4)](https://github.com/caiosweet/Package-Notification-HUB-AppDaemon)

# Package Notification HUB

- [What This Is](#what-this-is)
- [What It Does](#what-it-does)
- [How this works](#how-this-works)
- [Variables](#variables)
  * [Alexa](#alexa)
    + [Examples](#Examples-Alexa)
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
- [Utility](#Utility)
- [FAQ](#FAQ)


# What This Is

Centro Notifiche è un package che funziona insieme all'[App Notifier][Notifier] in [AppDaemon][AppDaemon],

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

Ricordate sempre che queste opzioni sovrascrivono quelle impostate di default (UI)<br>
Sotto “data:” andremo ad inserire tutti i parametri che riguardano la nostra notifica, compreso il messaggio vero e proprio, se non inseriamo nessun parametro ma soltanto il “message” il centro notifiche utilizzerà tutte le impostazioni di default che abbiamo settato nel frontend. Vi lascio una lista completa dei parametri data da noi previsti ed il loro funzionamento:

| Options               | Type      | Requirement   | Default   | Description |
| --------------------- | --------- | ------------- | --------- | ----------- |
| message | string  | Required    | | inserite qui il testo racchiuso tra singoli o dippi apici (" ") per il messaggio vero e proprio |
| title   | string  | Optional    | None | inserite qui il testo racchiuso tra singoli o dippi apici (" ") per dare un titolo alla vostra notifica testuale |
| notify  | string  | Optional    | input_select<br>text_notify | 0(zero)/false non verrà inviata alcuna notifica testuale. <br> nome della notifica da utilizzare, ad esempio famiglia (se avete un servizio notifica chiamato cosi) oppure telegram etc etc, va da se che se nel fronted avete impostato come defaul telegram e volete inviare a questo servizio è inutile aggiungere questo parametro.
| caption  | string | Optional | Message | se lasciato vuoto il testo della funzione “message:” viene inserito nell’immagine, altrimenti potete scrivere il testo direttamente qui |
| file  | string | Optional | None | inserite il link di un file da inviare, funziona solo con i servizi notifiche che permettono di inviarle. |
| url  | string | Optional | None |  inserite il link di un immagine da inviare, funziona solo con i servizi notifiche che permettono di inviarle. |
| link  | string | Optional | None |  https://hassiohelp.eu/ per inviare il link nella notifica testuale. |
| called_number  | int | Optional | input_text<br>phone_called_number | Inserite il numero da chiamare se usate l’addon voip, oppure l’user name telegram se usate call me bot |
| priority  | bool | Optional | False | by-passa il DND (do not disturb), utile per tutte quelle notifiche di emergenza che vogliamo siano riprodotte anche quando stiamo dormendo. |
| no_show  | bool | Optional | False | disabilita la notifica persistente per questo messaggio. |
| location  | string | Optional | None | se non specificato invia in entrambi i casi. <br> home: per inviare le notifiche di testo soltanto quando siete a casa. <br> not_home: per inviare le notifiche di testo soltanto quando non siete a casa. |
| alexa   | dict | Optional | None | [see below](#alexa) |
| google  | dict | Optional | None | [see below](#google) |

#### Alexa

| Options               | Type      | Requirement   | Default   | Description |
| --------------------- | --------- | -----------   | -------   | ----------- |
| mode                  | bool      | Required      | False  | Attiva il TTS per questo messaggio |
| message_tts / message | string      | Optional      | Message | Se non specificato, prende il valore del messaggio principale. <br> Per alexa si può scrivere anche solo message, sovrascrive comunque il messaggio principale e non passa per il template build message nel caso lo utilizzi. |
| media_player          | string      | Optional      | input_select<br>notification_media_player_alexa | Entity o friendly_name del media player, sensore o gruppo. Anche misti (es. Last Alexa, Studio, media_player.sala|
| volume                | float      | Optional    | None | Volume con un valore compreso tra 0 a 1 (es. 0.3) |
| method                | string      | Optional      | input_select<br>default_alexa_method | all, speak |
| type                  | string      | Optional      | input_select<br>default_alexa_type | tts, announce, push, dropin, dropin_notification |
| title                 | string      | Optional      | None | Titolo per il servizio push (non valido per dropin notification)
| push                  | bool      | Optional      | False | Se vero, invia una notifica push oltre al messaggio tts |
| wait_time             | float      | Optional      | input_number<br>tts_wait_time | Tempo stimato per la conclusione del messaggio, prima di passare al successivo. Valore espresso in secondi |
| ssml_switch           | bool      | Optional      | input_boolean<br>alexa_ssml | by-pass switch SSML. Attiva o disattiva la modalità [SSML][SSML]|
| audio                 | string      | Optional      | None | File audio da riprodurre. [see below examples](#examplse-alexa) |
| language              | string      | Optional      | input_select<br>language | Il formato è xx-XX (es. en-GB) vedi tabella lingue supportate |
| rate                  | float      | Optional      | input_number<br>alexa_prosody_rate | valore min 20 max 200 |
| pitch                 | float      | Optional      | input_number<br>alexa_prosody_pitch | valore min -33.3 max 50 |
| ssml_volume           | float      | Optional      | input_number<br>alexa_prosody_volume | valore min -50 max 4.08 |
| voice                 | string      | Optional      | input_select<br>alexa_voice | Vedi tabella voci supportate |
| whisper               | bool      | Optional      | False | Parla sottovoce |
| notifier              | string      | Optional      | alexa_media | Services Alexa|
| media_content_id      | string      | Optional      | None | da ricordare, con media content non c'è coda... non c'è modo di sapere se Alexa parla... |
| media_content_type    | string      | Optional      | None | sound, image, TUNEIN, AMAZON_MUSIC, SPOTIFY, APPLE_MUSIC ... |

#### Examples Alexa
<details>
<summary>How to use parameters - Click to expand</summary>

[Amazon Sounds][AmazonSounds]

```yaml
alexa:
  wait_time: 0
  push: true
  title: Segnale Orario
  message: >
    Cucù! Sono le {{now().strftime("%H:%M")}},  accipicchia! 
  audio: soundbank://soundlibrary/foley/amzn_sfx_clock_ticking_01
```
you need the [sensor.last_alexa](#Utility)

```yaml
alexa: 
  message_tts: "Attenzione! Allerta Temporali"
  media_player: Last Alexa
  audio: >
   <audio src="soundbank://soundlibrary/weather/thunder/thunder_01"/>
```
```yaml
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
```yaml
alexa:
  message: >
    Parlo piano e a bassa voce. Sono le 11 Buonanotte e sogni d'oro!
  whisper: true
  rate: 80
  ssml_volume: 4.1
  type: tts
  volume: 0.4
```
```yaml
alexa:
  media_content_id: Alexa.GoodMorning.Play
  media_content_type: sequence
```
```yaml
alexa:
  media_content_id: Alexa.FlashBriefing.Play
  media_content_type: sequence
  notifier: alexa_media_sala
```
</details>


#### Google

| Options               | Type      | Requirement   | Default   | Description |
| --------------------- | --------- | -----------   | -------   | ----------- |
| mode                  | bool      | Required      | Optional  | xxxxxxx |
| message_tts           | string      | Optional      | Message | xxxxxxx |
| volume                | float     | Optional      | None  | xxxxxxx |
| media_content_id      | float     | Optional      | None  | xxxxxxx |
| media_content_type    | string      | Optional      | None | xxxxxxx |


# File

  To know all the package entities, use this jinja code in dev-tools templates
  ```yaml
  {% for state in states -%}
  {% if 'centro notifiche' in state.attributes.package|lower %}
  - {{ state.entity_id -}}
  {% endif %}
  {%- endfor %}
  ```

## [Hub Main][HubMain]

Questo è il file principale, necessario per creare l'evento HUB tramite lo script my_notify.
Contiene numerose entities, dai sensori per calcolare il periodo del giorno, 
al sensore per il DND (Do Not Disturb), ai vari interruttori per controllare
priorità dei messaggi, testo e tts, vacanze, giorni festivi etc ect
e altro. 
<details>
<summary>Jinja code to show all HubMain entities - Click to expand</summary>

```yaml
{% for state in states -%}
{% if 'centro notifiche' in state.attributes.package|lower 
  and 'main' in state.attributes.version|lower %}
- {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```
</details>

## [Hub Alexa][HubGoogle]
Questo file contiene tutte le entities utilizzate per Alexa.
Se non hai nessun dispositivo Amazon Alexa, puoi eliminarlo, 
risparmiando inutili entities nel sistema.
<details>
<summary>Jinja code to show all HubAlexa entities - Click to expand</summary>

```yaml
{% for state in states -%}
{% if 'centro notifiche' in state.attributes.package|lower 
  and 'alexa' in state.attributes.version|lower %}
- {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```
</details>

## [Hub Google][HubGoogle]
Questo file contiene tutte le entities utilizzate per Google.
Se non hai nessun dispositivo Google, puoi eliminarlo, 
risparmiando inutili entities nel sistema.

<details>
<summary>Jinja code to show all HubGoogle entities - Click to expand</summary>

```yaml
{% for state in states -%}
{% if 'centro notifiche' in state.attributes.package|lower 
  and 'google' in state.attributes.version|lower %}
- {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```
</details>

## [Build Messages][HubBuild]

<details>
<summary>Examples - Click to expand</summary>

</details>

## [Secret][Secret]

Nel file secrets.yaml le liste possono essere scritte in uno dei seguenti modi:
<details>
<summary>Examples - Click to expand</summary>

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

# Utility

```yaml
sensor:
#Classic sensor Last Alexa
  # - platform: template
  #   sensors:
  #     last_alexa:
  #       value_template: >
  #         {{ states.media_player | selectattr('attributes.last_called','eq',True) | map(attribute='entity_id') | first }}

# Sensor Last Alexa by group
  - platform: template
    sensors:
      last_alexa:
        value_template: >
          {{ expand(states.group.media_player_alexa) | selectattr('attributes.last_called','eq',True) | map(attribute='entity_id') | first }}

group:
  media_player_alexa:
    name: Gruppo Alexa
    entities:
      - media_player.sala
      - media_player.studio
```

### Todos

 - Write MORE MORE AND MORE :O)
 - Add xx Mode

### FAQ

License
----

MIT


**Free Software**

[Notifier]: <https://github.com/jumping2000/notifier>
[HubMain]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/packages/centro_notifiche/hub_main.yaml>
[HubAlexa]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/packages/centro_notifiche/hub_alexa.yaml>
[HubGoogle]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/packages/centro_notifiche/hub_google.yaml>
[HubBuild]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/packages/centro_notifiche/hub_build_message.yml>
[Secret]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/packages/secrets.yaml>
[AutoEx]: <https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/tree/master/examples/hub_automations.yaml>
[AppDaemon]: <https://appdaemon.readthedocs.io/en/stable/index.html>
[AmazonSounds]: <https://developer.amazon.com/it-IT/docs/alexa/custom-skills/ask-soundlibrary.html>
[SSML]: <https://developer.amazon.com/it-IT/docs/alexa/custom-skills/speech-synthesis-markup-language-ssml-reference.html#about-ssml>