# 🛡️ SAFETY.md — Staying safe on ChatPal

ChatPal is meant to be a **fun and safe** place to talk to people you already know. Read this together with a parent or guardian if you are under 13.

## The rules of ChatPal

1. **Only add people you know in real life** — friends from school, family, teammates. Never accept requests from strangers.
2. **Never share private info** — no real full name, home address, school name, phone number, passwords, or photos you wouldn't show a parent.
3. **Be kind** — no bullying, mean jokes, hate speech, or scary content. Treat people the way you want to be treated.
4. **No inappropriate GIFs or links** — if it wouldn't be okay in a classroom, don't send it.
5. **Keep your password secret** — not even your best friend needs it. Nobody from ChatPal will ever ask for it.

## Safety features built in

| Feature | What it does |
| --- | --- |
| Friend-only chats | You can only exchange messages with people who accepted your friend request. There are no public rooms where strangers can message you. |
| Block button | In any chat, press **🚫 Block**. Their messages and friend requests disappear for you instantly. You can unblock later. |
| Real passwords | Passwords are checked by Firebase Authentication and never stored in plain text. |
| Private sessions | Chat messages live in a session shared only by you and your friend. |
| Admin panel | The `L_VIS` admin account can ban or delete accounts that break the rules. |

## What to do if something feels wrong

- **Someone is being mean?** Block them (🚫 in the chat header) and don't reply.
- **A stranger adds you?** Press **Decline** on the request.
- **Something scary or inappropriate happens?** Tell a parent, guardian, or teacher right away — screenshot first if you can.
- **Someone asks for your password or private info?** Never give it, and tell an adult.

## For parents & guardians

- ChatPal stores data in your own Firebase project — you control the database and can review or delete any data there.
- **Admin powers:** whoever registers the username `L_VIS` gets an Admin panel to ban, unban, or delete any account. We recommend a parent or trusted guardian holds this account. Banning instantly logs the person out and blocks further logins.
- To delete a child's account: open the Firebase console → **Authentication** → delete the user, and **Firestore** → delete their `users/{uid}` document. Their messages will remain in `chats/` and can be deleted there too.
- The app has no public feed, no search engine visibility, and no way for strangers to message a child directly — all messaging requires mutual friend acceptance.
- Consider reviewing the [Firestore rules in README.md](README.md#setup-one-time-5-minutes) — they restrict who can read and write data.

## Reminder

Nothing online is 100% private. Think before you send — a message or GIF can be screenshotted even after you send it.
