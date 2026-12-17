# Shared savings tracker: Supabase version

You and your partner each sign in with your own email and password and see the same data. When one of you adds something, it appears for the other within a second or two.

Files:
- `index.html`: the whole app.
- `setup.sql`: creates the database tables and security rules. Run it once.

---

## Step 1: Create your Supabase project (about 5 minutes)

1. Sign up at **supabase.com** (free) and click **New project**.
2. Give it a name such as `savings`, choose a strong database password and save it somewhere safe, and pick the region closest to you. Click **Create** and wait about a minute.

## Step 2: Run the setup script

1. In the left menu, open **SQL Editor** and click **New query**.
2. Open `setup.sql` in VS Code, copy **everything**, paste it into the editor and click **Run**.
3. You should see "Success. No rows returned". Running it again later is harmless.

This creates three tables (`households`, `members`, `records`) and the rules that make sure:
- only the two people in a household can see or change its data,
- nobody can join without the invite code, and no third person can join,
- people who aren't signed in can't read anything.

## Step 3: Copy your two keys into the app

1. In Supabase, open **Project Settings → API** (on newer projects: **Project Settings → Data API** and **API Keys**).
2. Copy the **Project URL** (it looks like `https://abcdefgh.supabase.co`).
3. Copy the **anon public** key. On newer projects it's called the **publishable** key and starts with `sb_publishable_`.
4. In VS Code, open `index.html`, search (Ctrl+F) for `SUPABASE_URL` and paste the values between the quotes:

   ```js
   const SUPABASE_URL='https://abcdefgh.supabase.co';
   const SUPABASE_ANON_KEY='sb_publishable_...';
   ```

   The anon / publishable key is designed to sit inside a public website. The database rules from Step 2 are what keep your data private.

   **Never** paste the `service_role` key or a `sb_secret_` key into the app or share it with anyone; it bypasses every rule. The app refuses it if you try.

If you skip this step, the app asks for the two values the first time it opens on each device instead.

## Step 4: Put the website online

**Netlify (easiest):**
1. Go to **app.netlify.com/drop**.
2. Drag the folder containing `index.html` onto the page.
3. You get an address like `https://something.netlify.app`. You can rename it in Site configuration.

**Or GitHub Pages:** upload `index.html` to a GitHub repository, then go to Settings → Pages → Branch `main` → Save.

To update the app later, drag the folder onto Netlify again, or upload the new file to GitHub.

## Step 5: Tell Supabase your website address

So that confirmation and password-reset emails link back to your site:
1. In Supabase, open **Authentication → URL Configuration**.
2. Set **Site URL** to your website address, for example `https://something.netlify.app`.
3. Under **Redirect URLs**, add the same address followed by `/**`.

**Optional:** to skip the "confirm your email" step, go to **Authentication → Sign In / Providers → Email** and turn off **Confirm email**. Supabase's free plan only sends a few emails per hour, so this avoids waiting on them.

## Step 6: Start using it together

1. **You:** open your website → **Create account** → enter your name, email and a password. If email confirmation is on, click the link in the email, then sign in.
2. Choose **Create household** and give it a name.
3. Go to **Settings** and find your **invite code**, for example `4F9A21C7`. Send it to your partner.
4. **Your partner:** opens the same website → **Create account** → **Join with a code** → enters the code.

That's it. You'll both see the same data. On iPhone, open the site in Safari and tap **Share → Add to Home Screen** so it opens like an app.

---

## Moving the data you already entered

If you used the earlier version in a browser, open the new site **in that same browser**, sign in, and go to **Settings**. A **Move data from this browser** box appears. Click **Import into our household**.

If you saved a JSON backup, use **Restore a backup** in Settings on any device.

## Good to know

- **Free plan pause:** Supabase pauses a free project after about a week without activity. Your data is kept. If the app won't load, open your Supabase dashboard and click **Restore project**. Using the app regularly keeps it awake.
- **Backups:** Settings → **Download full backup (JSON)** every so often is cheap insurance.
- **Forgot password:** use the link on the sign-in screen. It needs Step 5 to be done.
- **Leaving or resetting:** to start over, delete the household's row in Supabase under **Table Editor → households**. That also removes its members and records.

## Editing the app

Everything is in `index.html`. The colours are the CSS variables at the top of `<style>`. The category lists are `ECAT` (expenses) and `SCAT` (short-term fund types) near the top of the `<script>`. The Supabase code is in the section marked `storage (Supabase)`.
