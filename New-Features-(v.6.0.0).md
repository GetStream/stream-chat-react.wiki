## Custom Message Actions

Current default actions for a `Message` include [‘edit’, ‘delete’, ‘flag’, ‘mute’, ‘pin’, ‘quote’, ‘react’, ‘reply’]. With v6, you now have the option to provide custom actions and their handlers, which are added to the top of the existing action list. To implement, add your own actions via the optional `customMessageActions` prop on `MessageList`. 

```
const yellActionHandler = (message: StreamMessage, event: React.BaseSyntheticEvent) => {
  // do something custom with the message and event
  window.alert(‘Yell Action Clicked!’);
}

const yellAction = { ‘Yell’: yellActionHandler }


<MessageList customMessageActions={yellAction} />
```

<img src="https://github.com/GetStream/stream-chat-react/blob/master/screenshots/wiki/CustomActions.png" alt="Custom Message Action" width="500"/>

## Custom Triggers

New in v6 is the ability to completely override our default `MessageInput` trigger behavior by using the new `TriggerProvider` prop on `Channel`. This component defaults to [DefaultTriggerProvider](https://github.com/GetStream/stream-chat-react/blob/master/src/components/MessageInput/DefaultTriggerProvider.tsx).

You’ll notice the `TriggerProvider` prop is unique to our library in that it’s a Context Provider, instead of a React component or primitive type. When overridden, the value from this provider will be injected into the `autocompleteTriggers` value of the `MessageInputContext`, rather than the `DefaultTiggerProvider` value. This allows you to avoid the hook calls that assemble our standard trigger logic, if desired. This value is then consumed by the `ChatAutoComplete` component and its children.

Please see the link from the main Wiki [menu here]((https://github.com/GetStream/stream-chat-react/wiki/How-to-Guide-for-Building-a-Custom-MessageInput-and-Customizing-the-Default-MessageInput-(v.6.0.0))) for more information and to view the example code (from the below screenshot) that enables the ‘#’ character as a trigger.

<img src="https://github.com/GetStream/stream-chat-react/blob/master/screenshots/wiki/CustomTrigger.png" alt="Custom Trigger Screenshot" width="500"/>

## Channel Search

[ChannelSearch](https://github.com/GetStream/stream-chat-react/blob/master/src/components/ChannelSearch/ChannelSearch.tsx) is a new UI component that searches for chat users. It can be used standalone or used in the `ChannelList` via the `showChannelSearch` prop (default is false). The input searches for users by default, but the `searchFunction` prop can be used to override this out of the box behavior. Selection of a search result will set the active channel with the selected user.

<img src="https://github.com/GetStream/stream-chat-react/blob/master/screenshots/wiki/ChannelSearch.png" alt="Channel Search Component Screenshot" width="400"/> <br/>

<img src="https://github.com/GetStream/stream-chat-react/blob/master/screenshots/wiki/ChannelSearchSearching.png" alt="Channel Search UI Component" width="400"/>

## Quoted Messages

Message quoting is a new feature that allows you to respond to an individual message in the `MessageList`, without initiating a `Thread`. A new message will be sent to the `Channel` with the [QuotedMessage](https://github.com/GetStream/stream-chat-react/blob/master/src/components/Message/QuotedMessage.tsx) UI component added. The message will display both the original, quoted message and the follow-up, response message. The newly added `Reply` message action starts the process and adjusts the `MessageInput` UI to denote the quoting. Utilize the `disableQuotedMessages` prop on the `MessageList` to disable this functionality; defaults to false.

<img src="https://github.com/GetStream/stream-chat-react/blob/master/screenshots/wiki/QuotedMessageActions.png" alt="Quoted Message with message action for Chat Screenshot" width="700"/> <br/>

<img src="https://github.com/GetStream/stream-chat-react/blob/master/screenshots/wiki/QuotedMessageInput.png" alt="Quoted Message Inline for Chat Screenshot with reply" width="700"/> <br/>

<img src="https://github.com/GetStream/stream-chat-react/blob/master/screenshots/wiki/QuotedMessage.png" alt="Quoted Message Inline for Chat Screenshot" width="700"/> <br/>


## Cooldown Timer

The [CooldownTimer](https://github.com/GetStream/stream-chat-react/blob/master/src/components/MessageInput/hooks/useCooldownTimer.tsx) is a custom UI component that displays the slow mode cooldown timer. A use case for this feature could be a livestream event where the chat administrators wish to prevent users from barraging the chat box all at once.

This feature is enabled for a channel server-side, with your specified number of seconds as the `cooldownInterval` argument for the `enableSlowMode` method. If enabled, the `MessageInput` will temporarily disable after sending a message, and the CooldownTimer on the left side of the input will count down until it reaches 0, at which point all functionality for the input will be restored.

<img src="https://github.com/GetStream/stream-chat-react/blob/master/screenshots/wiki/CooldownTimerTyping.png" alt="Cooldown Timer for Chat" width="700"/> <br/>

<img src="https://github.com/GetStream/stream-chat-react/blob/master/screenshots/wiki/CooldownTimerCount.png" alt="Cooldown Timer for chat with countdown" width="700"/>

```
const { StreamChat } = require('stream-chat');
require('dotenv/config');

const enableSlowMode = async () => {
 const client = StreamChat.getInstance(
   'yourAPIKey',
   'yourToken'
 );

 const [channel] = await client.queryChannels({
   cid: 'theChannelId',
 });

 const response = await channel.enableSlowMode(10);
 return response;
};

enableSlowMode().then(console.log);
```

## Keycode Submission Keys

Currently, `MessageInput` uses Enter as the default submission key and Shift+Enter is the default for creating a new line. The new prop `keycodeSubmitKeys` on the `MessageInput` component, if provided, will override the default submit value and Enter will then only create a new line. Shift+Enter [16, 13] will still always create a new line, unless it’s included in the array of values provided in this prop.

```
<MessageInput keycodeSubmitKeys={[[16,13]]} />
```


