# Hub Customize

```jinja
homeassistant:
  customize:
{%- for state in states | sort(reverse=false, attribute='entity_id') 
  if 'attribution' in state.attributes and 'icon' in state.attributes -%}
{% if 'centro notifiche' in state.attributes.attribution | lower %}
    {{ state.entity_id -}}:
      friendly_name: "{{ state.name }}"
      icon: "{{ state.attributes.icon }}"
{%- endif %}
{%- endfor %}
```

## Empty scheme

```jinja
homeassistant:
  customize:
{%- for state in states | sort(reverse=false, attribute='entity_id') if 'attribution' in state.attributes -%}
{% if 'centro notifiche' in state.attributes.attribution | lower %}
    {{ state.entity_id -}}:
      friendly_name: ""
      icon: ""
{%- endif %}
{%- endfor %}
```
