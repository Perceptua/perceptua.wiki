## access.js

*checkAccess()* gets user input access code & sends ajax request to [Firebase Cloud Functions](https://github.com/aherkel09/perceptua/wiki/Firebase-Cloud-Functions) endpoint

*grantAccess(url)* loads URL of featured content returned from Firebase Cloud Function

*failAccess(error)* notifies user of error or incorrect access code

*showAccessHelp()* alters display of text with link to get access code

## suggest.js

**To Do:** Increment suggestion frequency for existing titles, enable frequency tracking by field

*createSuggestion()* creates a new suggestion from user input & adds it to Cloud Firestore

*fetchSuggestions(field)* creates Cloud Firestore query based on user input & returns matching suggestions

*autocomplete(field, suggestions)* create & display autocomplete elements from suggestions

*showReceived()* notifies user that suggestion was received

