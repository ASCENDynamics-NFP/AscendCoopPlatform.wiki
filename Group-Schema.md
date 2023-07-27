# Group Schema

Our Firestore database contains a `groups` collection that stores information about each group. Each document in this collection represents a single group.

Fields:
- `id`: A unique identifier for the group.
- `name`: The name of the group.
- `groupPicture`: A URL to the group's picture.
- `description`: A description of the group.
- `adminList`: An array of user IDs who have administrative rights for the group.
- `memberList`: An array of user IDs of members in the group.
- `inviteList`: An array of user IDs of users who have been invited to join the group.
- `createdAt`: A timestamp indicating when the group was created.
- `createdBy`: The user ID of the person who created the group.
- `lastModifiedAt`: A timestamp indicating when the group document was last modified.
- `lastModifiedBy`: The user ID of the person who last modified the group document.
- `addressName`: The name of the place (e.g., Google Building 41).
- `addressStreet`: The street address (e.g., 123 Main St).
- `addressCity`: The city.
- `addressState`: The state.
- `addressZipcode`: The ZIP code.
- `addressCountry`: The country.
- `addressFormatted`: The formatted address (e.g., 123 Main St, Anytown, CA 12345, USA).
- `addressGeopoint`: The geopoint (e.g., 37.4219983,-122.084).
- `tagline`: The group's tagline.
- `members`: An array of user IDs of members of the group.
- `pendingMembers`: An array of user IDs of pending members of the group.
- `relatedGroups`: An array of group IDs of related groups.
- `pendingRelatedGroups`: An array of group IDs of pending related groups.
- `admins`: An array of user IDs of admins of the group.
- `groupPicture`: The group's picture in base64 string format.
- `logoImage`: The group's logo image in base64 string format.
- `heroImage`: The group's hero image in base64 string format.
- `phoneCountryCode`: The phone country code (e.g., 1 for US).
- `phoneNumber`: The group's phone number (e.g., 1234567890).
- `email`: The group's contact email.
- `dateFounded`: The date when the group was founded.
- `supportedlanguages`: An array of supported languages.

Example:

```
{
  id: 'group-id',
  name: 'group-name',
  groupPicture: 'url-to-group-picture',
  description: 'group-description',
  adminList: ['user-id1', 'user-id2'],
  memberList: ['user-id3', 'user-id4'],
  inviteList: ['user-id5'],
  createdAt: 'timestamp',
  createdBy: 'user-id',
  lastModifiedAt: 'timestamp',
  lastModifiedBy: 'user-id',
  addressName: 'Google Building 41',
  addressStreet: '123 Main St',
  addressCity: 'Anytown',
  addressState: 'CA',
  addressZipcode: '12345',
  addressCountry: 'USA',
  addressFormatted: '123 Main St, Anytown, CA 12345, USA',
  addressGeopoint: '37.4219983,-122.084',
  tagline: 'group-tagline',
  members: ['user-id1', 'user-id2', 'user-id3'],
  pendingMembers: ['user-id4', 'user-id5'],
  relatedGroups: ['group-id1', 'group-id2'],
  pendingRelatedGroups: ['group-id3', 'group-id4'],
  admins: ['user-id1', 'user-id2'],
  groupPicture: 'base64 string',
  logoImage: 'base64 string',
  heroImage: 'base64 string',
  phoneCountryCode: '1',
  phoneNumber: '1234567890',
  email: 'group-email',
  dateFounded: 'timestamp',
  supportedlanguages: ['en', 'es']
}
```