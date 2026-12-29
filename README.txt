ONYX DEMONLIST — FIVE-TIER WEBSITE

Included:
- index.html: responsive ONYX website with five separate list selectors.
- Each tier has its own ranking table, search, and sorting.
- Submission requirements cover all five difficulties, including Extreme Demon.

Before publishing:
1. Replace https://discord.com/ in index.html with your actual Discord invite URL.
2. Add approved levels in the `levels` array near the bottom of index.html.
   Each entry uses:
   {tier:"Easy Demon",rank:1,name:"Level Name",creator:"Creator",verifier:"Verifier"}
   Valid tier values: Easy Demon, Medium Demon, Hard Demon, Insane Demon, Extreme Demon.
3. Deploy the folder to Vercel, Netlify, or GitHub Pages.

Important limitation:
This is a static front-end website. It does not yet accept uploads, store submissions, authenticate users, or provide a staff dashboard.
The Discord submission process is described on the page, but real automated submissions and publishing need a backend/database or an integration.
