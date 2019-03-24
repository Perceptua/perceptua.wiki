### creators.js

*getFullName(string)* converts slug of creator name (from $routeParams.name) to full name with spaces & '.' after middle initial

*getCreators(status, filter, orderBy)* constructs & sends query to [Cloud Firestore](https://firebase.google.com/docs/firestore/), returns an object containing:
* *creators* - array of creator objects matching query
* *media* - array of all media (value of 'medium' key of each creator object)
* *random* - object of creator chosen 'randomly' from data set