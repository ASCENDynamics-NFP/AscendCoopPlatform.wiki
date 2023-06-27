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

---

## Group Schema Design

This section describes the structure for storing group information in Firebase Firestore. The schema for a group includes the following fields:

- `groupName`: The name of the group. This is a string field.
- `description`: A brief description of the group. This is a string field.
- `groupAvatar`: A URL string that points to the location of the group's avatar image in Firebase Storage.
- `adminList`: An array of user IDs who have administrative rights for the group.
- `memberList`: An array of user IDs of members in the group.
- `inviteList`: An array of user IDs of users who have been invited to join the group.

---

## Friend Request Schema Design

Friend requests are stored separately from user data, in their own collection. The friend request schema includes the following fields:

- `sender`: The ID of the user who sent the friend request. This is a string field.
- `receiver`: The ID of the user to whom the request was sent. This is a string field.
- `status`: The current status of the friend request. This is a string field and can be one of the following values: "pending", "accepted", or "rejected".

---

## Updating Firebase Data Structure

To facilitate user-group interactions, we need to make some updates to the Firebase data structure:

- Create a new collection called `joinRequests`. Each document in this collection should include the following fields:
  - `userId`: The ID of the user who sent the join request.
  - `groupId`: The ID of the group that the request is for.
  - `status`: The current status of the join request, which can be "pending", "accepted", or "rejected".

- Update the schema for groups to include a new field, `memberList`, which is an array of user IDs. This list should be updated whenever a join request is accepted.

Please note that these updates will require changes to your Firebase Security Rules to ensure that data remains secure as it is being accessed and updated.
