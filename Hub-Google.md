# Hab Google

- [Hab Google](#hab-google)

```jinja
{% for state in states | sort(reverse=false, attribute='entity_id') if 'attribution' in state.attributes -%}
{% if 'centro notifiche google' in state.attributes.attribution | lower %}
- {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```

```yaml
- group.notifier_player_google
- input_boolean.notifier_google_switch
- input_select.notifier_tts_notify
- select.notifier_player_google
- sensor.notifier_player_google
```
