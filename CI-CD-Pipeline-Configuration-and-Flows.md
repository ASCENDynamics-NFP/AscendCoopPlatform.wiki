# **CI/CD Pipeline Configuration and Flows**

## **Overview**

This documentation provides an in-depth explanation of the Continuous Integration and Continuous Deployment (CI/CD) pipelines configured for the AscendCoopPlatform project. The pipelines are designed using GitHub Actions and facilitate automated building, testing, and deployment of the application to Firebase Hosting.

---

## **Table of Contents**

1. [CI/CD Pipelines](#cicd-pipelines)
   - [Workflow 1: CI and PR Deployment](#workflow-1-ci-and-pr-deployment)
   - [Workflow 2: Deploy to Firebase Hosting on Merge](#workflow-2-deploy-to-firebase-hosting-on-merge)
   - [Workflow 3: Deploy to PROD Firebase](#workflow-3-deploy-to-prod-firebase)
2. [Environment Variables and Secrets](#environment-variables-and-secrets)
   - [Environment Files and `generate-env.js`](#environment-files-and-generate-envjs)
3. [Firebase Configuration](#firebase-configuration)
   - [Authorized Domains](#authorized-domains)
4. [Branching Strategy](#branching-strategy)
5. [Local Development](#local-development)
6. [Important Notes and Best Practices](#important-notes-and-best-practices)
7. [Conclusion](#conclusion)

---

## **CI/CD Pipelines**

### **Workflow 1: CI and PR Deployment**

**File:** `.github/workflows/ci-pr-deployment.yml`

**Purpose:** This workflow is triggered on pull requests targeting the `main` branch. It performs linting, building, testing, and deploys a preview of the application to Firebase Hosting for testing purposes.

#### **Trigger**

- **Event:** `pull_request`
- **Branches:** `main`

#### **Jobs**

1. **Linting**

   - **Runs On:** `ubuntu-latest`
   - **Steps:**
     - Checkout code.
     - Set up Node.js environment.
     - Install dependencies using `npm ci`.
     - Run linting with `npm run lint`.

2. **Build and Test**

   - **Runs On:** `ubuntu-latest`
   - **Needs:** `lint` (depends on the successful completion of the linting job)
   - **Steps:**
     - Checkout code.
     - Cache Node.js modules.
     - Set up Node.js environment.
     - Install dependencies using `npm ci`.
     - Set environment variables for development.
     - Generate environment file using `node generate-env.js`.
     - Build the project with `npm run build`.
     - Run tests with `npm run test`.

3. **Deploy to Firebase Preview**

   - **Runs On:** `ubuntu-latest`
   - **Needs:** `build-and-test` (depends on the successful completion of the build and test job)
   - **Condition:** Only runs for pull requests originating from the same repository.
   - **Steps:**
     - Checkout code.
     - Cache Node.js modules.
     - Set up Node.js environment.
     - Install dependencies using `npm ci`.
     - Set environment variables for development.
     - Generate environment file.
     - Build the project.
     - Deploy to Firebase Hosting preview channel using `FirebaseExtended/action-hosting-deploy@v0`.

#### **Key Points**

- **Firebase Hosting Preview Channels:** Allows you to share changes before merging them, using unique preview URLs.
- **Secrets Used:**
  - `GITHUB_TOKEN`: Automatically provided by GitHub Actions.
  - `FIREBASE_SERVICE_ACCOUNT_ASCENDCOOPPLATFORM_DEV`: Service account key for Firebase deployment.
  - Firebase configuration secrets (e.g., `DEV_FIREBASE_API_KEY`, `DEV_FIREBASE_AUTH_DOMAIN`, etc.).

#### **Workflow File Example**

```yaml
name: CI and PR Deployment

on:
  pull_request:
    branches:
      - main

jobs:
  # Linting job
  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint

  # Build and test job
  build-and-test:
    runs-on: ubuntu-latest
    needs: lint

    steps:
      - uses: actions/checkout@v4

      - name: Cache node modules
        uses: actions/cache@v3
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Set environment variables
        run: |
          echo "CI=true" >> $GITHUB_ENV
          echo "NODE_ENV=development" >> $GITHUB_ENV
          echo "FIREBASE_API_KEY=${{ secrets.DEV_FIREBASE_API_KEY }}" >> $GITHUB_ENV
          echo "FIREBASE_AUTH_DOMAIN=${{ secrets.DEV_FIREBASE_AUTH_DOMAIN }}" >> $GITHUB_ENV
          echo "FIREBASE_PROJECT_ID=${{ secrets.DEV_FIREBASE_PROJECT_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_STORAGE_BUCKET=${{ secrets.DEV_FIREBASE_STORAGE_BUCKET }}" >> $GITHUB_ENV
          echo "FIREBASE_MESSAGING_SENDER_ID=${{ secrets.DEV_FIREBASE_MESSAGING_SENDER_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_APP_ID=${{ secrets.DEV_FIREBASE_APP_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_MEASUREMENT_ID=${{ secrets.DEV_FIREBASE_MEASUREMENT_ID }}" >> $GITHUB_ENV

      - name: Generate environment file
        run: node generate-env.js

      - name: Build project
        run: npm run build

      - name: Run tests
        run: npm run test

  # Deploy to Firebase Preview
  build_and_preview:
    if: ${{ github.event.pull_request.head.repo.full_name == github.repository }}
    runs-on: ubuntu-latest
    needs: build-and-test

    steps:
      - uses: actions/checkout@v4

      - name: Cache node modules
        uses: actions/cache@v3
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Set environment variables
        run: |
          echo "CI=true" >> $GITHUB_ENV
          echo "NODE_ENV=development" >> $GITHUB_ENV
          echo "FIREBASE_API_KEY=${{ secrets.DEV_FIREBASE_API_KEY }}" >> $GITHUB_ENV
          echo "FIREBASE_AUTH_DOMAIN=${{ secrets.DEV_FIREBASE_AUTH_DOMAIN }}" >> $GITHUB_ENV
          echo "FIREBASE_PROJECT_ID=${{ secrets.DEV_FIREBASE_PROJECT_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_STORAGE_BUCKET=${{ secrets.DEV_FIREBASE_STORAGE_BUCKET }}" >> $GITHUB_ENV
          echo "FIREBASE_MESSAGING_SENDER_ID=${{ secrets.DEV_FIREBASE_MESSAGING_SENDER_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_APP_ID=${{ secrets.DEV_FIREBASE_APP_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_MEASUREMENT_ID=${{ secrets.DEV_FIREBASE_MEASUREMENT_ID }}" >> $GITHUB_ENV

      - name: Generate environment file
        run: node generate-env.js

      - name: Build project
        run: npm run build

      - name: Deploy to Firebase Preview
        id: deploy
        uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: "${{ secrets.GITHUB_TOKEN }}"
          firebaseServiceAccountKey: "${{ secrets.FIREBASE_SERVICE_ACCOUNT_ASCENDCOOPPLATFORM_DEV }}"
          projectId: ascendcoopplatform-dev
```

---

### **Workflow 2: Deploy to Firebase Hosting on Merge**

**File:** `.github/workflows/deploy-firebase-hosting.yml`

**Purpose:** This workflow is triggered when changes are pushed to the `main` branch. It builds the application with development configurations and deploys it to the live channel of Firebase Hosting for the development environment.

#### **Trigger**

- **Event:** `push`
- **Branches:** `main`

#### **Jobs**

1. **Build and Deploy**

   - **Runs On:** `ubuntu-latest`
   - **Steps:**
     - Checkout code.
     - Cache Node.js modules.
     - Set up Node.js environment.
     - Install dependencies using `npm ci`.
     - Set environment variables for development.
     - Generate environment file.
     - Build the project with `npm run build`.
     - Deploy to Firebase Hosting live channel using `FirebaseExtended/action-hosting-deploy@v0`.

#### **Key Points**

- **Deploys to Development Environment:** Uses development Firebase configuration secrets.
- **Secrets Used:**
  - `GITHUB_TOKEN`
  - `FIREBASE_SERVICE_ACCOUNT_ASCENDCOOPPLATFORM_DEV`
  - Firebase configuration secrets for development.

#### **Workflow File Example**

```yaml
name: Deploy to Firebase Hosting on Merge

on:
  push:
    branches:
      - main

jobs:
  build_and_deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Cache node modules
        uses: actions/cache@v3
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Set environment variables
        run: |
          echo "CI=true" >> $GITHUB_ENV
          echo "NODE_ENV=development" >> $GITHUB_ENV
          echo "FIREBASE_API_KEY=${{ secrets.DEV_FIREBASE_API_KEY }}" >> $GITHUB_ENV
          echo "FIREBASE_AUTH_DOMAIN=${{ secrets.DEV_FIREBASE_AUTH_DOMAIN }}" >> $GITHUB_ENV
          echo "FIREBASE_PROJECT_ID=${{ secrets.DEV_FIREBASE_PROJECT_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_STORAGE_BUCKET=${{ secrets.DEV_FIREBASE_STORAGE_BUCKET }}" >> $GITHUB_ENV
          echo "FIREBASE_MESSAGING_SENDER_ID=${{ secrets.DEV_FIREBASE_MESSAGING_SENDER_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_APP_ID=${{ secrets.DEV_FIREBASE_APP_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_MEASUREMENT_ID=${{ secrets.DEV_FIREBASE_MEASUREMENT_ID }}" >> $GITHUB_ENV

      - name: Generate environment file
        run: node generate-env.js

      - name: Build project
        run: npm run build

      - name: Deploy to Firebase Hosting
        uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: "${{ secrets.GITHUB_TOKEN }}"
          firebaseServiceAccountKey: "${{ secrets.FIREBASE_SERVICE_ACCOUNT_ASCENDCOOPPLATFORM_DEV }}"
          channelId: live
          projectId: ascendcoopplatform-dev
```

---

### **Workflow 3: Deploy to PROD Firebase**

**File:** `.github/workflows/deploy-prod-firebase.yml`

**Purpose:** This workflow is triggered when changes are pushed to the `prod` branch. It builds the application with production configurations and deploys it to the production Firebase project.

#### **Trigger**

- **Event:** `push`
- **Branches:** `prod`

#### **Jobs**

1. **Build and Deploy**

   - **Runs On:** `ubuntu-latest`
   - **Steps:**
     - Checkout code.
     - Set up Node.js environment.
     - Install dependencies using `npm ci`.
     - Set environment variables for production.
     - Generate environment file.
     - Build the project with `npm run build:prod`.
     - Install Firebase CLI.
     - Install function dependencies (if using Firebase Functions).
     - Authenticate to Firebase using service account credentials.
     - Deploy to Firebase using `firebase deploy`.

#### **Key Points**

- **Deploys to Production Environment:** Uses production Firebase configuration secrets.
- **Secrets Used:**
  - `GITHUB_TOKEN`
  - `PROD_FIREBASE_PROJECT_ID`
  - `PROD_GOOGLE_APPLICATION_CREDENTIALS`: Service account key with permissions for production deployment.
  - Firebase configuration secrets for production.

#### **Workflow File Example**

```yaml
name: Deploy to PROD Firebase

on:
  push:
    branches:
      - prod

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Set environment variables
        run: |
          echo "CI=true" >> $GITHUB_ENV
          echo "NODE_ENV=production" >> $GITHUB_ENV
          echo "FIREBASE_API_KEY=${{ secrets.PROD_FIREBASE_API_KEY }}" >> $GITHUB_ENV
          echo "FIREBASE_AUTH_DOMAIN=${{ secrets.PROD_FIREBASE_AUTH_DOMAIN }}" >> $GITHUB_ENV
          echo "FIREBASE_PROJECT_ID=${{ secrets.PROD_FIREBASE_PROJECT_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_STORAGE_BUCKET=${{ secrets.PROD_FIREBASE_STORAGE_BUCKET }}" >> $GITHUB_ENV
          echo "FIREBASE_MESSAGING_SENDER_ID=${{ secrets.PROD_FIREBASE_MESSAGING_SENDER_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_APP_ID=${{ secrets.PROD_FIREBASE_APP_ID }}" >> $GITHUB_ENV
          echo "FIREBASE_MEASUREMENT_ID=${{ secrets.PROD_FIREBASE_MEASUREMENT_ID }}" >> $GITHUB_ENV

      - name: Generate environment file
        run: node generate-env.js

      - name: Build project
        run: npm run build:prod

      - name: Install Firebase CLI
        run: npm install -g firebase-tools

      - name: Install function dependencies
        run: |
          cd functions
          npm install

      - name: Authenticate to Firebase
        uses: google-github-actions/auth@v1
        with:
          credentials_json: ${{ secrets.PROD_GOOGLE_APPLICATION_CREDENTIALS }}

      - name: Deploy to Firebase
        run: firebase deploy --force --project ${{ secrets.PROD_FIREBASE_PROJECT_ID }}
```

---

## **Environment Variables and Secrets**

### **Environment Variables**

- **CI**: Set to `true` to indicate the build is running in a Continuous Integration environment.
- **NODE_ENV**: Determines the environment mode (`development` or `production`).

### **Firebase Configuration Variables**

- **FIREBASE_API_KEY**
- **FIREBASE_AUTH_DOMAIN**
- **FIREBASE_PROJECT_ID**
- **FIREBASE_STORAGE_BUCKET**
- **FIREBASE_MESSAGING_SENDER_ID**
- **FIREBASE_APP_ID**
- **FIREBASE_MEASUREMENT_ID**

These variables are essential for initializing Firebase in the application.

### **Secrets**

- **GITHUB_TOKEN**: Automatically provided by GitHub Actions.
- **FIREBASE_SERVICE_ACCOUNT_ASCENDCOOPPLATFORM_DEV**: Service account key for deploying to the development Firebase project.
- **PROD_FIREBASE_PROJECT_ID**: Project ID for the production Firebase project.
- **PROD_GOOGLE_APPLICATION_CREDENTIALS**: Service account key for deploying to the production Firebase project.
- **Firebase Configuration Secrets**: Both development and production secrets for Firebase configuration variables.

**Note:** All secrets are stored securely in the GitHub repository's settings under **Settings > Secrets and variables > Actions**.

---

### **Environment Files and `generate-env.js`**

#### **Overview**

The project uses environment variables and environment files to manage configuration settings for different environments (development and production). The `generate-env.js` script is responsible for generating Angular environment files based on the environment variables set in the CI/CD workflows or local development.

#### **Environment Files**

- **Angular Environment Files:**

  - `src/environments/environment.ts`: Used for development builds.
  - `src/environments/environment.prod.ts`: Used for production builds.

- These files are generated dynamically using the `generate-env.js` script, which reads environment variables and creates the appropriate environment files with the correct configurations.

#### **Environment Variable Files**

- **`.env.*` Files:**

  - **`.env.development`**: Contains environment variables for the development environment.
  - **`.env.production`**: Contains environment variables for the production environment.

- **Usage in Local Development:**

  - Developers can create these files locally to store environment-specific variables.
  - These files are usually included in `.gitignore` to prevent sensitive information from being committed to the repository.

#### **`generate-env.js` Script**

The `generate-env.js` script is a custom Node.js script that reads environment variables and generates the Angular environment files (`environment.ts` or `environment.prod.ts`) accordingly.

##### **Script Functionality**

- **Determines the Environment:**

  - Reads the `NODE_ENV` environment variable to determine whether to generate development or production environment files.

- **Reads Environment Variables:**

  - Accesses environment variables set in the CI/CD workflows or local environment.
  - Variables include Firebase configuration variables and any other necessary configurations.

- **Generates Environment Files:**

  - Creates the appropriate environment file (`environment.ts` or `environment.prod.ts`) in the `src/environments` directory.
  - Writes the configuration settings into the file in a format that Angular can consume.

##### **Script Example**

```javascript
// generate-env.js

const fs = require('fs');
const path = require('path');

// Determine the environment
const env = process.env.NODE_ENV || 'development';

// Define the path to the environment file
const targetPath = env === 'production'
  ? './src/environments/environment.prod.ts'
  : './src/environments/environment.ts';

// Build the environment file content
const envConfigFile = `
export const environment = {
  production: ${env === 'production'},
  firebase: {
    apiKey: '${process.env.FIREBASE_API_KEY}',
    authDomain: '${process.env.FIREBASE_AUTH_DOMAIN}',
    projectId: '${process.env.FIREBASE_PROJECT_ID}',
    storageBucket: '${process.env.FIREBASE_STORAGE_BUCKET}',
    messagingSenderId: '${process.env.FIREBASE_MESSAGING_SENDER_ID}',
    appId: '${process.env.FIREBASE_APP_ID}',
    measurementId: '${process.env.FIREBASE_MEASUREMENT_ID}'
  }
};
`;

// Write the environment file
fs.writeFile(targetPath, envConfigFile, (err) => {
  if (err) {
    console.error(`Error writing environment file: ${err}`);
  } else {
    console.log(`Environment file generated at ${targetPath}`);
  }
});
```

##### **How It Works**

1. **Determine the Environment:**

   - The script checks the `NODE_ENV` variable.
   - If `NODE_ENV` is `'production'`, it targets `environment.prod.ts`.
   - Otherwise, it targets `environment.ts`.

2. **Build the Configuration Object:**

   - Constructs a string containing the environment configuration.
   - Includes Firebase configuration variables.

3. **Write to File:**

   - Writes the configuration string to the appropriate environment file.
   - Logs a message upon successful creation.

##### **Usage in Workflows**

- In the GitHub Actions workflows, the script is executed after setting environment variables:

  ```yaml
  - name: Generate environment file
    run: node generate-env.js
  ```

- Environment variables are set prior to running the script:

  ```yaml
  - name: Set environment variables
    run: |
      echo "CI=true" >> $GITHUB_ENV
      echo "NODE_ENV=development" >> $GITHUB_ENV
      echo "FIREBASE_API_KEY=${{ secrets.DEV_FIREBASE_API_KEY }}" >> $GITHUB_ENV
      # ... other environment variables
  ```

##### **Usage in Local Development**

- **Setting Environment Variables:**

  - Developers can set environment variables in their local environment or use `.env.*` files.

- **Running the Script:**

  - Manually run the script to generate the environment file:

    ```bash
    node generate-env.js
    ```

  - Or include it in npm scripts for convenience:

    ```json
    "scripts": {
      "generate-env:dev": "NODE_ENV=development node generate-env.js",
      "generate-env:prod": "NODE_ENV=production node generate-env.js",
      "build": "npm run build:dev",
      "build:dev": "npm run generate-env:dev && ng build",
      "build:prod": "npm run generate-env:prod && ng build --configuration production",
      "start": "npm run generate-env:dev && ng serve",
      "start:prod": "npm run generate-env:prod && ng serve --configuration production",
      // ... other scripts
    }
    ```

- **Example:**

  - To build for development:

    ```bash
    npm run build
    ```

  - To build for production:

    ```bash
    npm run build:prod
    ```

---

## **Firebase Configuration**

### **Authorized Domains**

To allow Firebase Authentication to work seamlessly across different environments and preview URLs, the following wildcard domains have been added to the **Authorized Domains** in Firebase Authentication settings:

- `*.web.app`
- `*.firebaseapp.com`

**Steps to Add Authorized Domains:**

1. Navigate to the **Firebase Console**.
2. Select your project.
3. Go to **Authentication** > **Sign-in method**.
4. Under **Authorized domains**, click **Add domain**.
5. Enter `*.web.app` and `*.firebaseapp.com`, then add them.

**Security Considerations:**

- Allowing wildcard domains means any subdomain under `web.app` and `firebaseapp.com` can interact with your Firebase Authentication.
- Ensure this aligns with your organization's security policies.
- Regularly monitor authentication activity for any suspicious behavior.

---

## **Branching Strategy**

- **Main Branch (`main`):**

  - Used for development.
  - Merges into `main` trigger the **Deploy to Firebase Hosting on Merge** workflow.
  - Deploys to the development Firebase project.

- **Production Branch (`prod`):**

  - Used for production releases.
  - Pushes to `prod` trigger the **Deploy to PROD Firebase** workflow.
  - Deploys to the production Firebase project.

- **Feature Branches:**

  - Created from `main` for developing new features or fixes.
  - Pull requests into `main` trigger the **CI and PR Deployment** workflow.
  - Allows testing of changes before merging.

---

## **Local Development**

### **Scripts**

- **Start Development Server:**

  ```bash
  npm run start
  ```

  - Generates the development environment file and starts the Angular development server.

- **Build for Development:**

  ```bash
  npm run build
  ```

  - Generates the development environment file and builds the application.

- **Build for Production:**

  ```bash
  npm run build:prod
  ```

  - Generates the production environment file and builds the application with production optimizations.

- **Generate Environment Files Manually:**

  - For development:

    ```bash
    npm run generate-env:dev
    ```

  - For production:

    ```bash
    npm run generate-env:prod
    ```

### **Environment Variable Management**

- **Using `.env.*` Files:**

  - Create `.env.development` and `.env.production` files in the root directory.
  - Define environment variables in the format:

    ```
    FIREBASE_API_KEY=your_api_key
    FIREBASE_AUTH_DOMAIN=your_auth_domain
    # ... other variables
    ```

  - These files are typically included in `.gitignore` to prevent committing sensitive data.

- **Loading Variables in `generate-env.js`:**

  - Modify `generate-env.js` to read from the `.env.*` files if needed.
  - Use packages like `dotenv` to load environment variables from files.

    ```bash
    npm install dotenv
    ```

  - Update `generate-env.js`:

    ```javascript
    // generate-env.js

    const fs = require('fs');
    const path = require('path');
    const dotenv = require('dotenv');

    // Determine the environment
    const env = process.env.NODE_ENV || 'development';

    // Load environment variables from .env.* file
    dotenv.config({ path: `.env.${env}` });

    // Rest of the script...
    ```

### **Best Practices**

- **Do Not Commit `.env.*` Files:**

  - Ensure these files are listed in `.gitignore`.
  - Protect sensitive information.

- **Use Environment Variables Consistently:**

  - Maintain the same variable names across different environments.
  - This consistency simplifies the `generate-env.js` script and workflows.

---

## **Important Notes and Best Practices**

- **Service Accounts and Permissions:**

  - Use separate service accounts for development and production deployments.
  - Assign minimal necessary permissions to service accounts.

- **Secret Management:**

  - Never commit secrets or service account keys to the repository.
  - Store secrets securely in GitHub Secrets.

- **CI Environment Variables:**

  - Setting `CI=true` helps certain tools recognize they are running in a CI environment.

- **Build Configurations:**

  - Ensure `NODE_ENV` is set appropriately (`development` or `production`) to generate correct environment files.

- **Firebase Hosting Action:**

  - Use `FirebaseExtended/action-hosting-deploy@v0` for deploying to Firebase Hosting.
  - The action handles deploying to preview channels and live channels.

- **Authorized Domains Cleanup:**

  - Since wildcard domains are used, there's no need to programmatically add or remove domains.
  - Regular monitoring is still recommended.

- **Consistent Project Naming:**

  - Ensure that project names are consistent across configuration files (e.g., `angular.json`).
  - Avoid discrepancies to prevent build and deployment issues.

- **Testing and Verification:**

  - Regularly test the workflows to ensure they function as expected.
  - Verify deployments by accessing the deployed application.

- **Documentation and Comments:**

  - Keep your code and configuration files well-documented.
  - Add comments where necessary to explain complex configurations.

---

## **Conclusion**

The CI/CD pipelines configured for the AscendCoopPlatform project automate the processes of building, testing, and deploying the application across different environments. By leveraging GitHub Actions, Firebase Hosting, and environment management strategies, the team can ensure consistent and reliable deployments, streamline development workflows, and maintain high code quality through automated testing and linting.

---

**For any questions or further assistance, please contact the development team or refer to the project's README and contributing guidelines.**