# TempoChess administrator guide

## Sign in

Use `login.html` like every other user. The administrator username is **Rohit** and the initial demonstration password is **rohit@128**. These credentials are for the local academic demonstration only. A successful administrator login routes to `admin.html`; player logins route to `index.html`.

The initial password is represented in source only by a salted PBKDF2-SHA-256 hash and its parameters. The administrator can change it from the password form in the dashboard. A changed password is not reset on reload.

## Dashboard

The administrator dashboard remains separate from player navigation. It supports custom puzzle creation, legal position and solution validation, previews, drafts, publishing, search, filters, editing and deletion. Published custom puzzles are shared between player accounts in this browser, while attempts and completion records remain personal to each player.

Use **Sign out** to clear the current browser session. A player session cannot initialise the dashboard or use management actions.

## Local-only limitations

Accounts, password hashes, sessions and puzzles are stored in this browser's local storage. Publishing does not distribute a puzzle to other visitors, devices or browsers. Browser-side checks can be bypassed by someone who controls the browser or its storage, so this is not secure public-site authentication or server-enforced authorization. Web Crypto password hashing requires localhost or HTTPS in browsers that restrict cryptography on `file:` URLs.

## Older profiles

If the project already contains `tempo-local-profiles`, sign up and choose **Link an older local profile**. Older profiles had no passwords, so the browser cannot verify their original owner. The selected profile's existing internal ID and `tempo-local-progress:<id>` data are retained, then the profile is removed from the unrestricted legacy list. An ID can be linked only once. If an older profile was named Rohit, choose a different login username; it is not granted administrator privileges.

The migration writes the new account before removing the legacy list entry. If storage is blocked or full, the UI reports the failure instead of claiming success. Custom puzzles are not player data and are not removed by player migration or deletion.
