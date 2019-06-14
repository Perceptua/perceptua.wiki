### creators.js

*getTitle(string)* converts slug of content title (from $routeParams.title) to full title name with spaces

*getContent(status, filter, orderBy)* constructs & sends query to [Cloud Firestore](https://firebase.google.com/docs/firestore/), returns an object containing:
* *content* - array of content objects matching query
* *media* - array of all media (value of 'medium' key of each content object)
* *random* - content object chosen 'randomly' from data set