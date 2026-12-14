# OAKMUN Check-in

The check-in desk for Oakridge MUN XVI. Delegates show a QR code at the door, a volunteer scans it with a laptop webcam, and the dashboard counts them in. It ran all three days of the conference (24 to 26 July 2026). Nobody had to find a name on a printed list, which was the whole point.

The conference website is a separate repo: [FINAL-OAKMUN](https://github.com/srijai-k/FINAL-OAKMUN).

## What it does

- **Import**: upload the allocation matrix as CSV or Excel, or generate mock delegates to test with.
- **Check-in scanner**: scans delegate QR codes through the webcam. If a code won't scan, staff can search by name instead.
- **Dashboard**: live totals, progress per committee, recent check-ins, search and filters. An admin can undo a check-in made by mistake.
- **Attendance**: check-ins are tracked per day, with roll-call attendance per committee and day-by-day downloads.
- **Liability forms**: staff can photograph a delegate's signed form at the desk and attach it to their record.
- **QR lookups**: shows how many delegates have looked up their QR code before arriving.
- **Staff logins**: separate passwords for the scan desk, the help desk and the admin.

## Run it

Built with Next.js 14, Tailwind and Supabase.

```
npm install
npm run dev
```

It needs these environment variables:

| Variable | What it is |
|---|---|
| `SUPABASE_URL` | Your Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side key, never sent to the browser |
| `SUPER_ADMIN_PASSWORD` | Admin login |
| `OC_SCAN_DESK_PASSWORD` | Scan desk login |
| `OC_HELP_DESK_PASSWORD` | Help desk login |
| `MANUAL_CHECKIN_PASSWORD` | Needed to check someone in by hand |

The database schema isn't included here. If you want to run your own copy, `src/lib/db.ts` shows the tables and columns it expects.
