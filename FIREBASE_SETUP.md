# Connect BuildTrack LK to Firebase

BuildTrack saves records to browser storage first. Firebase Authentication and Cloud Firestore add account-based cloud sync. Sign in with the same email/password account on another device to access the same project data.

## 1. Create a Firebase project and web app
1. Open https://console.firebase.google.com/ and create a project.
2. From Project Overview, add a **Web app** and register it.
3. Copy the Firebase configuration object provided for that web app.

## 2. Enable email/password authentication
1. Open **Build → Authentication → Get started**.
2. Open **Sign-in method**.
3. Enable **Email/Password** and save.

## 3. Create Cloud Firestore
1. Open **Build → Firestore Database** and create the database.
2. Open the **Rules** tab.
3. Replace the rules with the contents of `firestore.rules` in this repository, then publish them.
4. Do not leave the database in test mode for a public deployment.

## 4. Add the Firebase configuration to the app
Open `index.html` in GitHub and find `const FIREBASE_CONFIG = null;`. Replace `null` with your own Firebase web app configuration:

```js
const FIREBASE_CONFIG = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.firebasestorage.app",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

Use the actual values copied from Firebase, save the file to the `main` branch, and wait for GitHub Pages to redeploy. Never place service-account private keys or Admin SDK credentials in browser code.

## 5. Create and use your BuildTrack account
1. Open the deployed site while online.
2. Open **Backup & Sync**.
3. Select **Create Account** once.
4. Sign in with that same account on your other devices.

## Offline mode
- Project data is saved in the browser's `localStorage` before cloud sync is attempted.
- The service worker caches the app shell and external libraries as they load. Visit the site online and reload it once before relying on offline mode.
- Creating accounts, signing in, Firebase sync, and cross-device updates require an internet connection.
- Browser storage can be cleared, so download a JSON backup regularly.

## Excel export
The **Excel / CSV** button downloads a UTF-8 CSV report that opens in Microsoft Excel, LibreOffice Calc, and Google Sheets. It includes the active project's details, client income, material bills, subcontractor payments, and site overheads.
