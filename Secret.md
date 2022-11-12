# How to compile the Secret file

#### [Section 1](#section-1)

In this section there are entities read by Home Assistant

Input Select `Notify` [Required]

  > For text notifications to use as Default.<br>
  > Enter your text notification services with SERVICE_NAME ( `object_id` see notes at the end)
  > E.g. notify.nome_del_notificatore will be either "Name del notificatore" or "Name Del notificatore"
  > notify.geronimo will be "Geronimo", notify.family will be "Family", notify.telegram will be "Telegram"
  > notify.telegram_caio will be "Telegram Caio" or "TELEGRAM CAIO" or "TELEGRAM Caio" (case insensitive).

```yaml
# (Ref. `input_select.text_notify` in `hub_main.yaml` file)
text_notify_hub:
  - Telegram
  - News
  - News Telegram
  - Pushover
  - Discord
  - WhatsApp
  - Pushbullet
  - Test Nome NOTIFICA
  - Mobile App Oneplus A5010
  - Mobile App Macbook pro di Claudio
  - Pushover, Telegram, Mobile App Oneplus A5010
  - Mobile App Oneplus A5010, Telegram
  - Telegram, Discord
```

> entity_id = domain + [object_id][stateobj]
> For example, a device tracker of the type `device_tracker.oneplus_a5010` is thus subdivided
>

```
device_tracker.oneplus_a5010
\____________/.\___________/
      ^       ^       ^
      |       |       |
   domain +  dot  + object_id = entity_id (device_tracker.oneplus_a5010)
```

>
> Format: `<domain>.<object_id>` . Example: light.kitchen is an entity_id. Normally the dot identifies an entity_id.
> It is often confused with the "name" of the entity `object_id>` and the descriptive name `friendly_name`

> A descriptive name is something that a human being can easily read and remember ; O)
> instead of a numerical code or address and/or identifier.
> An entity_id that corresponds to " `light.kitchen` " may have as its descriptive name " `Chandelier Kitchen` "
> and as the name of the entity_id (better known as the object ID) " `kitchen` ".
> entity_id must always be written in lowercase, with the underscore instead of space and the point of division between domain and object.

Lists can be written in one of the following ways:

```yaml
# Modo 1
text_notify_hub: [
  "Telegram",
  "News Telegram",
  "Pushover, Telegram, Mobile App Oneplus A5010",
  "Telegram, Discord"
]

# Modo 2
text_notify_hub:
  - Telegram
  - News Telegram
  - Pushover, Telegram, Mobile App Oneplus A5010
  - Mobile App Oneplus A5010, Telegram
  - Telegram, Discord
```

#### [Section 2](#section-2)

In this section there are other services read by the Notifier app

NB: These options can be commented, deleted or set with `Null` if not used

> Data should be entered in the following way: <br>
> SERVICE: SERVICE-NAME ( `object_id` see notes at the end) or SERVICE PARAMETER
> Examples: <br>
> the service " `tts.google_say` " will be set thus **`tts_google: google_say`**<br>
> the service " `tts.google_translate_say` " (\_default*) **`tts_google: tts.google_translate_say`**
> Each service uses different names and parameters and according to your configuration in configuration.yaml
> Check your services, for each I have also included the link for configuration and/or information

[TTS Integration][tts] - [Google Translate][gtranslate]

```yaml
# Services
tts_google: google_translate_say # or google_say or as you called the service.
```

Google Assistant Addon - ([@AndBobsYourUncle][gassistant1]) ~ ([@marcelveldt][gassistant2]) ~ ([@Apipa169][gassistant3])

```yaml
notify_google: google_assistant
```

[Google Cloud][googlecloud]

```yaml
tts_google_cloud: google_cloud_say
```

[ReversoTTS component for HomeAssistant][reverso]

```yaml
reverso_tts: reversotts_say
```

[Dss Voip Notifier by @sdesalve][dssvoip] ([Gudia HassioHelp](https://hassiohelp.eu/2019/08/28/ricevere-chiamate-da-homeassistant-dss-voip-notifier/))

```yaml
sip_server_name: fritz.box:5060
```

[Alexa Actions][alexaactions] ([Wiki](https://github.com/keatontaylor/alexa-actions/wiki))

```yaml
notifier_alexa_actionable_skill_id: "" # amzn1.ask.skill.a12a1a1a-123a-1234-a123-12345678a00a
```

<!-- Addons -->

[gassistant1]: https://github.com/AndBobsYourUncle/hassio-addons
[gassistant2]: https://github.com/marcelveldt/hassio-addons-repo/tree/master/google-assistant-webserver
[gassistant3]: https://github.com/Apipa169/Assistant-Relay-for-Hassio
[dssvoip]: https://github.com/sdesalve/hassio-addons/tree/master/dss_voip

<!-- Home Assistant Reference -->

[googlecloud]: https://www.home-assistant.io/integrations/google_cloud/
[gtranslate]: https://www.home-assistant.io/integrations/google_translate/
[stateobj]: https://www.home-assistant.io/docs/configuration/state_object/
[tts]: https://www.home-assistant.io/integrations/tts/

[alexaactions]: https://github.com/keatontaylor/alexa-actions
[reverso]: https://github.com/rt400/ReversoTTS-HA