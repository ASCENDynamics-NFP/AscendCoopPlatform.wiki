# Standard Document Fields

For each document in every collection and subcollection, we use a set of standard fields to track the document's lifecycle. These fields are:

- `createdBy`: The Firebase Authentication UID of the user who created the document.
- `createdDate`: The timestamp when the document was created.
- `lastModifiedBy`: The Firebase Authentication UID of the user who last modified the document.
- `lastModifiedDate`: The timestamp when the document was last modified.

This set of standard fields will allow us to track changes to each document and identify the users responsible for those changes. 

---

Remember to implement and maintain these fields across all collections in your Firestore database. Depending on the specific functionalities and requirements of your application, you might need to set up Firebase Functions or use Firestore's `onWrite` or `onUpdate` event triggers to automatically update these fields whenever a document is created or modified.

The updated structure for the document would look like this:

```json
{
  id: 'uid',
  name: 'user-name',
  email: 'user-email',
  iconImage: 'url-to-profile-picture',
  bio: 'user-bio',
  createdBy: 'creator-user-id',
  createdDate: 'creation-timestamp',
  lastModifiedBy: 'last-modifier-user-id',
  lastModifiedDate: 'last-modified-timestamp'
}
```

## Standardizing Standard Fields Across All Data Records

Within our application we'll use `firebase.util.ts` utility methods `prepareDataForCreate(data, accountId)` and `prepareDataForUpdate(data, accountId)`.  By using these methods, we'll make our updates within the application before we hit Firebase's backend.  Using this utility will help us avoid costs inflicted by using backend server resources by avoiding the use of Functions and Triggers.

We should import these methods within our database integration classes such as `UsersService`, `GroupsService`, etc.

```typescript
// firebase.util.ts
import {Timestamp} from "@angular/fire/firestore";

// Preparing data before creating a new document in Firestore
export function prepareDataForCreate(data: any, accountId: string | undefined) {
  if(!accountId) throw new Error("User must have a uid");
  const timestamp = Timestamp.now();
  return {
    ...data,
    createdBy: accountId,
    createdDate: timestamp,
    lastModifiedBy: accountId,
    lastModifiedDate: timestamp,
  };
}

// Preparing data before updating an existing document in Firestore
export function prepareDataForUpdate(data: any, accountId: string | undefined) {
  if(!accountId) throw new Error("User must have a uid");
  const timestamp = Timestamp.now();
  return {
    ...data,
    lastModifiedBy: accountId,
    lastModifiedDate: timestamp,
  };
}
```

---

Remember that the inclusion of these fields depends on the requirements of your application. It's not necessary to include them if they don't serve a purpose for your users or your application's functionality. However, they can be very useful for auditing purposes and to track the lifecycle of each document.

---

## Import `BaseDocument` in Other Files

**base-document.ts**
```typescript
import { Timestamp } from "firebase/firestore";

export interface BaseDocument {
  createdAt: Timestamp;
  createdBy: string;
  lastModifiedAt: Timestamp;
  lastModifiedBy: string;
}
```

In any other TypeScript file where you want to use the `BaseDocument` interface, you can import it. For instance:

**account.ts**
```typescript
import { BaseDocument } from './base-document'; // Adjust the path as per your project structure

export type Account = BaseDocument & {
  id: string;
  type: "user" | "group";
  // ... other fields specific to Account
};
```

**related-account.ts**
```typescript
import { BaseDocument } from './base-document'; // Adjust the path as per your project structure

export type RelatedAccount = BaseDocument & {
  id: string;
  // ... other fields specific to RelatedAccount
};
```

### Notes:

- Ensure that the import path (`'./base-document'`) correctly points to the location of your `base-document.ts` file. The path may vary depending on your project's folder structure.
- By importing `BaseDocument` this way, you can extend it in various other types across your application, ensuring consistency in your data model.