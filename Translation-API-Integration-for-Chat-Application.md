# Overview
This demonstrates how the translateText function uses Axios to access the cloud Translation API. It accepts a text string and a target language from firebase database associated with user id and returns the translated text in user's preferred language. This function can be used in the chat app to show messages in several languages in user interface.

## Prerequisites:
1. Google Translate API Key: Ensure you have a valid API key for the cloud translation API. You can get this key from google cloud console. You need to setup your billing service account. They provide free service upto limit 500,000 words and start charging you when free quota exceed.
2. Environment Configuration: The API key should be stored in the environment file .env to prevent exposing it directly in the code.




