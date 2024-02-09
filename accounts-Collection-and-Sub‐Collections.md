# Firestore Data Structure: Account and RelatedAccount Collections

Welcome to the GitHub Wiki page for our Firestore data structure regarding the `Account` and `RelatedAccount` collections. These collections are central to managing user and group accounts, including their contact information, preferences, and legal agreements. This guide outlines the structure and fields of these collections.

## Account Collection

The `Account` collection is designed to accommodate both individual users and groups, with fields tailored to each type's needs. Each account document inherits from a `BaseDocument`, ensuring consistency across the database.

### BaseDocument Structure

- **id**: Firestore document ID (string)
- **createdAt**: Timestamp of document creation (Timestamp)
- **createdBy**: UserID of the creator (string)
- **lastModifiedAt**: Timestamp of the last modification (Timestamp)
- **lastModifiedBy**: UserID of the last modifier (string)

### Common Fields for All Accounts

- **type**: Differentiates between "user" and "group" (string)
- **name**: Account name or full name (string, required)
- **tagline**: Brief tagline or description (string, required)
- **description**: Detailed description or biography (string)
- **iconImage**: URL to the account's icon or profile picture (string, optional)
- **heroImage**: URL to the account's hero or cover image (string, optional)
- **emailVerified**: Indicates if the email has been verified (boolean)
- **legalAgreements**: Object containing terms of service and privacy policy agreements (LegalAgreements)
- **contactInformation**: Detailed contact information (ContactInformation)
- **webLinks**: Array of web links including social media and external resources (WebLink[])
- **lastLoginAt**: Timestamp of the last login (Timestamp)

### User-Specific Fields

- **userDetails**: Contains personal information like date of birth and hobbies (UserSpecific, optional)
- **accessibility**: Preferences regarding language and accessibility needs (Accessibility)
- **professionalInformation**: Work-related information including occupation and skills (ProfessionalInformation, optional)
- **volunteerPreferences**: Preferences for volunteering activities (VolunteerPreferences, optional)
- **mutualAidCommunityEngagement**: Information on services offered and needed, and community affiliations (MutualAidCommunityEngagement, optional)
- **laborRights**: Information related to union membership and labor rights issues (LaborRights, optional)

### Group-Specific Fields

- **groupDetails**: Contains information specific to groups, like founding date and supported languages (GroupSpecific, optional)
- **groupCategoriesInterests**: Primary and secondary categories and tags/keywords for the group (GroupCategory, optional)
- **groupActivitiesEvents**: Information about regular meetings and events (Object, optional)
- **administrativeSettings**: Administrative settings including group admins and notification preferences (Object, optional)

## RelatedAccount Collection

The `RelatedAccount` collection manages the relationships between accounts, providing a means to connect users and groups in various capacities.

### Structure

- Inherits **BaseDocument** fields
- **name**: Name of the related user or group (string)
- **iconImage**: URL to the related account's icon or profile image (string)
- **tagline**: Brief description or tagline of the related account (string)
- **type**: Type of the related account, "user" or "group" (string)
- **status**: Current status of the relationship, e.g., "pending", "accepted" (string)
- **relationship**: Nature of the relationship, e.g., "friend", "member" (string)
- **initiatorId**: ID of the account that initiated the relationship (string)
- **targetId**: ID of the account that received the relationship request (string)
- **canAccessContactInfo**: Indicates if the related account can access contact information (boolean)

This data structure is pivotal for our application, enabling detailed management of accounts and their interrelations. Through these collections, we can support a wide range of functionalities, from basic contact management to complex group dynamics and permissions.

### User Account Example

```json
{
  "id": "user123",
  "createdAt": "2021-09-01T12:00:00Z",
  "createdBy": "admin123",
  "lastModifiedAt": "2021-09-10T15:00:00Z",
  "lastModifiedBy": "admin123",
  "type": "user",
  "name": "Jane Doe",
  "tagline": "Environmentalist & Volunteer",
  "description": "Passionate about environmental advocacy and community volunteer work.",
  "iconImage": "https://example.com/path/to/icon.jpg",
  "heroImage": "https://example.com/path/to/hero.jpg",
  "emailVerified": true,
  "legalAgreements": {
    "termsOfService": {
      "accepted": true,
      "datetime": "2021-09-01T12:00:00Z",
      "version": "1.0"
    },
    "privacyPolicy": {
      "accepted": true,
      "datetime": "2021-09-01T12:00:00Z",
      "version": "1.0"
    }
  },
  "contactInformation": {
    "privacy": "public",
    "emails": [
      {
        "name": "Primary",
        "email": "jane.doe@example.com"
      }
    ],
    "phoneNumbers": [
      {
        "countryCode": "+1",
        "number": "555-1234",
        "type": "Mobile",
        "isEmergencyNumber": false
      }
    ],
    "preferredMethodOfContact": "Email"
  },
  "accessibility": {
    "preferredLanguage": "English",
    "accessibilityNeeds": ["Screen Reader"]
  },
  "professionalInformation": {
    "occupation": "Environmental Scientist",
    "employerName": "Green Earth Initiative",
    "skillsAndExpertise": ["Research", "Public Speaking"],
    "currentJobTitle": "Director of Research",
    "linkedInProfile": "https://linkedin.com/in/janedoe"
  },
  "volunteerPreferences": {
    "areasOfInterest": ["Environment", "Education"],
    "availability": "Weekends",
    "preferredVolunteerRoles": ["Organizer", "Speaker"],
    "desiredLevelOfCommitment": "Regular"
  },
  "webLinks": [
    {
      "name": "Personal Blog",
      "url": "https://janedoeblogs.com",
      "category": "Personal Website"
    }
  ],
  "lastLoginAt": "2021-09-15T18:30:00Z"
}
```

### Group Account Example

```json
{
  "id": "group456",
  "createdAt": "2021-08-20T10:00:00Z",
  "createdBy": "user123",
  "lastModifiedAt": "2021-08-25T16:00:00Z",
  "lastModifiedBy": "user124",
  "type": "group",
  "name": "Green Earth Volunteers",
  "tagline": "Making a difference, one tree at a time.",
  "description": "A community group focused on environmental conservation activities.",
  "iconImage": "https://example.com/path/to/groupicon.jpg",
  "heroImage": "https://example.com/path/to/grouphero.jpg",
  "emailVerified": false,
  "groupDetails": {
    "admins": ["user123", "user124"],
    "dateFounded": "2020-06-05T00:00:00Z",
    "supportedLanguages": ["English", "Spanish"],
    "groupObjectivesMissionStatement": "To promote environmental conservation through volunteer work."
  },
  "contactInformation": {
    "privacy": "public",
    "emails": [
      {
        "name": "Group Contact",
        "email": "contact@greenearthvolunteers.org"
      }
    ],
    "phoneNumbers": [
      {
        "countryCode": "+1",
        "number": "555-7890",
        "type": "Main",
        "isEmergencyNumber": false
      }
    ],
    "preferredMethodOfContact": "Email"
  },
  "groupCategoriesInterests": {
    "primaryCategory": "Environment",
    "secondaryCategories": ["Community Service"],
    "tagsKeywords": ["tree planting", "recycling", "education"]
  },
  "administrativeSettings": {
    "groupAdminsManagers": ["user123"],
    "notificationPreferences": "Email notifications for new posts, member requests"
  },
  "webLinks

": [
    {
      "name": "Facebook Page",
      "url": "https://facebook.com/GreenEarthVolunteers",
      "category": "Social Media"
    }
  ]
}
```

These examples illustrate how you might structure documents within the `Account` collection for both user and group accounts, adhering to the detailed model provided. Each document contains a rich set of information tailored to the specific needs of users and groups, facilitating comprehensive account management and functionality within your application.

### Example Document in `relatedAccounts` Sub-collection

```json
{
  "id": "user123",
  "name": "Jane Doe",
  "iconImage": "path/to/jane_icon.png",
  "tagline": "Passionate Volunteer",
  "type": "user",
  "status": "accepted",
  "relationship": "friend",
  "canAccessContactInfo": true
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