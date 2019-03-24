### MainController.js

Uses the *creators* service to retrieve requested data and pass scope variables to views.

*$scope.status* - choice of 'featured', 'upcoming', or 'publlished'

*$scope.creators* - array of objects containing creator data returned from service, e.g.:

```
[
  {
    'julian_casablancas': {
      added: March 22, 2019 at 12:00:00 AM UTC-4,
      medium: 'music',
      name: 'Julian Casablancas',
      status: 'published',
    }
  },
  /* etc., etc... */
]
```

*$scope.media* - array of all unique media in creators array (where a medium is the value of the 'medium' key of each creator object)

*$scope.surprise* - object selected at random from creators array