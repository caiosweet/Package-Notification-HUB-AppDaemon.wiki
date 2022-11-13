## Examples Google

- [Examples Google](#examples-google)
  - [Google Boolean option](#google-boolean-option)
  - [Media player list](#media-player-list)
  - [Send separate messages for TTS and Text notifications](#send-separate-messages-for-tts-and-text-notifications)
  - [Send a custom message only for Google](#send-a-custom-message-only-for-google)
  - [Mode](#mode)
  - [Priority](#priority)

### Google Boolean option
Activate Google and send the same message as the text notifications.

```yaml
service: script.my_notify
data:
  message: Message for text and google
  google: true
```

### Media player list

```yaml
service: script.my_notify
data:
  google:
    message: test more Google.
    media_player: media_player.red,media_player.black2
    volume: 0.5
```

### Send separate messages for TTS and Text notifications

```yaml
service: script.my_notify
data:
  notify: telegram
  message: Message only for telegram
  google:
    message: Message only for Google.
    media_player: media_player.red
    volume: 0.6
```

### Send a custom message only for Google

```yaml
service: script.my_notify
data:
  notify: 0
  google:
    message: Speek only Google.
    volume: 0.6
```

```yaml
service: script.my_notify
data:
  notify: 0
  message: Speek only Google.
  google: true
```

### Mode

```yaml
service: script.my_notify
data:
  google:
    mode: "{{is_state('sun.sun', 'above_horizon')}}"
    message: "message test with condition"
```

### Priority

```yaml
service: script.my_notify
data:
  notify: false
  google:
    priority: true
    message: This message will always play
```