# AddUser Component:
The AddUser component is a feature within the chat application that facilitates searching for other users by username and initiating a new conversation with them. This component integrates Firebase Firestore to perform real-time database queries and allows adding new users to the chat system. It is designed to be a part of a seamless user experience, providing feedback via UI elements and toast notifications for interactions.
# Core Functionalities
### User Search Functionality:
1. Handle Search Input: The search for users begins when the form is submitted. The input, username, is extracted from the form and used to query the Firestore database.

2. Firebase Query: The search query leverages the Firebase Firestore query and finds users whose usernames match the input. This query is performed asynchronously, allowing for real-time results.
3. Search Result Handling: If a user is found, their data is saved in the component's state (user), which will display a user card containing the avatar and username. If no user is found, the user is notified via notification.
### Adding a User to a Chat:
1. Creating Chat Documents: Once the user to be added is found, the handleAdd function is triggered. A new chat session is created in Firestore by generating a new document in the chats collection.

2. Update User Chats: The userchats collection is updated for both the current user and the newly added user to include the new chat reference. This ensures that both users have access to the conversation.
3. User Feedback: Upon successfully adding the user to the chat, a success message is displayed via a toast notification. If an error occurs, an error toast is shown to alert the user.
### UI and Interaction Design:
1. The UI is built using React Bootstrap, ensuring that the modal, buttons, and layout are user-friendly and responsive.

2. Modal: The component is wrapped within a modal (Modal from Bootstrap) which can be toggled with the show and handleClose props. The modal contains the form for searching users and the result display.
3. Search Bar: The form consists of a single ‘Form.Control’ input field to capture the username and a button (Button) to trigger the search query. The form is displayed within a Stack for flexible horizontal alignment and spacing.
4. Result Display: If a user is found, a preview of their profile (username and avatar) is displayed in a horizontal layout using the Stack component from Bootstrap.
5. Add User Button: Once a user is found, an "Add User" button is displayed, allowing the current user to add them to a chat.
