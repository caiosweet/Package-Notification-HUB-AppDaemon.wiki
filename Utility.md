
## Jinja Template Cards

## Create a card Lovelace with the help of jinja in dev-tools (for example the card for Alexa)

```yaml
type: entities
title: Alexa
entities:
{%- for state in states -%}
{% if 'centro notifiche' in state.attributes.package|default|lower and 'alexa' in
state.attributes.version|lower%}
  - entity: {{ state.entity_id -}}
{% endif %}
{%- endfor %}
```

&nbsp;

## Sensor

Here you find other sensors that are not strictly related to the package, but which I use in some example automations.

## Sensor Home Assistant Start

```yaml
sensor:
  - platform: command_line
    name: HA Start
    command: grep -m1 'Home Assistant initialized' home-assistant.log | awk '{ print $6, $7, $8, $9, $10 }'
############################################################################

## In order to use sensor.ha_start, set the info logs in this way

############################################################################
logger:
  default: warn
  logs:
    homeassistant.bootstrap: info
```

## [Sensor Last Alexa](https://github.com/custom-components/alexa_media_player/wiki#setting-up-a-last-alexa-sensor)

```yaml
# Old and Classic Last Alexa sensor
- platform: template
  sensors:
    last_alexa:
      value_template: >
        {{ states.media_player | selectattr('attributes.last_called','eq',True) | map(attribute='entity_id') | first }}

# Sensor Last Alexa based on the group.media_player_alexa (see hub extra)
- platform: template
  sensors:
    last_alexa:
      value_template: >
        {{ expand(states.group.media_player_alexa) | selectattr('attributes.last_called','eq',True) | map(attribute='entity_id') | first }}
```
