# Typing Indicator
This feature is meant to update the users on whether the other participant is actively typing. Built using React and Firebase, it makes this interaction smooth, as it would be updating in real-time about the status of the user on the other end.

UI: In the chat interface, this little animated indicator appears as "User is typing.". The UI is designed such that it perfectly fits within the chat interface and does not cause any disturbance for the users.

## Imports Used:

* React and Hooks: useEffect, useState
* Redux: For managing global state
* CSS Styles: "typingIndicator.css" (custom styles for typing animation)
* Firebase Realtime Database: For real-time tracking of typing status

## Feature Flow:

**User starts typing:** The indicator listens for keypress events that set the typing status to true in both the Redux store and Firebase Database when a user starts typing.

**Broadcast Typing Status:** It starts updating the typing status in Firebase; hence, the updates should reflect on the other users currently in the same chat.

**User Stops Typing: **The flag of typing status is set to false when the user stops typing or on every input submit.

**Listen for Other Users' Typing Status:** Firebase notifies other users about the typing status and decides internally whether to show a typing indicator in their chat interface.