# Firebase
Firebase is a cloud-based backend-as-a-service platform that offers tools for building, deploying, and scaling web applications. It also allows developers to add and configure different Firebase products as services for their applications. We have used firebase in our project as it’s reliable and easy to use. We have leveraged the following features of firebase in our project. 
Realtime Database: Firebase provides a cloud-based NoSQL database that allows developers to store and sync data in real time across multiple devices.
Authentication: Firebase provides a secure way for registered users to sign into the application. It supports authentic
ation using username and password.
Cloud Storage: Firebase provides hosted storage service. We are using this to store user avatars and chat histories.
		
# Steps to connect to Firebase:
* Create an account and sign in to [Firebase.](https://firebase.google.com/docs/database/android/start)
* Navigate to the console page
* Click on + Add project and name your project. This will create your project in firebase.
* After you’ve created your project, install firebase in your code environment using the ‘npm i firebase’ command.
* Create a ‘firebase.js’ file inside the ‘src -> lib’ folder. This will contain the connection strings to firebase.
Navigate to Project settings and copy the configuration code as shown below: