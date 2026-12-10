# Baby Log

A shared newborn tracker for feeds, diapers, sleep and appointments. It installs on a phone's home screen like a native app, and two parents can log to the same family log in real time.

I built it during my maternity leave because I needed it myself. It's a small product case study as much as a code project: one real user, a real constraint (tired parents, one hand free, often no signal), and a few deliberate tradeoffs.

**Live app:** [babymoni.netlify.app](https://babymoni.netlify.app) (create a free account to try it)

## Screenshots
<p>
  <img src="screenshots/1-home.jpg" alt="Home screen with time since last feed, today's totals and quick-log buttons" width="200">
  <img src="screenshots/4-insights.jpg" alt="Insights tab with baby age, what to expect next month, and weekly averages" width="200">
  <img src="screenshots/2-appointments.jpg" alt="Appointments tab with upcoming and past visits for baby and parent" width="200">
  <img src="screenshots/6-log-list.jpg" alt="Log list with a sentence for each entry" width="200">
  <img src="screenshots/7-reports-day.jpg" alt="Reports tab, day view with a 24-hour timeline" width="200">
  <img src="screenshots/8-reports-week.jpg" alt="Reports tab, week at a glance" width="200">
  <img src="screenshots/9-insights-charts.jpg" alt="Insights charts with quick stats and average lines" width="200">
  <img src="screenshots/10-chart-drilldown.jpg" alt="Tapping a bar shows that day with stats and entries" width="200">
  <img src="screenshots/5-growth.jpg" alt="Growth card with weight and length trend" width="200">
  <img src="screenshots/3-more-activities.jpg" alt="More activities: solids, medication, temperature, tummy time and more" width="200">
</p>

*Screenshots use sample data.*

## The problem
In the first weeks, both parents need to answer the same questions at 3 a.m.: *When was the last feed? Which side? Did anyone change a diaper? When is the next check-up?* Texting each other or using a notes app breaks down fast, and many tracker apps are ad-heavy, locked behind subscriptions, or can't be shared easily.

## What it does
- **One-tap logging:** a diaper is one tap to pick the type and it saves instantly; sleep is tap to start, tap to stop (hold to log a past sleep); every save shows an **Undo**
- **Feeds** (left, right, bottle with amount), with the app suggesting which breast is next
- **More activities:** solids, medication (with a "next dose in…" countdown on the home screen), temperature (°F/°C, fever flag), tummy time, bath, pumping and notes
- **Timers** for breast feeds, sleep and tummy time, with manual entry as a fallback
- **"Time since last feed"** as the largest thing on the screen, with your usual feeding gap, last diaper, awake/asleep time and who logged it
- **Calendar reminders:** one tap adds a "feed?" or "next dose" alert to the phone's calendar, which rings even when the app is closed
- **Partner invite card** and a live/offline indicator so both parents trust what they see
- **Appointments** for baby and parent, with notes, mark-as-done, and "Add to calendar" (with a reminder)
- **Growth tracking:** log weight, length and head size at check-ups; Insights shows the latest values, change since last time, average weekly gain and a trend chart (your own measurements, no made-up percentiles)
- **Age and what to expect:** set a birth date and the home screen shows age in weeks and months; Insights adds a "what to expect next month" card of typical milestones, with a not-medical-advice note
- **Tappable charts:** each Insights chart shows quick stats (average, best day, total) and a dashed average line; tap a bar to see that day's stats and entries, and tap an entry to edit it
- **Insights:** 7-day and 30-day views with a plain-English summary ("about 8 feeds a day, roughly every 3 hours"), averages, and charts for feeds, sleep, diapers and feeds by time of day, so patterns are visible without scrolling the log
- **Shared family log:** each parent has their own login; one creates the family and shares an 8-character invite code, and everyone who joins sees the same data, live
- **Join a different family:** if someone ends up in the wrong family log, they can switch with a code from Settings and optionally bring their existing entries along
- **Reports tab:** switch between Day (24-hour timeline), Week (every day at a glance), List (full history by day) and Summary (totals and daily averages)
- **Readable log:** each entry is a plain sentence ("Baby had a 4.1 oz bottle") with a time range, grouped by day
- **Less scrolling:** quick-log buttons sit in one row near the top, each showing how long ago it last happened ("Feed 59m ago"); the log shows just today, with "Show earlier" for older days
- **A calm, app-like design:** bottom tab bar, a hero card with the time since last feed, icon tiles for quick logging, light and dark modes
- **Baby photo** on the home screen
- **Works offline** and syncs when the connection returns
- **Export:** CSV and JSON backup

## Product decisions
| Decision | Why |
|---|---|
| Installable web app (PWA), not a native app | Works on iPhone and Android, no App Store fees or review, updates ship instantly |
| Shared family log with invite code, not separate accounts | The real job is co-parenting; separate accounts would defeat it |
| Invite code instead of email invitations | Faster to share by text, no email infrastructure to build |
| Offline-first | Night feeds happen in bad Wi-Fi corners; logging must never fail |
| Local-only mode when no backend is configured | Anyone can try it with zero setup; the cloud features are opt-in |
| Big tap targets, minimal typing | Designed for one-handed use while holding a baby |
| Data export | Parents own their data and can leave at any time |

## What I learned from using it
- **A flow I thought was clear wasn't.** When my husband first signed in, he tapped "Create family log" instead of entering my invite code, so we each had our own empty log and couldn't see each other's entries. The first-run screen put the two choices side by side with equal weight. I added a "Join a different family" option (with an option to carry entries over) so a wrong tap is recoverable. The follow-up I'd test next is making the choice clearer on the first screen.
- **Updates need a plan, not just a deploy.** An early cache setting meant installed copies kept showing the old version. I switched the app to fetch fresh files first and fall back to the cache only when offline.
- **Scope grew from real asks:** appointments, shared logins and the baby photo each came from a need I hit while using it, not from a feature list.

## Tech
- Plain HTML, CSS and JavaScript (no framework or build step)
- Firebase Authentication (email and password) and Cloud Firestore for accounts and shared data
- Firestore security rules so only family members can read or write a family's data (`firestore.rules`)
- Service worker for offline use and installability

## Try it
**Single phone, no setup:** open `index.html` through any static server (for example `python3 -m http.server`) and use it as-is.

**With logins and sharing:** follow [`FIREBASE_SETUP.md`](FIREBASE_SETUP.md), paste your Firebase config into `firebase-config.js`, and host the folder anywhere that serves static files (Netlify, GitHub Pages, etc.).

## Privacy
Data is stored in the Firebase project of whoever deploys the app. With the included rules, only signed-in members of a family can read that family's data, and invite codes can only be looked up by exact match.

## What I'd do next
- Percentile curves on the growth chart (needs the official WHO tables, verified)
- Vaccination schedule with reminders
- Pattern insights (average gap between feeds, longest sleep stretch)
- True push notifications (needs a small server, so a paid Firebase plan); calendar reminders cover this for now
- Remove-member controls and a clearer first-run choice between "create" and "join"
- Shared running timers across both phones

## How it was built
I designed the product and made the decisions above, and built it with Claude Code as my pair-programmer. Setting up Firebase, writing the security rules and deploying were part of the work too.
