## access.js

*checkAccess()* gets user input access code & sends ajax request to [Firebase Cloud Functions](https://github.com/aherkel09/perceptua/wiki/Firebase-Cloud-Functions) endpoint

*grantAccess(url)* loads URL of featured content returned from Firebase Cloud Function

*failAccess(error)* notifies user of error or incorrect access code

*showAccessHelp()* alters display of text with link to get access code

## suggest.js (not deployed)

**To Do:** Fix form reset function, send database write commands to Cloud Function

*createSuggestion(field, value)* creates a new suggestion from user input & adds it to Cloud Firestore

*incrementSuggestion(field, ref)* adds 1 to frequency of existing suggestions

*updateRefs(field, ref)* updates scope, assigns creator & mediums references to title doc after creation

*showReceived()* notifies user that suggestion was received

*fetchSuggestions(field)* creates Cloud Firestore query based on user input & retrieves matching suggestions

*autocomplete(field, suggestions)* calls element creation functions based on input field

*createFormWidget(suggestions)* creates autocomplete elements for title field (clicking element fills entire form)

*createFieldWidget(field, suggestions)* creates autocomplete elements for other fields (clicking element fills only specified field)

