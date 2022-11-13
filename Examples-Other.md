## Examples Notify

- [Examples Notify](#examples-notify)
  - [Multiple notification (friendly name)](#multiple-notification-friendly-name)
  - [Multiple notification (entity_id)](#multiple-notification-entity_id)
  - [Image + Multiple notification](#image--multiple-notification)

### Multiple notification (friendly name)

```yaml
service: script.my_notify
data:
  title: Attenzione
  message: 'Attenzione casa a fuoco'
  notify: mobile app mi 9, telegram # CHANGE ME
```

### Multiple notification (entity_id)

```yaml
service: script.my_notify
data:
  title: Attenzione
  message: 'Attenzione casa a fuoco'
  notify: notify.mobile_app_mi_9, notify.telegram # CHANGE ME
```

### Image + Multiple notification

```yaml
service: script.my_notify
data:
  title: Test Data
  message: 'Invio immagine'
  notify: notify.mobile_app_oneplus_a5010, telegram # CHANGE ME
  call_no_annuncio: 1
  image: >-
    https://hassiohelp.eu/wp-content/uploads/2020/11/Notifer-3.0-00-2-2048x1451.jpg
```
