# User Schema

Our Firestore database contains a `users` collection that stores information about each user. Each document in this collection represents a single user, with the document ID set to the user's Firebase Authentication UID. 

Fields:
- `id`: The user's Firebase Authentication UID.
- `lastLoginAt`: A timestamp of when the user last logged in.
- `lastModifiedAt`: A timestamp of when the user document was last modified.
- `lastModifiedBy`: The UID of the user who last modified the user document.
- `createdAt`: A timestamp of when the user was added.
- `createdBy`: The UID of the user who created the user document.
- `addressName`: Name of place (e.g., Google Building 41).
- `addressStreet`: Street address (e.g., 123 Main St).
- `addressCity`: City.
- `addressState`: State.
- `addressZipcode`: Zip code.
- `addressCountry`: Country.
- `addressFormatted`: Formatted address (e.g., 123 Main St, Anytown, CA 12345, USA).
- `addressGeopoint`: Geopoint (e.g., 37.4219983,-122.084).
- `bio`: The user's short bio.
- `tagline`: The user's tagline.
- `displayName`: The user's full name.
- `email`: The user's email address.
- `emailVerified`: A boolean indicating whether the user's email is verified.
- `name`: The user's first and last name.
- `profilePicture`: A base64 string of the user's profile picture.
- `dateOfBirth`: The user's birthday timestamp.
- `language`: The user's language.
- `friends`: An array of UIDs of the user's friends.
- `pendingFriends`: An array of UIDs of the user's pending friends.
- `groups`: An array of group IDs that the user belongs to.
- `pendingGroups`: An array of group IDs that the user has requested to join.
- `phoneCountryCode`: Phone country code (e.g., 1 for US).
- `phoneNumber`: Phone number (e.g., 1234567890).
- `phoneType`: Phone type (mobile, landline, etc.).
- Other properties...

Example:

```
{
  id: 'user-id',
  lastLoginAt: Timestamp,
  lastModifiedAt: Timestamp,
  lastModifiedBy: 'last-modified-by-user-id',
  createdAt: Timestamp,
  createdBy: 'created-by-user-id',
  addressName: 'Google Building 41',
  addressStreet: '123 Main St',
  addressCity: 'City',
  addressState: 'State',
  addressZipcode: 'Zip code',
  addressCountry: 'Country',
  addressFormatted: '123 Main St, Anytown, CA 12345, USA',
  addressGeopoint: '37.4219983,-122.084',
  bio: 'Short bio',
  tagline: 'Tagline',
  displayName: 'Full name',
  email: 'user-email',
  emailVerified: true,
  name: 'First and last name',
  profilePicture: 'base64-string',
  dateOfBirth: Timestamp,
  language: 'Language',
  friends: ['friend1-id', 'friend2-id'],
  pendingFriends: ['pending-friend1-id'],
  groups: ['group1-id', 'group2-id'],
  pendingGroups: ['pending-group1-id'],
  phoneCountryCode: '1',
  phoneNumber: '1234567890',
  phoneType: 'mobile'
}
```

Please note that `Timestamp` denotes the Firestore Timestamp object.