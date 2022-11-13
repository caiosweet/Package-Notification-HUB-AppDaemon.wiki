## Automations Examples

- [Automations Examples](#automations-examples)
  - [Home Assistant Start](#home-assistant-start)
  - [Login attempts failed](#login-attempts-failed)
  - [Google Auto Volume](#google-auto-volume)
  - [Alexa Auto Volume](#alexa-auto-volume)
  - [Benvenuto](#benvenuto)

&nbsp;

### Home Assistant Start

You need the [Sensor Home Assistant Start](./Utility#Sensor-Home-Assistant-Start)

<details>
<summary>Click to expand</summary>

```yaml
automation:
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
      - platform: event
        event_type: core_config_updated
    action:
      - variables:
          title: >
            {{ (trigger.description | regex_replace(find="\W|_|event", replace=" ") | trim | capitalize) 
            if trigger.description is defined else "TEST" }}
          time: "{{(now().time()|string)[:-4]}}"
          icon: >
            {% if 'stop' in title %}🛑
            {% elif 'final' in title %}🏁
            {% elif 'close' in title %}⛔
            {% elif 'restart' in title %}👍👍
            {% elif 'start' in title %}👍
            {% elif 'Call' in title %}📞
            {% else %}❗❓
            {% endif %}
          notify_service: >-
            {% set DEFAULT_NOTIFY = states('input_select.notifier_text_notify') %}
            {{ (DEFAULT_NOTIFY|replace('notify.','')|regex_replace(find=" *, *", replace=",")|lower).rsplit(",") 
            if DEFAULT_NOTIFY is string else DEFAULT_NOTIFY }}
      - choose:
          - conditions: "{{ title != 'TEST' }}"
            sequence:
              - alias: "Repeat text notify"
                repeat:
                  while: "{{ repeat.index <= notify_service | length }}"
                  sequence:
                    - variables:
                        notify_name: "{{ notify_service[repeat.index -1] | replace(' ','_') | lower }}"
                    - service: "notify.{{ notify_name }}"
                      data:
                        title: "{{ icon }} {{ title }}"
                        message: |
                          ➡ {{ time }}
                    - choose:
                        - conditions: "{{ 'start' in title }}"
                          sequence:
                            - service: homeassistant.update_entity
                              entity_id: 
                                - sensor.ha_start
                                - sensor.verifica_tempi_setup
                            - wait_for_trigger:
                                - platform: state
                                  entity_id: sensor.notifier_debug_error
                                  to: "on"
                              timeout: 120
                              continue_on_timeout: true
                            - service: script.my_notify
                              data:
                                title: "HomeAssistant Start!"
                                notify: "notify.{{ notify_name }}"
                                message: |
                                  📬 Centro Notifiche operativo! 🕵
                                  🟩 {{ states('sensor.ha_start') }}
                                alexa:
                                  message: >-
                                    Il sistema è operativo!.
                                  voice: Giorgio
                                  type: tts
                                google:
                                  message: >-
                                    Il sistema è operativo!.
                                  # media_content_type: sound
                                  # media_content_id: https://actions.google.com/sounds/v1/human_voices/human_fart.ogg
        default:
          - service: "notify.{{ (notify_service | default(['notify']))[0] | replace(' ','_') | lower }}"
            data:
              message: "DEFAULT: {{ icon }} {{ title }} {{ trigger | replace('_','\_') }} {{ this | replace('_','\_') }}"

```

</details>

&nbsp;

### Login attempts failed

<details>
<summary>Click to expand</summary>

```yaml
---
automation:
  - alias: Accesso Fallito Hub
    description: "Notification Message Too many login attempts"
    mode: queued
    initial_state: true
    trigger:
      - platform: state
        entity_id: persistent_notification.http_login
    condition: "{{ trigger.to_state.state != 'None' and trigger.to_state.entity_id is defined }}"
    action:
      - service: script.my_notify
        data:
          title: "⛔ Home Assistant Accesso Fallito. "
          message_tts: &tts_login "Attenzione. Accesso Fallito"
          message: "Tentativo di accesso o richiesta con autenticazione non valida."
          link: &link >-
            {% set message = state_attr('persistent_notification.http_login','message') %}
            {{ 'http://www.ip-tracker.org/locator/ip-lookup.php?ip=' ~ message.split('from ')[1] if message }}
          notify: telegram, pushover
          priority: 1
          alexa:
            message: *tts_login
          pushover:
            url: *link
            priority: 1
```

</details>

&nbsp;

### Google Auto Volume

<details>
<summary>Click to expand</summary>

```yaml
---
automation:
  - alias: Google Auto Volume
    mode: queued
    initial_state: true
    trigger:
      - platform: state
        entity_id: sensor.notifier_day_period_volume
      - platform: homeassistant
        event: start
    action:
      - variables:
          volume: "{{states('sensor.notifier_day_period_volume')|float}}"
      - service: media_player.volume_set
        data:
          entity_id: all
          volume_level: "{{(volume|round(2))/100}}"
      - service: input_number.set_value
        data:
          entity_id:
            - input_number.notifier_intercom_volume
          value: "{{volume}}"
```

</details>

&nbsp;

### Alexa Auto Volume

<details>
<summary>Click to expand</summary>

```yaml
---
automation:
  - alias: Alexa Auto Volume
    mode: queued
    initial_state: true
    trigger:
      - platform: state
        entity_id: sensor.notifier_day_period_volume
    action:
      - variables:
          list_alexa: >-
            {{ expand('group.notifier_player_alexa') | map(attribute='entity_id') | list }}
          volume: "{{ states('sensor.notifier_day_period_volume') | float(10) }}"
      - if:
          - "{{ list_alexa | length > 0 }}"
        then:
          - repeat:
              for_each: "{{ list_alexa }}"
              sequence:
                - service: media_player.volume_set
                  data:
                    entity_id: "{{ repeat.item }}"
                    volume_level: "{{ (volume | round(2)) / 100 }}"
                - service: alexa_media.update_last_called
                  data: {}
                - delay: "00:00:02"
```

</details>

&nbsp;

### Benvenuto

<details>
<summary>Click to expand</summary>

```yaml
---
automation:
  - alias: Benvenuto
    description: "Welcome Message"
    mode: queued
    initial_state: true
    trigger:
      - platform: state
        entity_id: person.bob # CHANGE ME
        to: "home"
        for: "00:02:00"
    action:
      - service: script.my_notify
        data:
          call_no_annuncio: 1
          google: true
          alexa:
            type: announce
          title: Benvenuto
          benvenuto: >

            {% set person = trigger.entity_id.split('.')[1] | replace('_', ' ') | capitalize %}
            {%- macro benvenuto(person) -%}
            {{ [
              "Bentornato a casa " ~person~" ",
              "Indovina chi è a casa? è " ~person~" ",
              person + " è ora in casa. ",
              "Benvenuto a casa " ~person~". Ci sei mancato. ",
              "La nostra casa è ora completa, riposati e rilassati!. Bentornato " ~person~" ",
              "La vita è come una canzone, sei di nuovo al posto tuo. Benvenuto a casa " ~person~" ",
              "Ehilà!. " ~person~ " Benvenuto a casa!. ",
              "Toc toc. Chi c'è qui? è " ~person~" ",
              person~ "!. Tu sei a casa!.",
              "Conosco un segreto!. " ~person~ " è a casa!. ",
              "Sto percependo un disturbo nella forza.. " ~person~ " deve essere a casa!. ",
              "E la casa diventa una casa. Bentornato. " ~person~" ",
              person~ " è qui ora. Benvenuto a casa. ",
              person~ " è ora qui. ",
              "Solo un piccolo annuncio. " ~person~ " è arrivato!. ",
              "Perdonate l'interruzione, ma " ~person~ " è a casa!. ",
              "I miei sistemi stanno rilevando la presenza di ulteriori umani. " ~person~ " è stato identificato come: in casa. "
              "Bentornato "~person~"!. La casa si sta attivando!. ",
              "Benvenuto a casa "~person~"!. È bello rivederti!. Lasciami accendere la casa. ",
              "Beh, sembra che "~person~" sia finalmente a casa!. Preparerò la casa per te. ",
              "È bello vedere che sei tornato sano e salvo "~person~"!. Lasciami aprire la porta e preparare la casa. ",
              "Fantastico, "~person~" è tornato!. Permettimi di preparare la casa per te. "
            ] | random }}
            {%- endmacro -%}
            {{ benvenuto(person) }}
```

</details>

&nbsp;