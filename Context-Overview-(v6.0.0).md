The most notable context update for this new major version is the removal of `ChannelContext`. We’ve broken this down into smaller, easier-to-digest parts, with similarly grouped logic and functionality: `ChannelActionContext`, `ChannelStateContext`, `ComponentContext`, and `TypingContext`.

Any old context references to `useChannelContext()` or `useContext(ChannelContext)` will no longer work. The snippets below shows what you'll need to do for old `ChannelContext` selections:

**Pre version 6**
```
const { messages, openThread } = useChannelContext();
```

**Version 6**
```
const { messages } = useChannelStateContext();
const { openThread } = useChannelActionContext();
```

Both `ChatContext` and `TranslationContext` did not change.

Here is a complete list of the Context Providers in v6:

[ChatContext](https://github.com/GetStream/stream-chat-react/blob/master/src/context/ChatContext.tsx)

[TranslationContext](https://github.com/GetStream/stream-chat-react/blob/master/src/context/TranslationContext.tsx)

[ChannelActionContext](https://github.com/GetStream/stream-chat-react/blob/master/src/context/ChannelActionContext.tsx) - provides all of the action properties for a `Channel`.
- **addNotification** Function to add a temporary notification to the message list, will be removed after 5 seconds. Takes a string for the text of the notification and a type.
- **closeThread** The function to close the currently open Thread
- **dispatch** The dispatch function for the ChannelStateReducer
- **editMessage** A function that takes a message to be edited
-  **loadMore** The function to load next page/batch of messages (used for pagination)
-  **loadMoreThread** The function to load next page/batch of messages in a currently active/open Thread (used for pagination)
-  **onMentionsClick** The function to execute when @mention is clicked in message, takes a DOM click event object and an array of mentioned users
-  **onMentionsHover** The function to execute when @mention is hovered on message, takes a DOM click event object and an array of mentioned users
-  **openThread** The function to execute when replies count button is clicked, takes the parent message of thread which needs to be opened and DOM click event
-  **removeMessage** The function to remove a message from MessageList, handled by the Channel component. Takes a [message object](https://getstream.io/chat/docs/javascript/message_format/?language=javascript)
-  **retrySendMessage** The function to resend a message, handled by the Channel component. Takes a [message object](https://getstream.io/chat/docs/javascript/message_format/?language=javascript)
-  **sendMessage** The function to send a message on channel, takes a [message object](https://getstream.io/chat/docs/javascript/message_format/?language=javascript)
- **setQuoteMessage** The function to set a quoted message in state, which then will be sent with the sendMessage payload, takes a [message object](https://getstream.io/chat/docs/javascript/message_format/?language=javascript)
-  **updateMessage** The function to update a message on channel, takes a [message object](https://getstream.io/chat/docs/javascript/message_format/?language=javascript)

[ChannelStateContext](https://github.com/GetStream/stream-chat-react/blob/master/src/context/ChannelStateContext.tsx) - provides all of the state properties and logic for a `Channel`.
- **acceptedFiles** An string array of accepted files for the Channel
- **channel** The currently active channel
-  **emojiConfig** The configuration for Emojis
-  **error** Error object (if any) in loading the channel, otherwise null
-  **hasMore** If the channel has more messages to paginate through
-  **loading** Boolean for the channel loading state
-  **loadingMore** Boolean for the channel loading more messages
-  **maxNumberOfFiles** The max number of files in a Channel
-  **members** Members of this channel (members are permanent, watchers are users who are online right now)
-  **messages** Array of [message objects](https://getstream.io/chat/docs/javascript/message_format/?language=javascript)
-  **multipleUploads** Boolean showing whether there are multiple uploads
-  **mutes** Muted users for a channel
- **notifications** Temporary notifications added to the message list on specific user/message actions

-  **pinnedMessages** Messages that are pinned in the Channel
- **quotedMessage** An inline message reply to another message
-  **read** The read state for each channel member
-  **thread** The parent message for a Thread, if there is one, otherwise null
-  **threadHasMore** Boolean showing if there are more messages available in current active thread, set to false when the end of pagination is reached
-  **threadLoadingMore** If the thread is currently loading more messages
-  **threadMessages** Array of messages within a Thread
-  **watcherCount** The number of watchers on the Channel
-  **watchers** An array of users who are currently watching the channel
-  **watcher_count** Count of watchers

[ComponentContext](https://github.com/GetStream/stream-chat-react/blob/master/src/context/ComponentContext.tsx) - this new context provides UI component override options for maximum customization. All UI overrides that target children of the `Channel` component must now be placed as `Channel` component props in order to be injected into the `ComponentContext`.

[TypingContext](https://github.com/GetStream/stream-chat-react/blob/master/src/context/TypingContext.tsx) - exposes the `useTypingContext` hook and returns an object of currently typing users, with key as the user ID and value as the user details object.

[MessageContext](https://github.com/GetStream/stream-chat-react/blob/master/src/context/MessageContext.tsx) - brand new in v6 and provides data from the `Message` component to its child UI components by exposing the `useMessageContext` hook. With all necessary `Message` component logic grouped into one context, our `Message` UI components are highly composable and we’ve improved the ability to create a custom component.

**Note:** If you're using a custom message component, you'll need to grab the message data from this context now, instead of props. `const { message } = useMessageContext();` instead of `props.message`.


[MessageInputContext](https://github.com/GetStream/stream-chat-react/blob/master/src/context/MessageInputContext.tsx) - brand new in v6 and provides data to the Input prop in [MessageInput](https://github.com/GetStream/stream-chat-react/blob/master/src/components/MessageInput/MessageInput.tsx). The value of `MessageInputContext` is the combination of the MessageInputProps, MessageInputState (returned by the `useMessageInputState` hook), and cooldownTimerState (returned by the `useCooldownTimer` hook) via the `MessageInput` component. Grouping all of the `MessageInput` component logic together in this context makes creating your own input component much more straightforward.