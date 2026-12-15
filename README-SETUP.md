# MY DIARY — setup guide (Android-friendly)

This is a personal diary PWA with Firebase email/password sign-in and Cloud Firestore storage.

## 1) Create Firebase project (free Spark plan)
1. Open https://console.firebase.google.com/ in Chrome on your Android phone.
2. Create a project named `my-diary` (or any available project ID). Keep the plan on **Spark / no-cost**.
3. In Project Overview, tap the Web icon `</>` to register a web app named `MY DIARY`.
4. Copy the Firebase config values shown by Firebase.
5. Open `firebase-config.js` in this project and replace every `PASTE_...` value with the matching values. Keep the quotes.

## 2) Turn on sign-in
1. Firebase Console → Build → Authentication → Get started.
2. Sign-in method → Email/Password → Enable → Save.
3. Create your account from the MY DIARY website. Use a strong, unique password.

## 3) Create the cloud database
1. Firebase Console → Build → Firestore Database → Create database.
2. Choose production mode and a nearby region. Confirm.
3. Open the Rules tab.
4. Replace the rules with the full contents of `firestore.rules` in this folder, then tap Publish.

The rules are important: each signed-in account can read and change only its own diary entries. Do not use public test rules.

## 4) Publish the website free
Recommended route: Cloudflare Pages (you have used it before).
1. Upload the project files to a GitHub repository, or use Cloudflare Pages Direct Upload.
2. In Cloudflare, Workers & Pages → Create → Pages → Connect to Git.
3. Select the repository. For this plain HTML site, use no build command and set the output directory to `/` or the repository root as Cloudflare's setup screen requests.
4. Deploy. Open the HTTPS `pages.dev` URL.

You can also use another static HTTPS host. Do not open `index.html` as a local file; Firebase sign-in needs the hosted site.

## 5) Install on your Android phone
1. Open the HTTPS website in Chrome.
2. Chrome menu (⋮) → Install app / Add to Home screen.
3. Launch MY DIARY from your home screen.

## 6) Later: create an Android APK
1. Open https://www.pwabuilder.com/ and enter your published HTTPS website URL.
2. Choose Package for Stores / Android, then generate the package. Select the Android option suitable for installing/testing on your own device.
3. Download the generated package, follow the signing instructions, and install the APK on your phone.
4. Keep your signing key and passwords private and backed up. Google Play publishing requires a separate paid developer account; personal APK installation does not.

## Important privacy notes
- Firebase config in a web app is not a secret; Firestore Security Rules protect diary records. Never paste a Firebase service-account key into this project.
- Use a unique password and sign out on shared devices.
- Cloud storage is not a substitute for a backup. Export/backup features are not included in this starter version yet.
- Free quotas apply. If a quota is exceeded, Firebase may stop that service for the rest of the billing period on Spark. No payment method is needed for Spark, but do not switch to Blaze if you want to avoid pay-as-you-go billing.
- This app stores text entries only; it does not upload photos or attachments.
