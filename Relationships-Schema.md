The Firestore `relationships` collection is used to manage various types of relationships between users, groups, and organizations in our application. This guide provides a detailed overview of its structure and usage.

## Collection Structure

The `relationships` collection contains documents where each document represents a relationship. Here's a typical document structure:

```
relationships: {
  relationshipId1: {
    userId: 'userId1',
    relatedUserId: 'userId2',
    type: 'friend', // or 'group', 'member'
    userRelationship: 'mother', // or 'father', 'son', 'daughter', etc. (for user-user relationships)
    groupId: 'groupId1', // (for user-group relationships)
    membershipRole: 'role1', // (for user-group relationships)
    relatedGroupId: 'groupId2', // (for group-group relationships)
    groupRelationship: 'sibling', // or 'parent', 'child', 'external' (for group-group relationships)
    userName: 'Bob', // for relatedUser or user-group relationship
    groupName: 'Feed America', // for relatedGroup or user-group relationship
    userImage: 'url' // for relatedUser or user-group relationship
    groupImage: 'url' // for relatedGroup or user-group relationship
  },
  // ...
}
```

## Managing User-to-User Relationships

To create a new user-to-user relationship, create a new document in the `relationships` collection, with the `type` field set to `'friend'`, and provide the relevant `userId`, `relatedUserId`, and `userRelationship` values.

To fetch a user's friends, query the `relationships` collection where `userId` or `relatedUserId` equals the user's ID and `type` equals `'friend'`.

## Managing User-to-Group Relationships

To create a new user-to-group relationship, create a new document in the `relationships` collection, with the `type` field set to `'group'`, and provide the relevant `userId`, `groupId`, and `membershipRole` values.

To fetch a user's groups, query the `relationships` collection where `userId` equals the user's ID and `type` equals `'group'`.

## Managing Group-to-Group Relationships

To create a new group-to-group relationship, create a new document in the `relationships` collection, with the `type` field set to `'group'`, and provide the relevant `groupId`, `relatedGroupId`, and `groupRelationship` values.

To fetch a group's related groups, query the `relationships` collection where `groupId` equals the group's ID and `type` equals `'group'`.

## Deleting Relationships

To delete a relationship, simply delete the document representing the relationship from the `relationships` collection. Be sure to handle cascading deletes where necessary to maintain data integrity.

Remember, Firestore does not automatically maintain the consistency of your data, so you must update or delete the corresponding documents in other collections as necessary.

This structure and usage guide should help you manage complex relationships in our application effectively. For any questions or further clarification, please reach out to the development team.