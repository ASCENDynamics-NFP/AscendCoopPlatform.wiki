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
     - Deploy to Firebase Hosting preview channel using `FirebaseExtended/action-hosting-deploy@v1`.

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
        uses: FirebaseExtended/action-hosting-deploy@v1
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
     - Deploy to Firebase Hosting live channel using `FirebaseExtended/action-hosting-deploy@v1`.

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
        uses: FirebaseExtended/action-hosting-deploy@v1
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

- **Development Server:**

  ```bash
  npm run start
  ```

  - Builds and serves the application in development mode.

- **Production Build:**

  ```bash
  npm run build:prod
  ```

  - Builds the application using production configurations.

### **Environment Files**

- **generate-env.js**: A script that generates environment files (`environment.ts` or `environment.prod.ts`) based on the `NODE_ENV` variable.

- **Usage:**

  ```bash
  NODE_ENV=development node generate-env.js
  ```

  or

  ```bash
  NODE_ENV=production node generate-env.js
  ```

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

  - Use `FirebaseExtended/action-hosting-deploy@v1` for deploying to Firebase Hosting.
  - The action handles deploying to preview channels and live channels.

- **Authorized Domains Cleanup:**

  - Since wildcard domains are used, there's no need to programmatically add or remove domains.
  - Regular monitoring is still recommended.

---

## **Conclusion**

The CI/CD pipelines configured for the AscendCoopPlatform project automate the processes of building, testing, and deploying the application across different environments. By leveraging GitHub Actions and Firebase Hosting, the team can ensure consistent and reliable deployments, streamline development workflows, and maintain high code quality through automated testing and linting.

---

**For any questions or further assistance, please contact the development team or refer to the project's README and contributing guidelines.**