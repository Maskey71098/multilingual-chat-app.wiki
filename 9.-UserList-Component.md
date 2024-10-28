# UserList Component
This component is a visual element in the chat application, contributing to the user interface by showing the participants and their conversation status. It is built using React and styled via an external CSS file userList.css

The UserList component renders a single user in a formatted list item that contains:
* A user avatar (profile picture).
* The username of the user.
* The last message exchanged with that user, or a prompt to "Start conversation here!" if no message history exists.
# Core Functionalities
### Avatar Rendering:
The component checks if the user object has a nested avatar property and displays the provided avatar image. If no avatar is available, it falls back to a default image (./avatar.png).
### Username Display:
The username of the user is conditionally rendered. The component ensures that even if some parts of the user object are missing, the username will be displayed correctly using optional chaining (user?.username).
### Message Display:
The last message exchanged between the current user and the displayed user is rendered in a paragraph (p tag). If there is no message, a placeholder text ("Start conversation here!") is shown instead.
### Component Styles:
The component applies styles via a CSS class named .userList for the container, .item for the individual user entry, and .texts for the message and username section. This is handled through an external stylesheet (userList.css), ensuring modular and reusable design.
