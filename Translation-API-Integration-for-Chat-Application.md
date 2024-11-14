# Overview
This demonstrates how the translateText function uses Axios to access the cloud Translation API. It accepts a text string and a target language from firebase database associated with user id and returns the translated text in user's preferred language. This function can be used in the chat app to show messages in several languages in user interface.

## Prerequisites:
1. Google Translate API Key: Ensure you have a valid API key for the cloud translation API. You can get this key from google cloud console. You need to setup your billing service account. They provide free service upto limit 500,000 words and start charging you when free quota exceed.
2. Environment Configuration: The API key should be stored in the environment file .env to prevent exposing it directly in the code.

## Core Functionality:
###  API Key and URL:
* API_KEY is loaded from an environment variable for security.
* API_URL points to the Google Translate API endpoint.
* Function translateText(text, targetLanguage):

###  Parameters:
* text (string): The original message to be translated.
* targetLanguage (string): Target language code (e.g., "es" for Spanish).

###  API Call:
* Uses axios.post to send a POST request to the API, including text and targetLanguage in the payload.
* Response Parsing: Extracts the translated text from the response. Cache the translated message text in firestore database which increase the latency for the real time message translation making it smoother, fast and sync in real time.
* To minimize the api calls the cloud translation api is called only in the message receivers end so that the text is translated in receiver ends on the basis of preferred language.

![code](https://github.com/user-attachments/assets/774874f4-aa79-4273-9b5e-4fb91e5d1259)

## Error Logging:
To assist in troubleshooting problems with the API call, errors are recorded to the console which will help in debugging translation error.

## User Preferred Language Input
The form is built using React-Bootstrap components in List.jsx component which include a Form.Select dropdown to capture the preferred language from the user. This value will be stored in the application state and used in the chat application to set the language for translation. You can add as many language as you want. The cloud translation api offers more than 100 languages for translation.






