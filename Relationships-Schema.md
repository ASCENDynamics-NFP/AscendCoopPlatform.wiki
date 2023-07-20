# Relationship Collection

The relationship collection is a central part of our database. It keeps track of various types of relationships between users and groups in our system. 

## Document Structure

Each document in the relationship collection represents a relationship between two entities, which can be two users, two groups, or a user and a group. Each document is structured as follows:

```typescript
{
  'id': 'relation-request-id',
  'senderId': 'user-id or group-id',  // The entity who initiated the relationship
  'receiverId': 'user-id or group-id', // The entity the relationship is directed to
  'type': 'friend', 'member', 'group-group', // The type of relationship
  'status': 'pending', 'accepted', 'rejected', // The status of the relationship request (only relevant for 'friend' and 'member' types)
  'senderRelationship': 'mother', 'sibling', 'parent', 'child', 'external', // Relationship of the sender to the receiver (for user-user or group-group relationships)
  'receiverRelationship': 'daughter', 'sibling', 'parent', 'child', 'external', // Relationship of the receiver to the sender (for user-user or group-group relationships)
  'membershipRole': 'role1', // (for user-group relationships)
  'senderName': 'Bob', // for sender or user-group relationship
  'receiverName': 'Feed America', // for receiver or user-group relationship
  'senderImage': 'url', // for sender or user-group relationship
  'receiverImage': 'url', // for receiver or user-group relationship
}
```

## Fields 

Let's go over what each of these fields means:

- `id`: This is the unique identifier for each relationship document.
- `senderId`: The ID of the entity (user or group) that initiated the relationship.
- `receiverId`: The ID of the entity (user or group) that the relationship is directed to.
- `type`: This field describes the type of relationship. It can be one of the following:
  - `'friend'`: for friendships between two users
  - `'member'`: for membership relationships between a user and a group
  - `'group-group'`: for relationships between two groups
- `status`: This field indicates the status of the relationship. It is especially important for 'friend' and 'member' types. It can be one of the following:
  - `'pending'`: for relationships that have been initiated but not yet accepted or rejected
  - `'accepted'`: for relationships that have been accepted by the receiver
  - `'rejected'`: for relationships that have been rejected by the receiver
- `senderRelationship`: This is the relationship of the sender to the receiver. This can be used for both user-user and group-group relationships.
- `receiverRelationship`: This is the relationship of the receiver to the sender. This can also be used for both user-user and group-group relationships.
- `membershipRole`: This field is specifically for user-group relationships, and it indicates the role of the user within the group.
- `senderName`: The name of the sender entity. Useful for displaying relationship information.
- `receiverName`: The name of the receiver entity. Also useful for displaying relationship information.
- `senderImage`: A URL for the sender's profile image.
- `receiverImage`: A URL for the receiver's profile image.

The relationship collection provides a flexible system for managing relationships in our app. By using this collection, we can easily manage, query, and update relationships between users and groups.


***
DEPRECIATING THE BELOW
***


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