# 📚 **Geocoding Backend Logic Documentation**

This documentation provides an overview of the **Geocoding Backend Logic** implemented across the Firebase Cloud Functions for **Accounts** and **Listings**. It covers the architecture, key functionalities, shared utility methods, and detailed workflows for both **Account Update** and **Listing Create/Update** triggers.

---

## 📑 **Table of Contents**
1. [[Overview](https://chatgpt.com/c/676ec84d-c370-8006-8b79-2889e932afee?model=gpt-4o#overview)](#overview)  
2. [[Key Components](https://chatgpt.com/c/676ec84d-c370-8006-8b79-2889e932afee?model=gpt-4o#key-components)](#key-components)  
3. [Shared Utility: `geocodeAddress`](#shared-utility-geocodeaddress)  
4. [[Account Update Trigger](https://chatgpt.com/c/676ec84d-c370-8006-8b79-2889e932afee?model=gpt-4o#account-update-trigger)](#account-update-trigger)  
5. [[Listing Create Trigger](https://chatgpt.com/c/676ec84d-c370-8006-8b79-2889e932afee?model=gpt-4o#listing-create-trigger)](#listing-create-trigger)  
6. [[Listing Update Trigger](https://chatgpt.com/c/676ec84d-c370-8006-8b79-2889e932afee?model=gpt-4o#listing-update-trigger)](#listing-update-trigger)  
7. [[Error Handling](https://chatgpt.com/c/676ec84d-c370-8006-8b79-2889e932afee?model=gpt-4o#error-handling)](#error-handling)  
8. [[Security Considerations](https://chatgpt.com/c/676ec84d-c370-8006-8b79-2889e932afee?model=gpt-4o#security-considerations)](#security-considerations)  
9. [[Environment Configuration](https://chatgpt.com/c/676ec84d-c370-8006-8b79-2889e932afee?model=gpt-4o#environment-configuration)](#environment-configuration)  
10. [[Future Improvements](https://chatgpt.com/c/676ec84d-c370-8006-8b79-2889e932afee?model=gpt-4o#future-improvements)](#future-improvements)  

---

## 1️⃣ **Overview**

The **Geocoding Backend Logic** enables Firebase Cloud Functions to automatically **geocode addresses** in `accounts` and `listings` documents. It utilizes the **Google Geocoding API** to translate human-readable addresses into geographical coordinates (latitude & longitude) and store them in Firestore.

### ✅ **Key Goals:**
- Ensure **data consistency** across address fields.  
- Avoid redundant address geocoding by detecting changes.  
- Centralize geocoding logic in a **reusable utility module**.  
- Handle errors gracefully with proper logging.

---

## 2️⃣ **Key Components**

### 📦 **1. Utility Module (`utils/geocoding.ts`)**
- Centralized geocoding logic to reduce code duplication.  
- Fetches data from Google Geocoding API.  
- Handles error scenarios (e.g., invalid addresses, API errors).

### 📦 **2. Account Trigger (`onUpdateAccount`)**
- Detects address changes in account documents.  
- Geocodes updated addresses and saves them to Firestore.

### 📦 **3. Listing Create Trigger (`onCreateListing`)**
- Geocodes addresses upon listing creation.  
- Ensures new addresses are properly stored in Firestore.

### 📦 **4. Listing Update Trigger (`onUpdateListing`)**
- Detects address changes in listings.  
- Updates Firestore with geocoded results.

---

## 3️⃣ **Shared Utility: `geocodeAddress`**

### 📄 **File:** `utils/geocoding.ts`

### 🔧 **Purpose:**
Centralizes geocoding logic for both Accounts and Listings triggers. Fetches geolocation data from the **Google Geocoding API** and returns a `GeocodeResult` object.

### ⚙️ **Function Definition:**

```ts
/**
 * Geocode an address string using Google’s Geocoding API.
 *
 * @param {string} address - The address string to geocode.
 * @return {Promise<GeocodeResult | null>} A promise resolving to a geocoded result or null.
 */
export async function geocodeAddress(address: string): Promise<GeocodeResult | null>
```

### 📊 **Response Object:**
```ts
interface GeocodeResult {
  formatted_address: string; // Human-readable address
  lat: number; // Latitude
  lng: number; // Longitude
}
```

### 📝 **Implementation Highlights:**
- Builds a URL using the **Google API Key** from Firebase Config (`functions.config().google.apikey`).  
- Fetches geolocation data from `https://maps.googleapis.com/maps/api/geocode/json`.  
- Parses and returns the first valid result.  
- Logs warnings for invalid addresses or API failures.  

---

## 4️⃣ **Account Update Trigger**

### 📄 **File:** `onUpdateAccount.ts`

### 📌 **Trigger Details:**
- **Trigger Path:** `accounts/{accountId}`  
- **Event:** `onUpdate`  

### ⚙️ **Workflow:**
1. Detect changes in the `addresses` array (compare `before` and `after`).  
2. If changes detected:
   - Iterate over each address.  
   - Build a formatted string (`street, city, state, country`).  
   - Pass the string to `geocodeAddress`.  
   - Update each address with:
     - `formatted` address string.  
     - `geopoint` (Firestore `GeoPoint` object).  
3. Save updated addresses back to Firestore.

### 📝 **Key Code Example:**
```ts
const newAddresses = await Promise.all(
  addressesAfter.map(async (addr) => {
    const addressString = [addr.street, addr.city, addr.state, addr.country].filter(Boolean).join(", ");
    const geocoded = await geocodeAddress(addressString);

    if (geocoded) {
      return {
        ...addr,
        formatted: geocoded.formatted_address,
        geopoint: new admin.firestore.GeoPoint(geocoded.lat, geocoded.lng),
      };
    }
    return addr;
  })
);
```

---

## 5️⃣ **Listing Create Trigger**

### 📄 **File:** `onCreateListing.ts`

### 📌 **Trigger Details:**
- **Trigger Path:** `listings/{listingId}`  
- **Event:** `onCreate`  

### ⚙️ **Workflow:**
1. On creation, check for an `addresses` array.  
2. If addresses exist:
   - Geocode each address using `geocodeAddress`.  
   - Update each address with:
     - `formatted` address string.  
     - `geopoint`.  
3. Update Firestore with geocoded addresses.

---

## 6️⃣ **Listing Update Trigger**

### 📄 **File:** `onUpdateListing.ts`

### 📌 **Trigger Details:**
- **Trigger Path:** `listings/{listingId}`  
- **Event:** `onUpdate`  

### ⚙️ **Workflow:**
1. Compare `before` and `after` `addresses` array.  
2. If changes detected:
   - Geocode updated addresses.  
   - Save the `formatted` and `geopoint` fields to Firestore.  
3. Update related documents (`relatedAccounts` and `relatedListings`) if other relevant fields changed.

---

## 7️⃣ **Error Handling**

- **Network Errors:** Logged using `logger.error`.  
- **Invalid Addresses:** Warned with `logger.warn`.  
- **Firestore Update Failures:** Caught and logged.

### 🛡️ **Retry Logic:**
- No explicit retry logic implemented.  
- Firebase automatically retries certain transient errors.

---

## 8️⃣ **Security Considerations**

- The **Google API Key** is securely stored in Firebase Config (`functions.config().google.apikey`) and **not hardcoded**.  
- The `geocodeAddress` function ensures only valid requests are sent.  
- Cloud Functions enforce Firebase IAM permissions to prevent unauthorized access.

---

## 9️⃣ **Environment Configuration**

### ✅ **Set API Key:**
Run the following command to set the **Google API Key**:
```bash
firebase functions:config:set google.apikey="YOUR_GOOGLE_API_KEY"
firebase deploy --only functions
```

### ✅ **Local Testing:**
Add an environment variable for local testing:
```bash
export GOOGLE_API_KEY="YOUR_GOOGLE_API_KEY"
```

---

## 🔟 **Future Improvements**

1. Implement **batch geocoding** for optimized performance.  
2. Add **reverse geocoding** for more detailed location metadata.  
3. Introduce **caching** for previously geocoded addresses.  
4. Add **retry strategies** for transient API errors.  

---

## 🛠️ **Conclusion**

This implementation ensures a **robust**, **reusable**, and **scalable** geocoding solution for Firebase Firestore documents. The `geocodeAddress` utility serves as the backbone, while Cloud Functions handle updates effectively across both **Accounts** and **Listings**. 

If you encounter any errors or need further clarification, feel free to consult the **Logs in Firebase Functions Console** or **reach out to the development team**. 🚀