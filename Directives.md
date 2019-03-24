### access.js

*checkAccess()* gets user input access code & sends ajax request to [Firebase Cloud Functions](https://github.com/aherkel09/perceptua/wiki/Firebase-Cloud-Functions) endpoint

*grantAccess(url)* loads URL of featured content returned from Firebase Cloud Function

*failAccess(error)* notifies user of error or incorrect access code

*showAccessHelp()* alters display of text with link to get access code