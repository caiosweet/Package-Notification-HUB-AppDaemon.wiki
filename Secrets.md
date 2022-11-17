# How to compile the Secret file

#### [Section 1](#section-1)

In this section there are entities read by Home Assistant (**Required**).

Drop-down menu for text notifications to use as default.<br>
Enter your text notification services with SERVICE_NAME (see `Note State Objects` at the end)<br>

  > some examples are:
  >
  > `notify.nome_del_notificatore` will be either "*Nome del notificatore*" or "*Nome Del notificatore*" <br>
  > `notify.geronimo` will be "*Geronimo*", `notify.family` will be "*Family*", `notify.telegram` will be "*Telegram*" <br>
  > `notify.telegram_caio` will be "*Telegram Caio*" or "*TELEGRAM CAIO*" or "*TELEGRAM Caio*" (case insensitive).

```yaml
# (Ref. `input_select.notifier_text_notify` in `hub_main.yaml` file)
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

&nbsp;

#### [Section 2](#section-2)

In this section there are other services read by the Notifier app

Data should be entered in the following way: <br>
service: SERVICE_NAME ( see `Note State Objects` at the end) or SERVICE_PARAMETER

> Examples: <br>
> The service "`tts.google_say`" will be set thus **`tts_google: google_say`** <br>
> The service "`tts.google_translate_say`" becomes **`tts_google: tts.google_translate_say`** <br>
> The service for "CloudItaliaOrchestra.it VoIP provider" wil be **`sip_server_name: voip.eutelia.it`**
> 
> Each service uses different names and parameters and according to your configuration in configuration.yaml
> 
> Check your services. For each service, I have also included the link for configuration and/or information

[TTS Integration][tts] - [Google Translate][gtranslate]

```yaml
# default google_translate_say
tts_google: google_translate_say
```

Google Assistant Addon - ([@AndBobsYourUncle][gassistant1]) ~ ([@marcelveldt][gassistant2]) ~ ([@Apipa169][gassistant3])

```yaml
# default google_assistant
notify_google: google_assistant
```

[Google Cloud][googlecloud] 

```yaml
# default google_cloud
tts_google_cloud: google_cloud_say
```

[ReversoTTS component for HomeAssistant][reverso]

```yaml
# default reversotts_say
reverso_tts: reversotts_say
```

[Dss Voip Notifier by @sdesalve][dssvoip] ([Gudia HassioHelp](https://hassiohelp.eu/2019/08/28/ricevere-chiamate-da-homeassistant-dss-voip-notifier/))

```yaml
# default fritz.box:5060
sip_server_name: fritz.box:5060
```

[Alexa Actions][alexaactions] ([Wiki](https://github.com/keatontaylor/alexa-actions/wiki))

```yaml
# default ""
# notifier_alexa_actionable_skill_id:  amzn1.ask.skill.a12a1a1a-123a-1234-a123-12345678a00a
notifier_alexa_actionable_skill_id: ""
```

<details>
<summary>Note State Objects - Click to expand</summary>

```bash
# entity_id = domain + object_id dot separated.
# For example, a device tracker of the type `device_tracker.oneplus_a5010` is thus subdivided

device_tracker.oneplus_a5010
\____________/.\___________/
      ^       ^       ^
      |       |       |
   domain +  dot  + object_id = entity_id --> device_tracker.oneplus_a5010
```

Ref. [object_id][stateobj]

> Format: `<domain>.<object_id>` . Example: light.kitchen is an entity_id. Normally the dot identifies an entity_id.
> It is often confused with the "name" of the entity `object_id>` and the descriptive name `friendly_name`
>
> N.B. A descriptive name is something that a human being can easily read and remember ; O)
> instead of a numerical code or address and/or identifier.
> An entity_id that corresponds to " `light.kitchen` " may have as its descriptive name " `Chandelier Kitchen` "
> and as the name of the entity_id (better known as the object ID) " `kitchen` ".
> entity_id must always be written in lowercase, with the underscore instead of space and the point of division between domain and object.

There are two ways to write a list:

```yaml
# Mode 1
text_notify_hub: [
  "Telegram",
  "News Telegram",
  "Pushover, Telegram, Mobile App Oneplus A5010",
  "Telegram, Discord"
]

# Mode 2
text_notify_hub:
  - Telegram
  - News Telegram
  - Pushover, Telegram, Mobile App Oneplus A5010
  - Mobile App Oneplus A5010, Telegram
  - Telegram, Discord
```
</details>

&nbsp;

**NB: These options can be deleted, if your service matches the default one or set with `Null` or simply commented if not used.**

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

<!-- Others -->

[alexaactions]: https://github.com/keatontaylor/alexa-actions
[reverso]: https://github.com/rt400/ReversoTTS-HA