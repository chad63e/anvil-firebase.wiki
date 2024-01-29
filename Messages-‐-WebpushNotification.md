# WebpushNotification

## Class Description
`WebpushNotification` is an Anvil portable class designed for configuring web push notifications in Firebase Cloud Messaging (FCM). It allows you to specify various parameters such as title, body, icon, actions, and more, to create rich and interactive notifications.

## Attributes
- `title (str, optional)`: The notification's title.
- `body (str, optional)`: The body text of the notification.
- `icon (str, optional)`: URL of the icon image for the notification.
- `actions (list[WebpushNotificationAction], optional)`: A list of actions to be displayed within the notification.
- `badge (str, optional)`: URL of the image used as the notification's badge.
- `data (dict, optional)`: Arbitrary JSON data associated with the notification.
- `direction (str, optional)`: Direction for text display, options are ‘auto’, ‘ltr’, or ‘rtl’.
- `image (str, optional)`: URL of an image to be displayed in the notification.
- `language (str, optional)`: The language of the notification.
- `renotify (bool, optional)`: Indicates whether to renotify the user upon replacement of an old notification.
- `require_interaction (bool, optional)`: Indicates if the notification should remain active until user interaction.
- `silent (bool, optional)`: If true, the notification will be silent.
- `tag (str, optional)`: A tag identifying the notification.
- `timestamp_millis (int, optional)`: Timestamp of the notification in milliseconds.
- `vibrate (list[int], optional)`: Vibration pattern for the device's vibration hardware.
- `custom_data (dict, optional)`: Custom key-value pairs included in the notification.

## Constructor
#### `__init__(self, title=None, body=None, icon=None, actions=None, badge=None, data=None, direction="auto", image=None, language=None, renotify=False, require_interaction=False, silent=False, tag=None, timestamp_millis=None, vibrate=None, custom_data=None)`
Initializes a new instance of the `WebpushNotification` class with the specified notification parameters.

### Parameters:
- Parameters include options for setting the notification's appearance, behavior, and content.

## Methods
#### `to_dict()`
Converts the `WebpushNotification` object into a dictionary format for serialization and integration with Firebase SDKs.

## Usage Notes
- `WebpushNotification` is ideal for creating detailed and interactive web push notifications in FCM.
- As an Anvil portable class, it can be passed between client and server code within Anvil applications.
- This class provides a comprehensive way to define web push notifications, ensuring they are engaging and informative.

## Example
```python
from Firebase.messages import WebpushNotification, WebpushNotificationAction

# Creating a web push notification
webpush_notification = WebpushNotification(
    title="New Message",
    body="You have a new message in your inbox.",
    icon="https://example.com/icon.png",
    actions=[WebpushNotificationAction(action="view", title="View Message")],
    badge="https://example.com/badge.png"
)

# Converting the notification to a dictionary
webpush_notification_dict = webpush_notification.to_dict()
print(webpush_notification_dict)
```

In this example, a `WebpushNotification` is created with a title, body, icon, action, and badge. The `to_dict` method converts it into a dictionary format, ready for use with Firebase Cloud Messaging to deliver rich and interactive web push notifications.