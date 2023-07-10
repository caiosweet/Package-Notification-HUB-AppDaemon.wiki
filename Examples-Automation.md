## Index

- [Index](#index)
  - [Blueprints](#blueprints)
  - [Login attempts failed](#login-attempts-failed)
  - [Welcome message](#welcome-message)

&nbsp;

### Blueprints

1. [📱 Centro Notifiche - Mobile, Telegram and Alexa Actionable Notifications 📣](https://github.com/jumping2000/ha-templates/tree/main/blueprints/cn_actionable)
2. [📱 Centro Notifiche and not only - Network Notification 📣](https://github.com/jumping2000/ha-templates/tree/main/blueprints/cn_network)

[Index](#index)

### Login attempts failed

<details>
<summary>Click to expand</summary>

```yaml
---
automation:
  - alias: Centro Notifiche - Accesso Fallito
    description: >
      Tentativo di accesso o richiesta con autenticazione non valida.
      IP bloccato per troppi tentativi di accesso.

      Login attempt or request with invalid authentication.
      Banned IP for too many login attempts.
    mode: queued
    initial_state: true
    trigger:
      - platform: persistent_notification
        update_type:
          - added
        notification_id: ip-ban
      - platform: persistent_notification
        update_type:
          - added
        notification_id: http-login
    condition: "{{ trigger.notification.message is defined }}"
    action:
      - variables:
          message: "{{ trigger.notification.message }}"
          ban: "{{ trigger.notification.notification_id == 'ip-ban' }}"
          ipv4: >
            {{ (message | regex_findall(find='(?:\d{1,3}\.){3}\d{1,3}'))[0] }}
          icon: "{{ iif(ban, '⛔️', '🚫') }}"
          access: "{{ iif(ban, 'Negato', 'Fallito') }}"
      - service: persistent_notification.dismiss
        data:
          notification_id: http-login
      - service: script.my_notify
        data:
          title: "{{ icon }} Home Assistant Accesso {{ access }}."
          message_tts: &tts_access_msg "Attenzione. Accesso {{ access }}"
          message: |
            {{ icon }} Accesso {{ access }}: {{ ipv4 }}
            {{ as_timestamp(trigger.notification.created_at) | timestamp_custom('%X', true, now()) }}

          link: &link_tracker >-
            http://www.ip-tracker.org/locator/ip-lookup.php?ip={{ ipv4 }}
          notify: mobile app pixel 7, pushover, telegram
          priority: 1
          alexa:
            message: *tts_access_msg
          google:
            message: *tts_access_msg
          pushover:
            priority: 1
            url: *link_tracker
            url_title: IP Tracker
          mobile:
            url: *link_tracker
            clickAction: *link_tracker
```

</details>

[Index](#index)

### Welcome message

<details>
<summary>Click to expand</summary>

```yaml
---
automation:
  - alias: Centro Notifiche - Benvenuto
    description: "Welcome Message"
    mode: restart
    # initial_state: true
    trigger:
      - platform: state
        entity_id: binary_sensor.notifier_people_home
        for: "00:02:00"
    variables:
      current_people: "{{ trigger.to_state.attributes.entity | default([], true) }}"
      previous_people: "{{ trigger.from_state.attributes.entity | default([], true) }}"
      people: "{{ current_people | reject('in', previous_people) | map('state_attr', 'friendly_name') | list }}"
      total_people: "{{ state_attr('group.notifier_location_tracker', 'entity_id') | count }}"
    condition: 
      - "{{ is_state('binary_sensor.notifier_people_home', 'on') }}"
      - "{{ not not people }}"
    action:
      - service: script.my_notify
        data:
          call_no_annuncio: 1
          google: true
          alexa:
            type: announce
          title: Welcome to Home
          benvenuto: >-
            {%- macro single(person) -%}
            {{ [
              "Finalmente a casa " ~person~ " ",
              "Indovina chi è a casa? è " ~person~ " ",
              person + " è ora in casa. ",
              "Sei a casa " ~person~ ". Sentivo nostalgia di te. ",
              "La nostra casa è ora completa, ripòsati e rilàssati! " ~person~ " ",
              "La vita è come una canzone, sei di nuovo al posto tuo, " ~person~ " ",
              "Ehilà!. " ~person~ " Di nuovo a casa!. ",
              "Toc toc. Chi c'è qui? è " ~person~ " ",
              person~ "!. Tu sei a casa!.",
              "Conosco un segreto!. " ~person~ " è a casa!. ",
              "Sto percependo un disturbo nella forza.. " ~person~ " deve essere a casa!. ",
              "E la casa diventa una casa, con la presenza di " ~person~ " ",
              person~ " è qui ora. Felice di rivederti. ",
              person~ " è ora qui. ",
              "Solo un piccolo annuncio. " ~person~ " è qui!. ",
              "Perdonate l'interruzione, ma " ~person~ " è a casa!. ",
              "I miei sistemi stanno rilevando la presenza di ulteriori umani. Lo stato di " ~person~ " è: in casa. "
              ~person~ "!. La casa si sta attivando!. ",
              "Welcome! " ~person~ "!. È bello rivederti!. Lasciami accendere la casa. ",
              "Beh, sembra che " ~person~ " sia finalmente a casa!. Preparerò la casa per te. ",
              "È bello vedere che sei di nuovo qui "~person~"!. Lasciami aprire la porta e preparare la casa. ",
              "Fantastico, " ~person~ " è tra noi!. Permettimi di preparare la casa per te. "
            ] | random }}
            {%- endmacro -%}

            {%- macro multiple(persons) -%}
            {{ [
              "Finalmente! " ~persons~ ", siente di nuovo qui con me. ",
              "Indovina chi è tornato a casa? Sono " ~persons~ " ",
              persons + " sono ora in casa. ",
            ] | random }}
            {%- endmacro -%}

            {%- macro all(persons) -%}
            {{ [
              "La nostra casa è ora completa. ",
              "Ci siamo tutti, non manca più nessuno. Faccio l'appello: " ~persons~ " ",
              " Bene bene. La famiglia è al completo. ",
            ] | random }}
            {%- endmacro -%}

            {% if people | count == 1 -%}
              {{ single(people[0]) }}
            {% elif people | count == total_people -%}
              {{ all(people) }}
            {% else -%}
              {{ multiple([people[:-1] | join(', '), 'e', people[-1]] | join(' ')) }}
            {% endif -%}
```

</details>

[Index](#index)