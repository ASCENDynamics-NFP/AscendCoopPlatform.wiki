# Group Schema

Our Firestore database contains a `groups` collection that stores information about each group. Each document in this collection represents a single group.

Fields:
- `id`: A unique identifier for the group.
- `name`: The name of the group.
- `groupPicture`: A URL to the group's picture.
- `description`: A description of the group.
- `adminList`: An array of user IDs who have administrative rights for the group. (Not clear how we're managing this field)
- `memberList`: An array of user IDs of members in the group. (Not clear how we're managing this field)
- `inviteList`: An array of user IDs of users who have been invited to join the group. (Not clear how we're managing this field)
- `members`: A subcollection which contains documents representing each member of the group. Each document ID is the user's Firebase Authentication UID. (Not clear how we're managing this subcollection)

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