# Jinja helper template

Put this code (copy and paste) into [templates](https://my.home-assistant.io/redirect/developer_template/).

```jinja
- {{ states 
| selectattr('object_id','match','notifier.*alexa', ignorecase=true)
| sort(reverse=false, attribute='entity_id')
| map(attribute='entity_id') | join('\n- ') }}
```

```yaml
- binary_sensor.notifier_alexa_speak
- button.notifier_alexa_ssml_reset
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


<table>
  <thead>
    <tr>
      <th width="500px">PREVIEW</th>
      <th width="500px">DESCRIPTION</th>
    </tr>
  </thead>
  <tbody>
  <tr width="600px">
<td>

<p align="center">
<img src="./assets/images/alexa.png" width="400">
<br><br>
</p>

</td>
<td>

1. Alexa switch
    > On/Off Alexa
    >
    > `input_boolean.notifier_alexa_switch`
2. Player alexa
    > 
    > `select.notifier_player_alexa`
3. Alexa type
    > 
    > 
    > `input_select.notifier_alexa_type`
4. Alexa method
    > 
    > `input_select.notifier_alexa_method`
5. Alexa ssml
    > Toggle automatic SSML mode on or off. During text processing, if this mode is active, it inserts the necessary tags to reproduce for example [Supported speechcons](https://developer.amazon.com/en-US/docs/alexa/custom-skills/speech-synthesis-markup-language-ssml-reference.html#supported-speechcons)
    > 
    > `input_boolean.notifier_alexa_ssml`
6. Alexa spek
    > In addition to indicating when Alexa is speaking, it contains the following attributes:
    > 
    > `binary_sensor.notifier_alexa_speak`

7. Alexa smart volume
    > `input_boolean.notifier_alexa_smart_volume`
    >
    > Smart volume, as far as possible, avoids call the service to set the volume, if this is equal.
8. Alexa voice
   > `input_select.notifier_alexa_voice`
9.  Alexa language
    > `input_select.notifier_alexa_language`
10. Alexa prosody pitch
    > `input_number.notifier_alexa_prosody_pitch`
11. Alexa prosody rate
    > `input_number.notifier_alexa_prosody_rate`
12. Alexa prosody volume
    > `input_number.notifier_alexa_prosody_volume`
    >
    > Modifies the volume, pitch, and rate of the tagged speech. [Prosody](https://developer.amazon.com/en-US/docs/alexa/custom-skills/speech-synthesis-markup-language-ssml-reference.html#prosody)
13. Alexa sml reset
    > `button.notifier_alexa_ssml_reset`
    > A simple button, to set the default values for the volume, pitch, and rate of the tagged speech SSML
14. Sensor Alexa
    > `sensor.notifier_player_alexa`
15. Group Alexa
    > `group.notifier_player_alexa`

</td>
</tr>

  </tbody>
</table>

### Binary sensor Notifier alexa speak attributes
```yaml
skill_id: amzn1.ask.skill.REDATC-
default_vol: 0.4
volume: 0.4
auto_volumes: false
message: Sono le 5:30, davvero.
media_player:
- media_player.sala
type: tts
language: it-IT
event_id: ''
audio: <audio src="soundbank://soundlibrary/foley/amzn_sfx_clock_ticking_01"/>
notifier: alexa_media
method: all
voice: Alexa
wait_time: 3
rate: 100
pitch: 0
ssml_volume: 0
whisper: false
ssml: true
```


