# FX-Clock

A real-time forex market clock: shows which major FX sessions are open across time zones, with a market calendar, position calculator, beginner's guide and optional ambient music.

**Stack:** React + TypeScript, Vite, Tailwind CSS, moment-timezone.

## Run locally
```bash
npm install
cp .env.example .env   # fill in the calendar API credentials
npm run dev
```

## Notes
- The calendar page reads events from a separate backend (Python scraper of Investing.com served by an Express server) - see the author's profile for that repo.
- `music/` holds ~45 MB of mp3 files bundled with the app. Consider moving them to a CDN/object storage to keep the repo light.
- `.env` was previously committed; credentials in git history should be treated as exposed and rotated.

Follow: [@c9hariom](https://github.com/c9hariom)
