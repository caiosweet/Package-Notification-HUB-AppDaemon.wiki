## Index

- [Index](#index)
  - [Blueprints](#blueprints)
  - [Login attempts failed](#login-attempts-failed)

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
