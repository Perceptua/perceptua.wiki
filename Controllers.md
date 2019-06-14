### MainController.js

Uses the *content* service to retrieve requested data & pass scope variables to views.

*$scope.status* - choice of 'featured', 'upcoming', or 'published'

*$scope.content* - array of objects containing content data returned from service, e.g.:

```
[
  {
    'river_of_brakelights': {
      added: March 22, 2019 at 12:00:00 AM UTC-4,
      medium: 'music',
      name: 'River of Brakelights',
      status: 'published',
    }
  },
  /* &c., &c. */
]
```

*$scope.media* - array of all unique media in content array (where a medium is the value of the 'medium' key of each content object)

*$scope.surprise* - object selected at 'random' from content array