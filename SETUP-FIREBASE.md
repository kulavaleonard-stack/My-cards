# 🔥 Firebase Setup Guide — My Cards Cloud Sync

## Step 1 — Create a Firebase project (free, 5 min)

1. Go to **console.firebase.google.com**
2. Click **"Add project"**
3. Name it: `my-cards` → Continue
4. Disable Google Analytics (optional) → **Create project**

## Step 2 — Enable Authentication

1. In left menu → **Authentication** → Get started
2. Tab **Sign-in method**
3. Enable **Email/Password** → Save
4. Enable **Google** → Select your email as support → Save

## Step 3 — Create Firestore Database

1. In left menu → **Firestore Database** → Create database
2. Choose **"Start in production mode"** → Next
3. Select region **"eur3 (Europe)"** → Enable

## Step 4 — Set Firestore Security Rules

In Firestore → Rules tab, replace everything with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

Click **Publish**.

## Step 5 — Get your config keys

1. In Firebase console → ⚙ Project settings (gear icon)
2. Scroll to **"Your apps"** → Click **</>** (Web)
3. Register app name: `my-cards-web` → Register
4. Copy the `firebaseConfig` object — it looks like:

```javascript
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "my-cards-xxx.firebaseapp.com",
  projectId: "my-cards-xxx",
  storageBucket: "my-cards-xxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123:web:abc..."
};
```

## Step 6 — Paste into index.html

Open `index.html` in a text editor (Notepad, TextEdit, etc.)

Search for: `PASTE_YOUR_API_KEY_HERE`

Replace the entire `FIREBASE_CONFIG` block with your values:

```javascript
const FIREBASE_CONFIG = {
  apiKey:            "AIza...",           // ← your apiKey
  authDomain:        "my-cards-xxx.firebaseapp.com",
  projectId:         "my-cards-xxx",
  storageBucket:     "my-cards-xxx.appspot.com",
  messagingSenderId: "123456789",
  appId:             "1:123:web:abc..."
};
```

## Step 7 — Deploy to Netlify

Drag the whole folder (with the updated index.html) to app.netlify.com/drop

## Done! ✓

- Open the app → Tap the 👤 icon (top right)
- Create account or sign in with Google
- Tap **↑↓ Sync now** to back up your cards to the cloud
- Install the app on another phone → sign in → sync → all cards appear!

## Free tier limits (Firebase Spark plan)
- 1 GB Firestore storage
- 50,000 reads/day
- 20,000 writes/day
- Authentication: unlimited users
→ **More than enough for personal use.**
