# Frequently Asked Questions

- [Frequently Asked Questions](#frequently-asked-questions)
  - [Problem](#problem)
    - [Intercom send duplicate messages](#intercom-send-duplicate-messages)
    - [With the telegram service, I do not receive the images](#with-the-telegram-service-i-do-not-receive-the-images)
    - [I get the messages, but Alexa or Google don't work](#i-get-the-messages-but-alexa-or-google-dont-work)
    - [Phone Manager](#phone-manager)
  - [Use](#use)
    - [How can I quickly try sending notifications?](#how-can-i-quickly-try-sending-notifications)

## Problem

### Intercom send duplicate messages

Make sure you haven't created more than [one automation](https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/issues/44) with the blueprint

### With the telegram service, I do not receive the images

You did not put the telegram name in the notification service. Please look [Integration Examples](./Examples-Integration).

### I get the messages, but Alexa or Google don't work

Please check first if Alexa and Google services works, sending a message from dev-tools.

```yaml
# Alexa service
service: notify.alexa_media
data:
  # replace 'echo' with your own media player
  target: media_player.echo
  data:
    type: tts
  message: >
    I think send messages is the best. This is my mind.
```

```yaml
# Google service
service: tts.google_translate_say
data:
  # replace 'red' with your own media player
  entity_id: media_player.red
  message: I think send messages is the best. This is my mind.

```

### Phone Manager

> When I try to forward a call with callmebot I get an error in the log: `Error in phone notification`

You need to authorize CallMeBot to contact you **[here](https://api2.callmebot.com/txt/auth.php)**. This is required to avoid spam.


## Use

### How can I quickly try sending notifications?

From the development tools select script.my_notify and enter the parameters. [Please, see Examples section](./Examples)

```yaml
service: script.my_notify
data:
  notify: false
  alexa:
    whisper: true
    push: true
    message: I want to tell you a secret.
    volume: 0.5
```

For Alexa, if the native service work, try sending this message from dev-tools using scrript.my_notify

```yaml
service: script.my_notify
data:
  notify: false
  alexa:
    message: Were you planning on sending messages, here?
    media_player: test
```
