## Firebase Cloud Storage Security Rules

### Overview

This document outlines the security rules implemented for our Firebase Cloud Storage. These rules are designed to ensure that our data remains secure, while still allowing for the necessary flexibility required by our application's features.

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /feedback/{userId}/{allPaths=**} {
      allow read: if 
      	request.auth != null; 
      allow write: if 
      	request.auth != null && 
        request.auth.uid == userId && 
        request.resource.contentType.matches('image/.*') && 
        request.resource.size < 5 * 1024 * 1024; // 5MB
    }
    match /groups/{groupId}/{allPaths=**} {
      allow read; 
      allow write: if 
      	request.auth != null && 
        request.resource.contentType.matches('image/.*') && 
        request.resource.size < 5 * 1024 * 1024; // 5MB
    }
    match /users/{userId}/{allPaths=**} {
      allow read: if 
      	request.auth != null; 
      allow write: if 
      	request.auth != null && 
      	request.auth.uid == userId && 
      	request.resource.contentType.matches('image/.*') && 
      	request.resource.size < 5 * 1024 * 1024; // 5MB
    }
  }
}
```

### Rules Breakdown

#### 1. Feedback Folder

Path: `/feedback/{userId}/{allPaths=**}`

- **Read:** Any authenticated user can read data.
  
- **Write:** 
  - The user must be authenticated.
  - Users can only write to their own specific folder (determined by their user ID).
  - Only images can be uploaded.
  - The maximum allowed size for uploaded images is 5MB.

#### 2. Groups Folder

Path: `/groups/{groupId}/{allPaths=**}`

- **Read:** Data is publicly readable, including by unauthenticated users.
  
- **Write:** 
  - The user must be authenticated.
  - Only images can be uploaded.
  - The maximum allowed size for uploaded images is 5MB.

#### 3. Users Folder

Path: `/users/{userId}/{allPaths=**}`

- **Read:** Any authenticated user can read data.
  
- **Write:** 
  - The user must be authenticated.
  - Users can only write to their own specific folder.
  - Only images can be uploaded.
  - The maximum allowed size for uploaded images is 5MB.

### Recommendations

- Always test your rules in the Firebase Console's "Rules Playground" to ensure they behave as expected.
  
- If there are other types of files (not just images) that you expect to be uploaded to these paths in the future, adjust the rules accordingly.

- Ensure that allowing any user (even unauthenticated ones) to read from the `/groups/{groupId}/` path is intentional. If this is not the desired behavior, consider adding authentication checks for reading as well.

### Conclusion

Security is paramount, especially when dealing with user data. These rules are designed to strike a balance between security and functionality. Regularly review and update these rules as the requirements of the application evolve.