# Penalty Shootout — free multiplayer browser game

This is a small 2-player penalty shootout that runs in a browser. Share a room link; one player shoots while the other chooses where to dive. Each player takes five shots.

## What you need

- A free Supabase account: https://supabase.com/
- A free Vercel account: https://vercel.com/
- A GitHub account: https://github.com/

The game uses Supabase Realtime Broadcast and Presence. No database tables are required.

## 1. Configure Supabase

1. Create a new project in Supabase.
2. Open **Project Settings → API** (or **Data API / API Keys**, depending on the dashboard version).
3. Copy the **Project URL** and the **anon / publishable key**.
4. Open `index.html` and replace:

```js
const SUPABASE_URL = "YOUR_SUPABASE_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
```

Use the public anon/publishable key only. Never use a `service_role` or secret key in browser code.

5. In Supabase, open **Project Settings → Realtime** and ensure Realtime is available/enabled for the project. The game uses private room names only as a convenience; the room code is not a security boundary.

## 2. Test locally

Open `index.html` in a browser after adding the Supabase settings. Test with two separate browsers or one normal and one private/incognito window.

## 3. Deploy free on Vercel

1. Create a GitHub repository, for example `penalty-shootout`.
2. Upload `index.html` to the repository root.
3. Sign in to Vercel and choose **Add New → Project**.
4. Import your GitHub repository.
5. Framework preset: **Other**. Build command: leave empty. Output directory: `.` (or leave default if Vercel detects the static site).
6. Deploy.
7. Vercel gives you a URL such as `https://your-game.vercel.app`.

Send that URL to your friend. They open it, enter a name, and join using the room code. The creator copies the invite link from inside the game.

## Important notes

- The Vercel URL is public. Anyone with a room code/link may attempt to join. Share codes only with friends.
- This is a starter version, not a production-hardened game. It does not include accounts, chat, anti-cheat protections, reconnection recovery, or persistent match history.
- The host browser coordinates the match. The host must remain connected during the game.
- Free service limits and policies can change.
