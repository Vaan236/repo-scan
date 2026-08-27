# Repo-Scan 📊

A single-file, client-side dashboard that pulls live public data from the GitHub REST API to render a developer activity snapshot—including total stars, top languages, most-starred repositories, and a 30-day commit pulse.

## Features
* **Zero Build Step:** Built with vanilla HTML, CSS, and JavaScript—runs directly in the browser.
* **Live API Integration:** Fetches user profiles, public repositories, and event streams on the fly using native JavaScript `fetch`.
* **Activity Metrics:** Automatically calculates star/fork counts, weights language usage, and buckets public events into a activity grid.

## How to Run
1. Clone this repository or download `index.html`.
2. Open `index.html` directly in any web browser.
*(Optional: Run `python3 -m http.server 8000` and visit `http://localhost:8000`)*

## How It Works
1. Hits three unauthenticated GitHub REST endpoints per query:
   * `/users/:login`
   * `/users/:login/repos`
   * `/users/:login/events/public`
2. Aggregates metrics client-side to dynamically render UI components and activity grids.

## Production Considerations & Future Improvements
Unauthenticated GitHub API requests are rate-limited to 60 requests/hour per IP. For a production deployment, I would proxy requests through a serverless backend (e.g., Supabase, Vercel Functions, or Node.js) with an authenticated token and implement response caching to prevent hitting rate limits.