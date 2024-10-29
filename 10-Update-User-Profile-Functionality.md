# Update Profile Modal
The update profile modal provides a means for users to update their profile information which includes username and avatar.
### Imports used:
* React and Hooks : useState
* Bootstrap Components : Button, Form, Row
* CSS styles : Bootstrap
* Formik : Form handling
* Yup : For schema-based form validation
* Firebase Auth, Firestore, Storage : Authentication and storage functions from firebase
# Core Functionalities:
### Accessing Update Profile Modal
* Users can view the Update Profile Modal by clicking the user-pen icon on the top-left of their chat page UI.
* A screen-centered Modal appears with a title "Update User Profile".
### Edit Profile Form:
* The edit profile form utilizes the Formik library for form management and validation.
* Users can edit their username in a text input field.
* Users can upload a new avatar image using a file input field. File size and type are validated (limited to 2MB and JPG/PNG formats).
### Saving Changes: 
* Clicking the "Update Info" button submits the form data.
* The form data (username and optional avatar) is validated using Yup schema. If you choose to not provide the avatar file, the username will only be updated.
* Upon successful update, the page will reload and your new username and avatar will be visible.

