Our project uses Firebase Firestore for its NoSQL database. This page describes the structure of the data stored in Firestore.

## Collections

Our Firestore database contains the following collections:

### Users

The `users` collection stores information about each user. Each document in this collection represents a single user, with the document ID set to the user's Firebase Authentication UID. 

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

### Groups

The `groups` collection stores information about each group. Each document in this collection represents a single group.

Fields:
- `id`: A unique identifier for the group.
- `name`: The name of the group.
- `groupPicture`: A URL to the group's picture.
- `description`: A description of the group.
- `members`: A subcollection which contains documents representing each member of the group. Each document ID is the user's Firebase Authentication UID.

Example:

```
{
  id: 'group-id',
  name: 'group-name',
  groupPicture: 'url-to-group-picture',
  description: 'group-description'
}
```

Subcollection `members`:

```
{
  id: 'user-id',
  name: 'user-name',
  joinedAt: 'timestamp',
  role: 'admin'
}
```

## Subcollections

### Members

The `members` subcollection of a group document represents the members of that group. Each document in this subcollection represents a single user's membership in the group, with the document ID set to the user's Firebase Authentication UID.

Fields:
- `id`: The user's Firebase Authentication UID.
- `name`: The user's name.
- `joinedAt`: The timestamp when the user joined the group.
- `role`: The user's role within the group. This could be a string, such as 'admin', 'moderator', or 'member'.

Example:

```
{
  id: 'user-id',
  name: 'user-name',
  joinedAt: 'timestamp',
  role: 'admin'
}
```
