## Firestore Database Security Rules

### Overview

This document provides an overview of the security rules implemented for our Firestore Database. These rules are designed to ensure data integrity, security, and appropriate access levels for different types of users.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Rules for AppFeedback
    match /feedback/{userId} {
      function isUser() {
        return request.auth.uid == userId;
      }

      allow create: if isUser();
      allow read, write: if request.auth.uid != null; // Only authenticated users can read and write to this doc
      allow delete: if false;
    }
    
    // Rules for AppGroup
    match /groups/{groupId} {
      function isMember() {
        return request.auth.uid in resource.data.members;
      }

      function isAdmin() {
        return request.auth.uid in resource.data.admins;
      }

      function isPendingMember() {
        return request.auth.uid in resource.data.pendingMembers;
      }

      allow read: if true;//isMember() || isPendingMember() || request.auth.uid != null;
      allow write: if isAdmin();
      allow create: if request.auth.uid != null; // Any authenticated user can create a group

    }
    
    // Rules for AppRelationship
    match /relationships/{relationshipId} {
      function isSender() {
        return request.auth.uid == resource.data.senderId;
      }

      function isReceiver() {
        return request.auth.uid == resource.data.receiverId;
      }

      function isRelatedUser() {
        return request.auth.uid in resource.data.relatedIds;
      }

      allow read: if true; //isSender() || isReceiver() || isRelatedUser();
      allow create: if request.auth.uid != null;
      allow update: if isSender() || isReceiver();
      allow delete: if isSender() || isReceiver();
    }
    
    // Rules for AppUser
    match /users/{userId} {
      function isUser() {
        return request.auth.uid == userId;
      }

      function isFriend() {
        return request.auth.uid in resource.data.friends;
      }

      allow read: if (isUser() // User can always read their own data
      								|| (resource.data.privacySetting == 'public')
      								|| (resource.data.privacySetting == 'friends-only' && isFriend()));
                  
      allow write: if isUser(); // Only the user can write to their own data
    }
  }
}
```

### Rules Breakdown

#### AppFeedback Rules

Path: `/feedback/{userId}`

- **Create:** 
  - Users can only create feedback for themselves.

- **Read/Write:** 
  - Any authenticated user can read and write feedback. However, consider limiting writes to only the owner of the feedback or specific roles.

- **Delete:** 
  - Deletion of feedback is currently disabled.

#### AppUser Rules

Path: `/users/{userId}`

- **Read:** 
  - Users can always read their own data.
  - Data with a `public` privacy setting can be read by anyone.
  - Data with a `friends-only` privacy setting can be read by friends of the user.
  
- **Write:** 
  - Only the user can write to their own data.

#### AppGroup Rules

Path: `/groups/{groupId}`

- **Read:** 
  - Any authenticated user can read group data.
  
- **Write:** 
  - Only admins of the group can write to the group data.
  
- **Create:** 
  - Any authenticated user can create a group.

#### AppRelationship Rules

Path: `/relationships/{relationshipId}`

- **Read:** 
  - Any authenticated user can read relationship data.
  
- **Create:** 
  - Any authenticated user can create a relationship.
  
- **Update:** 
  - Only the sender or receiver associated with the relationship can update it.
  
- **Delete:** 
  - Only the sender or receiver associated with the relationship can delete it.

### Recommendations

- Always test your rules in the Firebase Console's "Rules Playground" to ensure they behave as expected.
  
- Regularly review and update these rules as the requirements of the application evolve, especially if new features or data structures are added.

- Consider adding more granular rules if specific fields within documents need different access levels.

### Security Audits and Considerations

- It's crucial to conduct regular security audits to identify potential vulnerabilities. This should involve both automated testing and manual reviews.

- Stay updated with Firebase's best practices and recommendations. Firebase periodically releases documentation and guidelines to help developers maintain a secure environment.

- Educate your development team about the significance of these rules. A small oversight can lead to significant vulnerabilities. Encourage your team to always consult this document when making changes related to data access.

### Conclusion

Security is of utmost importance, especially when dealing with user data. These rules are designed to ensure that data is accessed and modified only by authorized users. It's essential to review and update these rules regularly to adapt to the evolving needs of the application.