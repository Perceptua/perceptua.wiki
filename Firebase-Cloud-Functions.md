Perceptua makes use of [Firebase Cloud Functions](https://firebase.google.com/docs/functions/?authuser=0) to check access codes input by users.

Codes are sent via an ajax request (see directives/access.js) to the checkAccess function endpoint. The function verifies the code is correct and returns an object containing the URL of the requested content. A successful call triggers grantAccess(), and loads the featured content.

```
const functions = require('firebase-functions');
const admin = require('firebase-admin');
const cors = require('cors')({origin: true});

admin.initializeApp();

exports.checkAccess = functions.https.onRequest((req, res) => {
  return cors(req, res, () => {
    var code = req.query.code;
    var accessObj = {
      'access': false,
      'url': false,
    };

    if (code === /* access code here */) {
      accessObj['access'] = true;
      admin.firestore().collection(/* featured content collection */).doc('content').get().then((doc) => {
        if (doc.exists) {
          accessObj['url'] = doc.data().url;
        }
        return res.send(accessObj);
      }).catch((error) => {
        return res.send(accessObj);
      });
    } else {
      return res.send(accessObj);
    }
  });
});
```