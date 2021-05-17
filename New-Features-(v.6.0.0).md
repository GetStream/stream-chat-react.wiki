## CustomMessageActions

Current default actions for a `Message` include [‘edit’, ‘delete’, ‘flag’, ‘mute’, ‘pin’, ‘quote’, ‘react’, ‘reply’]. With v6, you now have the option to provide custom actions and their handlers, which are added to the top of the existing action list. To implement, add your own actions via the optional `customMessageActions` prop on `MessageList`. 

```
const yellActionHandler = (message: StreamMessage, event: React.BaseSyntheticEvent) => {
  // do something custom with the message and event
  window.alert(‘Yell Action Clicked!’);
}
const yellAction = { ‘Yell’: yellActionHandler }


<MessageList customMessageActions={yellAction} />
```
