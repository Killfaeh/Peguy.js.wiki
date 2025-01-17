```javascript
// Create the notifications manager.
var notificationsManager = new NotificationsManager();
PEGUY.appendToScreen(notificationsManager);

// Display a message
var persistent = false; // If false, the message is hidden after several seconds, if true, the message stays
notificationsManager.push('<p>Hello world !</p>', persistent);
```
[Test it](https://www.suiseipark.com/Demos/Applications/PeguyJS/Demos/Components/common/NotificationsManager.html)