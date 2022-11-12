## Examples Alexa
- [Examples Alexa](#examples-alexa)
  - [Activate alexa and send a custom message only for Alexa](#activate-alexa-and-send-a-custom-message-only-for-alexa)
  - [(Alexa Boolean option) Activate Alexa and send the same message as the text notifications](#alexa-boolean-option-activate-alexa-and-send-the-same-message-as-the-text-notifications)
  - [You can use wait_time to increase the pause between messages](#you-can-use-wait_time-to-increase-the-pause-between-messages)
  - [Send a sound from home assistant (Note the following requirements and limitations)](#send-a-sound-from-home-assistant-note-the-following-requirements-and-limitations)
  - [In this example, you need the sensor.last_alexa and see Amazon Sounds](#in-this-example-you-need-the-sensorlast_alexa-and-see-amazon-sounds)
  - [Send tts and push message at the same time](#send-tts-and-push-message-at-the-same-time)
  - [How to use language and voice-id](#how-to-use-language-and-voice-id)
  - [How to use prosody and whisper](#how-to-use-prosody-and-whisper)
  - [For now, the media content is out of the message queue. There is no way to know the duration or the end of the playback](#for-now-the-media-content-is-out-of-the-message-queue-there-is-no-way-to-know-the-duration-or-the-end-of-the-playback)
### Activate alexa and send a custom message only for Alexa

```yaml
service: script.my_notify
data:
  alexa:
    message_tts: Speak only Alexa
```

### (Alexa Boolean option) Activate Alexa and send the same message as the text notifications

```yaml
service: script.my_notify
data:
  message: Primary message for text notifications.
  alexa: True
```

### You can use wait_time to increase the pause between messages

```yaml
service: script.my_notify
data:
  alexa:
    wait_time: 1
    push: true
    title: Segnale Orario
    message: >
      Cucù! Sono le {{now().strftime("%H:%M")}},  accipicchia!
    audio: soundbank://soundlibrary/foley/amzn_sfx_clock_ticking_01
```

### Send a sound from home assistant ([Note the following requirements and limitations][ssmlaudio])

The file used for this test can be found in the [sounds folder][assets]

```yaml
service: script.my_notify
data:
  alexa:
    message: test
    audio: https://YOURDOMAIN.duckdns.org/local/comic.mp3
```

### In this example, you need the [sensor.last_alexa](./Utility#sensor-last-alexa) and see [Amazon Sounds][amazonsounds]

```yaml
service: script.my_notify
data:
  alexa:
    message_tts: "Attenzione! Allerta Temporali"
    media_player: Last Alexa
    audio: >
      <audio src="soundbank://soundlibrary/weather/thunder/thunder_01"/>
```

### Send tts and push message at the same time

```yaml
service: script.my_notify
data:
  alexa:
    message_tts: Alpha one-two, this is X-ray two-three, ROGER, OUT
    push: true
```

### How to use language and voice-id

```yaml
service: script.my_notify
data:
  alexa:
    message: "Houston, we have a problem! "
    language: en-US
    voice: Matthew
```

```yaml
service: script.my_notify
data:
  alexa:
    message: "Houston, we have a problem, here!"
    language: en-US
    voice: Joey
```

### How to use prosody and whisper

```yaml
service: script.my_notify
data:
  alexa:
    message: >
      Parlo piano e a bassa voce. Sono le 11 Buonanotte e sogni d'oro!
    whisper: true
    rate: 80
    ssml_volume: 4.1
    type: tts
    volume: 0.4
```

### For now, the media content is out of the message queue. There is no way to know the duration or the end of the playback

```yaml
service: script.my_notify
data:
  alexa:
    media_content_id: Alexa.GoodMorning.Play
    media_content_type: sequence
    media_player: studio, last alexa
```

```yaml
service: script.my_notify
data:
  alexa:
    media_content_id: Alexa.FlashBriefing.Play
    media_content_type: sequence
    notifier: alexa_media_sala
```
