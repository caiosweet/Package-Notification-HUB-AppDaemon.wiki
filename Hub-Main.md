# Jinja helper template

Put this code (copy and paste) into [templates](https://my.home-assistant.io/redirect/developer_template/).

```jinja
- {{ states 
| selectattr('object_id','match','notifier.|centro_notifiche*', ignorecase=true)
| rejectattr('object_id','match','.*alexa|.*google', ignorecase=true)
| sort(reverse=false, attribute='entity_id')
| map(attribute='entity_id') | join('\n- ') }}
```

```yaml
- automation.centro_notifiche_configurazione_avvio
- binary_sensor.notifier_dnd
- binary_sensor.notifier_people_home
- button.notifier_last_message
- group.notifier_automations
- group.notifier_group_notification
- group.notifier_group_volumes
- group.notifier_location_tracker
- input_boolean.notifier_guest_mode
- input_boolean.notifier_holidays
- input_boolean.notifier_html_mode
- input_boolean.notifier_phone_notifications
- input_boolean.notifier_priority_message
- input_boolean.notifier_screen_notifications
- input_boolean.notifier_speech_notifications
- input_boolean.notifier_text_notifications
- input_boolean.notifier_tts_clock
- input_boolean.notifier_wrap_text
- input_button.notifier_reset_config
- input_datetime.notifier_end_holidays
- input_datetime.notifier_end_weekdays
- input_datetime.notifier_start_afternoon
- input_datetime.notifier_start_early_morning
- input_datetime.notifier_start_evening
- input_datetime.notifier_start_holidays
- input_datetime.notifier_start_late_night
- input_datetime.notifier_start_morning
- input_datetime.notifier_start_night
- input_datetime.notifier_start_weekdays
- input_number.notifier_afternoon_volume
- input_number.notifier_early_morning_volume
- input_number.notifier_evening_volume
- input_number.notifier_intercom_volume
- input_number.notifier_late_night_volume
- input_number.notifier_morning_volume
- input_number.notifier_night_volume
- input_number.notifier_tts_wait_time
- input_select.notifier_language
- input_select.notifier_phone_notify
- input_text.notifier_called_number
- input_text.notifier_intercom_message
- input_text.notifier_last_message
- select.notifier_text_notify
- sensor.notifier_config
- sensor.notifier_day_period
- sensor.notifier_day_period_volume
- sensor.notifier_debug_error
- sensor.notifier_text_notify
````
