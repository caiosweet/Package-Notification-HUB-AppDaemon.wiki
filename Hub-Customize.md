# Jinja helper template

## Helper for customization based on object_id (english version)

Put this code (copy and paste) into [templates](https://my.home-assistant.io/redirect/developer_template/).
```jinja
{% set match_entity = states | selectattr('object_id','match','notifier.*|my_notify.*|centro_notifiche')
 | sort(attribute='entity_id') %}
homeassistant:
  customize:
    package.cn:
      extra_attributes: &extra_attributes
        attribution: "Centro Notifiche 🔔 Caio & Gianpi by hassiohelp.eu"
{%- for item in match_entity %}
    {{ item.entity_id }}:
      friendly_name: "{{ item.object_id | replace('notifier','') | slugify(' ') | capitalize }}"
      icon: "{{ iif(item.attributes.icon is defined, item.attributes.icon, 'mdi:CHENGE_ME') }}"
      <<: *extra_attributes
{%- endfor %}
```

## Empty scheme

Put this code (copy and paste) into [templates](https://my.home-assistant.io/redirect/developer_template/), to have an empty template on which to customize all entities to your liking

```jinja
{% set match_entity = states | selectattr('object_id','match','notifier.*|my_notify.*|centro_notifiche')
 | sort(attribute='entity_id') %}
homeassistant:
  customize:
    package.cn:
      extra_attributes: &extra_attributes
        attribution: "Centro Notifiche 🔔 Caio & Gianpi by hassiohelp.eu"
{%- for item in match_entity %}
    {{ item.entity_id }}:
      friendly_name: "CHENGE_ME"
      icon: "CHENGE_ME"
      <<: *extra_attributes
{%- endfor %}
```
## Helper for customizations based on the existing file

Put this code (copy and paste) into [templates](https://my.home-assistant.io/redirect/developer_template/).
```jinja
{% set match_entity = states | selectattr('object_id','match','notifier.*|my_notify.*|centro_notifiche')
 | sort(attribute='entity_id') %}
homeassistant:
  customize:
    package.cn:
      extra_attributes: &extra_attributes
        attribution: "Centro Notifiche 🔔 Caio & Gianpi by hassiohelp.eu"
{%- for item in match_entity %}
    {{ item.entity_id }}:
      friendly_name: "{{ item.name }}"
      icon: "{{ iif(item.attributes.icon is defined, item.attributes.icon, 'mdi:CHENGE_ME') }}"
      <<: *extra_attributes
{%- endfor %}
```
