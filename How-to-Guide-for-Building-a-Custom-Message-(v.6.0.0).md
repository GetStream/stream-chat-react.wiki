## How-to Guide for Building a Custom Message

Using pre-built UI components from the library, the following guide walks you through the process of building a custom `Message` component that looks great and comes packed with functionality. This component will be added to the `Channel` via its `Message` prop, and injected into our `ComponentContext`. 

All of the message UI components in this example have access to the `MessageContext`, and therefore can call the `useMessageContext` custom hook. The return value from this hook contains all of the values and functions needed to build the custom component.

#### UI Component Overview 
`Attachment` is a UI component to display the `Message` Attachments. The only required prop is the attachments themselves. 

`Avatar` displays the user’s image next to each `Message` text. The custom component will use the default circle shape and pull the image from the Message object. If the user does not have an image it will default to the initials of the user’s name.

`MessageOptions` is what will give the `Message` all of its functionality. Depending on the settings you have set on the app, users can edit, delete, flag, mute, pin, quote, react, and reply. This component will give the Messages the UI it needs for these actions. This component has access to the `useMessageContext` hook which provides the functionality needed to check for these user settings and permissions in order to render the correct buttons.

`MessageRepliesCountButton` is a simple UI component which renders the amount of replies, if any, that a `Message` has. For the custom component, the `handleOpenThread` function pulled from `MessageContext` will be used as the onClick functionality. This will allow users to click on the replies count, opening the thread for that `Message`.

`MessageStatus` will show a small `Avatar` in the corner of the `Message` when it has been read by another user. This component will also show when a message has been sent and delivered.

`MessageText` handles how the text gets rendered. It will check for translations, emojis, errors sending, and any markdown related text. `MessageText` will also render the `QuotedMessage` component, (showing inline responses) though this UI component can be overridden.

`ReactionSelector` shows the possible emoji reactions you can choose on a `Message`. This list of emojis can be customized, but this tutorial will use the default selector.

`SimpleReactionsList` is a list of emoji reactions that render below a `Message`. For this custom UI component, the emoji and the total count of reactions will be shown.

`MessageTimestamp` renders the time when the message was sent. This is auto-formatted but you can supply a different format if you desire. It has access to the message through the `MessageContext` so it’s easy to plug into any custom component.

#### How it all fits together
This is the sample code for the custom component using the above mentioned components. As you can see, these components are meant to be used as building blocks and should need minimal styling in order to achieve the design you're looking for. Utilizing the `useMessageContext` hook has given us the functionality needed for each piece of this message. For more reference, the default `Message` UI component from the SDK can give you a good idea of how you can build your own: [MessageSimple](https://github.com/GetStream/stream-chat-react/blob/master/src/components/Message/MessageSimple.tsx)).

<img src="https://github.com/GetStream/stream-chat-react/blob/master/screenshots/wiki/CustomMessage.png" alt="Custom Message UI Component for Chat" width="700"/>

```jsx
import React, { useRef } from ‘react’;

import {
 Attachment,
 Avatar,
 messageHasReactions,
 MessageOptions,
 MessageRepliesCountButton,
 MessageStatus,
 MessageText,
 MessageTimestamp,
 ReactionSelector,
 SimpleReactionsList,
 useMessageContext,
} from ‘stream-chat-react’;

import ‘./CustomMessage.scss’;

export const CustomMessage = () => {
 const {
   handleOpenThread,
   isReactionEnabled,
   message,
   reactionSelectorRef,
   showDetailedReactions
 } = useMessageContext();

 const messageWrapperRef = useRef<HTMLDivElement>(null);

 const hasReactions = messageHasReactions(message);

 return (
   <div className=‘message-wrapper’>
     <Avatar image={message.user?.image} />
     <div className=‘message-wrapper-content’>
       <MessageOptions
         displayLeft={false}
         handleOpenThread={handleOpenThread}
         messageWrapperRef={messageWrapperRef}
       />
       <div className=‘message-header’>
         <div className=‘message-header-name’>{message.user?.name}</div>
         <div className=‘message-header-timestamp’>
           <MessageTimestamp />
         </div>
       </div>
       {showDetailedReactions && isReactionEnabled && (
         <ReactionSelector
           detailedView
           latest_reactions={message.latest_reactions}
           own_reactions={message.own_reactions}
           reaction_counts={message.reaction_counts || undefined}
           ref={reactionSelectorRef}
         />
       )}
       <MessageText />
       <MessageStatus />
       {message.attachments && <Attachment attachments={message.attachments} />}
       {hasReactions && !showDetailedReactions && isReactionEnabled && (
         <SimpleReactionsList
           reaction_counts={message.reaction_counts || undefined}
           reactions={message.latest_reactions}
         />
       )}
       <MessageRepliesCountButton reply_count={message.reply_count} onClick={handleOpenThread} />
     </div>
   </div>
 );
};
```

