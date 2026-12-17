# 🫧 ChatPal

A fun, safe, light-blue themed chat app for you and your friends — built as a **single `index.html`** for GitHub Pages.

## Features

- 🔐 **Username + password accounts** — sign up once, log back in any time. Passwords are protected by Firebase Authentication.
- 🎨 **2D avatar builder** — pick skin color, hair style & color, eyes, mouth, and shirt color. Your avatar shows next to every message.
- 👋 **Start with zero friends** — search usernames, send friend requests, and accept or decline them.
- 💬 **Friend-only private chats** — you can only message people who accepted you as a friend. No public rooms.
- 🖼️ **Send GIFs** — paste any GIF or image link (like `https://media.tenor.com/xxx.gif`) into the chat box and it appears as a picture.
- 🟢 **Live online status** — the top bar shows how many accounts exist and how many people are online right now. Friends show online/offline dots.
- 🚫 **Block users** — block anyone and their messages, and their friend requests, disappear for you.
- 🛡️ **Admin powers for L_VIS** — whoever signs up with the username `L_VIS` gets an Admin panel to ban, unban, or delete accounts.
- 🔀 **Stay logged in & switch accounts** — the app remembers your login even after closing the browser, and up to 5 accounts for one-tap switching on the login screen.
- ☁️ **Works across devices** — because everything is stored in Firebase, your account and chats follow you to any phone or computer.

## Setup (one time, ~5 minutes)

GitHub Pages only hosts files — it can't store passwords or messages. ChatPal uses a free **Firebase** project for that. You only need to do this once:

1. Go to [console.firebase.google.com](https://console.firebase.google.com) and click **Add project** (name it anything, e.g. `chatpal`).
2. In the project, click the **web icon (`</>`)** to register a web app. Copy the `firebaseConfig` object it shows you.
3. Open `index.html`, find the block marked `1) PASTE YOUR FIREBASE CONFIG HERE` at the top of the `<script>` section, and replace the placeholder values with yours.
4. In the Firebase console, go to **Build → Authentication → Sign-in method** and enable **Email/Password**.
5. Go to **Build → Firestore Database → Create database** (choose any location, start in production mode).
6. Go to **Firestore → Rules**, delete everything and paste these rules, then click Publish:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() { return request.auth != null; }
    function isAdmin() { return signedIn() &&
      get(/databases/$(database)/documents/users/$(request.auth.uid)).data.admin == true; }

    match /usernames/{name} {
      allow read: if signedIn();
      allow create: if signedIn();
      allow delete: if isAdmin(); // admin can free a username
    }
    match /users/{uid} {
      allow read: if signedIn();
      allow create: if signedIn() && request.auth.uid == uid;
      allow update: if signedIn() && (
        // you may edit your own doc, but may not shrink or touch other people's fields
        (request.auth.uid == uid &&
          request.resource.data.username == resource.data.username &&
          request.resource.data.usernameLower == resource.data.usernameLower &&
          request.resource.data.banned == resource.data.banned &&
          request.resource.data.admin == resource.data.admin &&
          request.resource.data.friends.hasAll(resource.data.friends) &&
          request.resource.data.blocked.hasAll(resource.data.blocked) &&
          request.resource.data.friends.size >= resource.data.friends.size &&
          request.resource.data.blocked.size >= resource.data.blocked.size)
        || isAdmin() // admins may ban/unban and manage accounts
      );
      allow delete: if isAdmin();
    }
    match /requests/{id} {
      allow read, delete: if signedIn() &&
        (resource.data.toUid == request.auth.uid || resource.data.from == request.auth.uid);
      allow create: if signedIn() && request.resource.data.from == request.auth.uid;
    }
    match /chats/{chatId}/messages/{msg} {
      allow read, create: if signedIn() && chatId.split("__").hasAny([request.auth.uid]);
      allow update, delete: if false;
    }
  }
}
```

> Note: friend list changes also happen when *accepting* someone else's request (your list grows). The rules above allow your own list to grow and other side's acceptance is done by the other user editing their own doc — both are covered.

7. Done! Open the site and sign up.

## Publish to GitHub Pages

1. Create a new **public** repository on GitHub (e.g. `chatpal`).
2. Upload `index.html` (and this README) to it.
3. Go to **Settings → Pages → Source → Deploy from a branch → main → / (root)** and save.
4. Your app will be live at `https://YOUR-USERNAME.github.io/chatpal/`.

> Tip: after adding your Firebase config, also add your Pages URL in **Firebase console → Authentication → Settings → Authorized domains**, so logins work on your live site.

## How to use

1. **Sign up** with a username (3+ characters, no spaces) and a password (6+ characters). Usernames are globally unique — nobody else can ever take yours.
2. **Design your avatar** — the builder opens right after sign-up. You can reopen it any time with **🎨 My avatar**.
3. **Find friends** — type their exact or partial username in the search box and press **+ Add**.
4. Once they accept, they appear under **My friends** — click them to chat.
5. To send a GIF, copy the image link (right-click a GIF → *Copy image address*) and paste it as the message.
6. **Stay logged in** — closing the tab doesn't log you out. Use **🔀 Switch account** to jump to the login screen; your saved accounts appear as one-tap buttons there.

### Admin (L_VIS)

The first person to sign up with the username **L_VIS** automatically becomes the admin and sees a **🛡️ Admin** button. From there they can see every account with its online/banned status, **ban** someone (they get logged out instantly and can't log back in), **unban**, or **delete** an account completely.

## Tech

- Single static `index.html` — no build step, no frameworks.
- [Firebase Authentication](https://firebase.google.com/docs/auth) (email/password, usernames mapped to hidden internal emails) + [Cloud Firestore](https://firebase.google.com/docs/firestore) for real-time data.
- Avatars are inline SVGs rendered in the browser.
