# Kudos Tracker

A web version of the **Networking Group KPI Tracker** spreadsheet (`Networking_Group_KPI_Kudos_Tracker_v3.xlsx`). It uses the same roster, Points Key, scoring formulas, KPI Log, Leaderboard columns, and auto-badges. It starts with the spreadsheet's data, row for row.

## How it's built

- `index.html` is the whole app: plain HTML, CSS, and JavaScript, with no build step.
- `api/` holds Vercel functions that read and write the shared log in Supabase and handle accounts. The browser never talks to Supabase directly.
- `supabase/schema.sql` creates the tables and loads the spreadsheet's data.
- `brand/` holds the logo files from the design system.
- `networking_kpi_prototype_v1.html` redirects old links to the app.
- `vercel.json` runs `/api/keepalive` once a day. Supabase pauses free projects after about a week without activity, and the group meets every two weeks. The ping returns no data, so it skips the group passcode. If you set `CRON_SECRET` in Vercel, only Vercel's cron can call it.

## Accounts

Everyone signs in with an email and password (Supabase Auth). Every screen requires signing in.

- **Joining:** select **Create account**, enter the group passcode, then pick your name from the roster (to keep your history) or add yourself as new, and set your public name and annual goal.
- **Members** can log, edit, and delete activity for anyone, like the spreadsheet, and change their own name, goal, and password under **My Profile**. Renaming yourself updates your past entries.
- **Forgot your password?** on the sign-in screen emails a reset link and code, once reset emails are set up (below). Resetting signs the account out on its other devices. Until then, an admin sets a temporary password.
- **Admins** can also change the Points Key, the Closed Business settings, and the roster (names, goals, roles), set a temporary password for someone who forgot theirs, and remove an account. A removed account's entries stay, and its roster name becomes free to claim again.
- **Who's an admin:** anyone whose email is in `ORGANIZER_EMAILS`, plus anyone an admin sets to **Admin** under **Admin > Members**. If `ORGANIZER_EMAILS` is empty and nobody has been made an admin, the first person to join becomes one. (The code and that setting still call the role "organizer"; only the name on screen changed.)

Accounts are created by the `/api/auth` function with the server key, already confirmed, because Supabase's built-in email only reaches your own Supabase team. Password reset emails need an email service connected to Supabase, so they're off until you set one up. Linking an account to the roster always requires the group passcode, so an account created any other way can't see anything.

If the database isn't reachable, the app still works, but entries are saved only in that person's browser, and a banner says so. Once the database is connected, the app offers to add those entries to the shared log.

## Design

The look follows **The Network Effect design system** (the brand's design system artifact and its "brand system for AI assistants" file):

- **Colors:** only the brand tokens, defined once on `:root` in `index.html`. The page follows the device's light or dark setting until someone uses the theme button in the header (moon or sun icon), which switches between the brand's light and dark tokens and is remembered in that browser. There are no gradients.
- **Type:** Inter for body text. Headlines, eyebrows, and the tagline use the display stack (`DK Kaikoura`, then Josefin Sans), set in capitals and never below 20px. DK Kaikoura itself isn't loaded yet: its license may allow personal use only. Once the license is confirmed for a public website, add `DK_Kaikoura.otf` (it's in the design system) with an `@font-face` rule.
- **Signature details:** the solid offset shadow appears on at most two elements per screen. Headline text takes a 2px shadow in `#ffb0e0` in light mode (a group choice that isn't in the brand palette; it's the `--display-shadow` token) and the brand's black offset shadow in dark mode. The tagline is always written "Connect ~ Contribute ~ Grow", with each word in its color.
- **Logo:** `brand/Offset.png` and `brand/Overlaid.png` are the design system's files, unaltered. The logo appears above the sign-in screens and in the footer: `Offset.png` on white in light mode, `Overlaid.png` in dark mode (where Offset isn't allowed), at least 240px and 160px wide, with 48px of clear space. The compact header can't give it that clear space, so it shows the group's name as plain text. Never draw, trace, or retype the logo.
- **Copy:** sentence case for headings and buttons, second person, and no em dashes.

The layout never scrolls sideways, from a 360px phone up. **Points key**, **Members**, and **Read me** sit under an **Admin** dropdown that only admins see; members who reach those pages some other way are sent to the dashboard. Below 900px wide, the section tabs collapse into a **Menu** button, where **Admin** expands in place. Tables turn each row into a stacked card on narrow screens: the leaderboard below 1000px, the KPI log and the organizer's Members table below 860px, and the smaller tables below 600px. The KPI log shows each person's role and points together, so it fits five columns on a laptop, and the Points key is a list of cards instead of a nine-column table.

## Set up the shared database

1. In Supabase, open the project that's connected to Vercel, go to **SQL Editor**, paste the contents of `supabase/schema.sql`, and select **Run**. Running it again is safe: it never overwrites or duplicates existing data.
2. In Vercel (**Settings > Environment Variables**), add:
   - `GROUP_PASSCODE` (required for sign-ups): the code people enter to create an account. Without it, sign-ups are closed.
   - `ORGANIZER_EMAILS` (optional): comma-separated emails of admins, for example `you@example.com`. Leave it empty and the first person to join becomes the admin.
3. Redeploy in Vercel so the functions pick up the new environment variables.
4. Optional: in Supabase, under **Authentication > Sign In / Providers**, turn off **Allow new users to sign up**. The app creates accounts with the server key, so this doesn't affect it, and it stops anyone from creating accounts directly against Supabase (those accounts couldn't see anything without the passcode anyway).

## Turn on password reset emails (optional)

Supabase's built-in email only reaches members of your Supabase team, so connect an email service first. These steps use [Resend](https://resend.com), which is free for this volume.

1. **Create a Resend account and add your domain.** In Resend, add `networkeffectsac.com`. Resend lists a few DNS records (MX and TXT). Vercel manages this domain's DNS, so add them in Vercel under **Domains > networkeffectsac.com > DNS Records**, then wait for Resend to show the domain as verified.
2. **Create a Resend API key** with sending access.
3. **Connect Resend to Supabase.** In Supabase, go to **Authentication > Emails > SMTP Settings**, turn on custom SMTP, and enter:
   - Sender email: an address on your domain, such as `kudos@networkeffectsac.com`
   - Sender name: `Network Effect Kudos Tracker`
   - Host `smtp.resend.com`, port `465`, username `resend`, password: the API key
4. **Tell Supabase where the app lives.** Under **Authentication > URL Configuration**, set **Site URL** to the address members use, such as `https://kudostracker.vercel.app`. Under **Redirect URLs**, add `https://kudostracker.vercel.app/**` and `https://kudos.networkeffectsac.com/**`. The reset link returns people to whichever address they used.
5. **Optional: add a typed code.** Under **Authentication > Emails > Templates > Reset password**, add a line such as `Or enter this code: {{ .Token }}`. That helps people who read email on a different device from the one they're signing in on.
6. **In Vercel**, add the environment variable `EMAIL_PASSWORD_RESET` with the value `on`, then redeploy.

The reset email always gets the same response, whether or not an account uses that address, so nobody can use it to find out who's a member. Supabase limits how many emails it sends per hour; the default is plenty for a group this size.

The functions read `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`, which the Vercel Supabase integration adds. They also accept `NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_SECRET_KEY`.

## Scoring

Scoring matches the spreadsheet:

- Each activity type has points and a role label for Person 1, 2, and 3 (**Points Key**).
- **Closed Business:** Closer points = ROUND((100 ÷ their Annual Goal) × Job Size Multiplier, 2). Referrer bonus = ROUND(Closer points × Referrer Bonus %, 2). A blank goal counts as 100, and a blank job size counts as 1x.
- **Leaderboard** columns and the four badges use the same rules as the spreadsheet's formulas. Months and quarters follow the viewer's local calendar.

## Differences from the spreadsheet

- When people tie for a badge, the badge lists all of them. The spreadsheet shows only the first one.
- Renaming a member or activity type also updates past KPI Log entries.
- An entry can't list the same person twice.
- Entries saved from the app's form use the Points Key's role labels. Four imported rows keep labels that were typed over the formula in the spreadsheet, so they display exactly as they did there until someone edits them.
