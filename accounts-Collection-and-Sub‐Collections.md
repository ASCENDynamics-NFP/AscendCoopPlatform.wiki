# `accounts` Collection

## Overview
The `accounts` collection in Firestore serves as the primary storage for user and group data. Each document in this collection represents either a user or a group, characterized by a set of common and specific attributes.

## Document Structure

### Common Fields for All Accounts
- `id` (`string`): Unique identifier for the account.
- `type` (`"user" | "group"`): Determines if the account is a user or a group.
- `name` (`string`): Name of the user or group.
- `createdAt` (`Timestamp`): The creation date of the account.
- `createdBy` (`string`): Identifier of the creator of the account.
- `description` (`string`): A brief description of the user or group.
- `lastLoginAt` (`Timestamp`): Timestamp of the last login.
- `lastModifiedAt` (`Timestamp`): Timestamp of the last modification made to the account.
- `lastModifiedBy` (`string`): Identifier of the user who last modified the account.
- `address` (`Address`): Address information of the account.
- `tagline` (`string`): A short tagline or motto.
- `email` (`string`): Email address associated with the account.
- `emailVerified` (`boolean`): Indicates whether the email is verified.
- `phone` (`Phone`): Phone contact information.
- `language` (`string`): Preferred language of the account.
- `associations` (`Associations`): Associated accounts and feedback links.
- `privacySetting` (`"public" | "accepted-users-only" | "accepted-groups-only" | "private"`): Privacy settings of the account.
- `iconImage` (`string`): URL or path to the icon image of the account.
- `heroImage` (`string`): URL or path to the hero image of the account.

### User-Specific Fields
- `userDetails` (`UserSpecific`): Additional details specific to user accounts.
  - `dateOfBirth` (`Timestamp`): Date of birth of the user.
  - `firstName` (`string`): First name of the user.
  - `lastName` (`string`): Last name of the user.
  - `username` (`string`): Username for the user account.

### Group-Specific Fields
- `groupDetails` (`GroupSpecific`): Additional details specific to group accounts.
  - `admins` (`string[]`): List of user IDs who are admins of the group.
  - `dateFounded` (`Timestamp`): The founding date of the group.
  - `supportedLanguages` (`string[]`): Languages supported by the group.

## `relatedAccounts` Sub-collection
Each account document may include a `relatedAccounts` sub-collection to store relationships with other accounts. This sub-collection contains documents representing the connections and their statuses.

## Usage and Access
- Ensure Firebase Security Rules are appropriately configured for data protection and privacy.
- Synchronize profile changes across `accounts` and `relatedAccounts` for consistency.

## Example Document
```json
{
  "id": "user123",
  "type": "user",
  "name": "Jane Doe",
  "createdAt": "...",
  "createdBy": "admin123",
  "description": "Enthusiastic volunteer and community member",
  "lastLoginAt": "...",
  "lastModifiedAt": "...",
  "lastModifiedBy": "user321",
  "address": {...},
  "tagline": "Making a difference every day",
  "email": "jane@example.com",
  "emailVerified": true,
  "phone": {...},
  "language": "en",
  "associations": {...},
  "userDetails": {...},
  "privacySetting": "public",
  "iconImage": "path/to/jane_icon.png",
  "heroImage": "path/to/jane_hero.png",
  "legalAgreements": {
    "termsOfUse": {
      "accepted": "boolean", // Whether the user has accepted the Terms of Use
      "acceptedVersion": "string", // Version or date of the Terms of Use accepted
      "acceptedOn": "timestamp" // When the user accepted the Terms of Use
    },
    "privacyPolicy": {
      "accepted": "boolean", // Whether the user has accepted the Privacy Policy
      "acceptedVersion": "string", // Version or date of the Privacy Policy accepted
      "acceptedOn": "timestamp" // When the user accepted the Privacy Policy
    }
  }
}
```

### Model for `relatedAccounts` Sub-collection

Each document in the `relatedAccounts` sub-collection represents a relationship the user has with another account (either another user or a group). The structure of these documents would be as follows:

- **Document ID**: The unique identifier of the related account (user or group).
- **Fields**:
  - `name`: The name of the related account.
  - `iconImage`: A URL or path to the profile image or icon of the related account.
  - `tagline`: A short description or tagline associated with the related account.
  - `type`: Indicates the type of account ('user' or 'group').
  - `status`: The status of the relationship (e.g., 'pending', 'accepted', 'rejected').
  - `relationship`: Additional details about the relationship (e.g., 'friend', 'member', 'admin').
  - `initiatorId`: Set to the ID of the user sending the friend request.
  - `targetId`: Set to the ID of the user receiving the friend request.

```javascript
{
  id: string, // The ID of the related account
  name: string, // Name of the related user or group
  iconImage: string, // URL or path to the icon image
  tagline: string, // Tagline or short description
  type: 'user' | 'group', // Type of the related account
  status: 'pending' | 'accepted' | 'rejected', // Relationship status
  relationship: string, // Details about the relationship (e.g., 'friend', 'member', 'sibling')
  initiatorId: string; // ID of the account who initiated the request
  targetId: string; // ID of the account who received the request
}
```

### Example Document in `relatedAccounts` Sub-collection

```json
{
  "id": "user123",
  "name": "Jane Doe",
  "iconImage": "path/to/jane_icon.png",
  "tagline": "Passionate Volunteer",
  "type": "user",
  "status": "accepted",
  "relationship": "friend"
}
```

### Usage in Firestore

- This model would be used within each user's document in the `accounts` collection.
- Each account document would have a `relatedAccounts` sub-collection containing documents of this model.

### Security and Access

- Make sure that Firebase Security Rules are set up to allow users to read and write only their own `relatedAccounts` sub-collection.
- Be mindful of privacy and data protection when storing personal information.

### Implementation Note

- The `id` field in each `relatedAccounts` document corresponds to the document ID in the `accounts` collection. This allows for easy referencing and data consistency.
- You may need to synchronize changes in user/group profiles with the `relatedAccounts` sub-collection to keep the information up-to-date (e.g., if a user changes their profile picture or name).