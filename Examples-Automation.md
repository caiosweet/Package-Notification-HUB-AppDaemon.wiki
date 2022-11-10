## Automations Examples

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
