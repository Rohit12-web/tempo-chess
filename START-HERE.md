# Open TempoChess

1. Extract the complete project ZIP and open the folder containing `landing.html`.
2. Use localhost or HTTPS when possible. Web Crypto and browser storage can be restricted for directly opened `file:` pages.
3. Open `landing.html`, choose **Get started**, and create a player account. Existing accounts use **Log in**.
4. From Home, choose Play, Puzzles, Openings, Notebook, Progress or Learn.
5. The administrator uses the same Login page and is routed separately to `admin.html`.

## Explore the features

- Play against the bot or a friend on the same device.
- Save positions from Puzzles or Replay to your personal Notebook, where you can search, edit and delete notes.
- Use **Practice mistakes** to revisit puzzles where you needed help.
- Finish an opening lesson and choose **Play from here** to continue against the bot.
- Open Learn for five interactive beginner rule exercises, or Progress to view your practice statistics.

## Keep your progress

Keep `css/`, `js/` and `assets/` beside the HTML pages. No installation, backend or build step is required.

Accounts, password hashes, sessions and progress are saved in your browser. Use the same browser and origin to retain access. Older passwordless profiles can be linked once during sign-up; see [ADMIN-GUIDE.md](ADMIN-GUIDE.md). Local data does not sync across devices, and browser-side authentication is not secure public-site authentication.

Read [README.md](README.md) for the full feature guide, setup details and manual testing checklist.
