# Hub Alexa

- [Hub Alexa](#hub-alexa)

```jinja
{% for state in states | sort(reverse=false, attribute='entity_id') if 'attribution' in state.attributes -%}
{% if 'centro notifiche alexa' in state.attributes.attribution | lower %}
- {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```

```yaml
- binary_sensor.notifier_alexa_speak
- button.notifier_ssml_reset
- group.notifier_player_alexa
- input_boolean.notifier_alexa_smart_volume
- input_boolean.notifier_alexa_ssml
- input_boolean.notifier_alexa_switch
- input_number.notifier_alexa_prosody_pitch
- input_number.notifier_alexa_prosody_rate
- input_number.notifier_alexa_prosody_volume
- input_select.notifier_alexa_language
- input_select.notifier_alexa_method
- input_select.notifier_alexa_type
- input_select.notifier_alexa_voice
- select.notifier_player_alexa
- sensor.notifier_player_alexa
```
