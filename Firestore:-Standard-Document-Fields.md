## Standard Document Fields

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
  id: 'user-id',
  name: 'user-name',
  email: 'user-email',
  profilePicture: 'url-to-profile-picture',
  bio: 'user-bio',
  createdBy: 'creator-user-id',
  createdDate: 'creation-timestamp',
  lastModifiedBy: 'last-modifier-user-id',
  lastModifiedDate: 'last-modified-timestamp'
}
```

---

Remember that the inclusion of these fields depends on the requirements of your application. It's not necessary to include them if they don't serve a purpose for your users or your application's functionality. However, they can be very useful for auditing purposes and to track the lifecycle of each document.

---