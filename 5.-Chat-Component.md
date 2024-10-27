# Chat Component
This chat component provides a messaging interface for all the users to communicate with other persons in real-time. This component handles past messages, sending new messages and checking if a user is blocked by the recipient. This component integrates with firebase authentication.
# Core Functionalities:
### Display messages
* This component displays messages and retrieves the history between the selected person and the user.
* Messages appear with the person’s avatar.
* Messages which are sent by the current user are styled with class “own”.
### Loading messages
* Here, when a person is selected by the user to chat, then the messages will be fetched and displayed by “loadMessages” function and the chats will be displayed between the user and the selected person.
* Hook used: useEffect
### Input field and send button: 
* This component allows the user to type and send messages to the selected person using the send button. Function used: sendMessage,  haandleSendMessage.
* After sending the message, the input field will be cleared to type a new message.
### Blocking logic:
* Here, the component checks whether the person is blocked by the user or the user is blocked by the person before sending a message. If any of the conditions is met, then the user will be notified and the message will not be sent.
