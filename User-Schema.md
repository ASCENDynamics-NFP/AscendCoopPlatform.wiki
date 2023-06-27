# User Schema

Our Firestore database contains a `users` collection that stores information about each user. Each document in this collection represents a single user, with the document ID set to the user's Firebase Authentication UID. 

Fields:
- `id`: The user's Firebase Authentication UID.
- `name`: The user's name.
- `email`: The user's email address.
- `profilePicture`: A URL to the user's profile picture.
- `bio`: The user's bio.

Example:

```
{
  id: 'user-id',
  name: 'user-name',
  email: 'user-email',
  profilePicture: 'url-to-profile-picture',
  bio: 'user-bio'
}
```