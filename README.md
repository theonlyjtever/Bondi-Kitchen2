# Bondi Kitchen: standalone app

Everything in `public/` is the app. `bondi-kitchen-backup.json` holds your 208 items from the Claude version (keep it out of `public/`).

## One-time setup

### Part 1: Firebase (in a browser, about 10 minutes)

1. Go to console.firebase.google.com, sign in with jmfaux36@gmail.com and press **Create a project** (any name, e.g. bondi-kitchen). Google Analytics isn't needed. Stay on the free Spark plan.
2. **Build > Authentication > Get started**, then under **Sign-in method** turn on **Google** and **Email/Password**. Email/Password is what the kitchen tablet uses inside Fully, where Google's own sign-in is blocked.
3. **Build > Firestore Database > Create database**, pick the Sydney location (australia-southeast1) and start in production mode.
4. In Firestore, open the **Rules** tab, replace everything there with the contents of `firestore.rules`, and press **Publish**.
5. **Project settings (gear) > Your apps > Web (</>)**, register an app called Bondi Kitchen, and copy the `firebaseConfig` values into `public/config.js` in place of `firebase: null`. These values aren't secret; they only say which Firebase project to use.

### Part 2: put it on GitHub Pages (like Wet My Plants, no installs needed)

1. On github.com make a new **public** repository called `bondi-kitchen`. Tick **Add a README** so it starts with a `main` branch.
2. In the repo press **Add file > Upload files** and drag in everything inside the `public` folder (the files and the `app` and `icons` folders, not the `public` folder itself), so `index.html` sits at the top. Press **Commit changes**.
3. **Settings > Pages**: under **Build and deployment** pick **Deploy from a branch**, then `main` and `/ (root)`, and press **Save**. After a minute or two the app is at `https://theonlyjtever.github.io/bondi-kitchen/`.
4. Back in Firebase, **Authentication > Settings > Authorized domains > Add domain** and add `theonlyjtever.github.io`. Without it, sign-in won't work.

To update the app later, upload the changed files the same way; they replace the old ones.

## Install it

- **Your Galaxy S24+:** open the app's address in Chrome, sign in with Google, then tap the menu (three dots) and **Install app** (or **Add to home screen**).
- **The kitchen tablet (Fully):** point the panel's Bondi Kitchen button at the app's address. On the sign-in screen, type your email and a password and tap **Make a password**. Firebase emails you a link: open it on any device, then tap **I've clicked the link** on the tablet. If the email already has an account from Google sign-in, Firebase emails a link to set a password instead; set it, then sign in on the tablet.

## Bring your food across

Open the app on any device, go to **Settings > Import backup** and pick `bondi-kitchen-backup.json`. It holds the 208 items as they were last saved in the Claude version, on 24 November.

## Sharing the kitchen

Only jmfaux36@gmail.com can open it at first. Add other people's email addresses in **Settings > People in this kitchen**. They can sign in with Google or with a password.

## Photo scanning and the chef (optional)

These use Claude and need an API key from console.anthropic.com (pay as you go; set a monthly spend limit there). Paste it in **Settings > Claude**. Requests use Claude Opus 5.5 with server-side fallbacks turned on, so a declined request can be retried on another model automatically.
