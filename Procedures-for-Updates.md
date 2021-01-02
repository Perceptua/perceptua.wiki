### Adding A New Form Of Content:

1. Add the new form to the _published_ array in _apps/perceptua.js_ (redirects to the correct url/view when a nav item is added).
2. Update __data\nav.yml_ to include the form in the nav bar.
3. Add an \<a> tag to the nav bar in _index.html_ so that the new form appears on the landing page.

### Adding Content:
1. Upload any media files to the _public/_ folder in Firebase Storage or to YouTube.
2. Create an entry for the content in the _content_ dataset in Cloud Firestore.
3. Make a new post in the __posts_ folder of this repository. Include links to the media files (for items in Firebase Storage, click on the linked filename & copy the address).