# New Features

## Latest version
- Now, you can manage your configuration with a simple interface using the blueprint. [See new installation method.](https://github.com/caiosweet/Package-Notification-HUB-AppDaemon/wiki#installation)
- The secret file is no longer needed.
- Home Assistant `Start/Final Write/Close/Stop/Restart automation` is built into the blueprint.
- If you have an installation with HassOS (Home Assistant Operating System), the package can be downloaded automatically.
  > __Warning__ with other installation systems has not been tested (e.g. ha-supervised, ha-container )

## Recently
* Alexa - Added automatic SSML. - Ability to use entity_id, friendly_name or both for the media_player option. - Mobile Push and Dropin notification (not work during dnd mode).
* Added support for multimedia content (used media_extractor component for Google).
* Added management of Whatsapp messages. ([How to configure it](https://www.callmebot.com/blog/free-api-whatsapp-messages/))
* Added HTML management in Telegram messages.

* Improvments in management of companion app messages
* Management of Email, Gotify, Pushover, Pushbullet, Discord messages
* Google Home: added resume stream function after TTS
* Actionable Notifications with Companion app, Alexa and Telegram
* Messages to multiple notification service