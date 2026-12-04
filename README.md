# TVS SmartCare

A premium, single-file service and ownership portal for a TVS motorcycle dealership. Customers can browse the lineup, register their vehicle, see when the next service is due, check the estimated cost, view service history and book a slot, all in the browser with no backend.

> **Status:** frontend prototype / demo. Data is stored in the browser's `localStorage`.

## Features

- **Cinematic showroom:** full-screen hero and a swipeable lineup of 7 models (Apache RTR 310, Apache RR 310, Ronin, Raider 125, Ntorq 125, Jupiter 125, iQube).
- **Smart service tracker:** search by registration and mobile number. Shows last service, next due date, days left, due km and estimated cost, with a countdown gauge and service timeline.
- **Service status:** Upcoming, Due soon, Overdue and Completed, based on both date and odometer.
- **Configurable service plan:** edit days/km per service to match the official schedule (demo defaults: 30 days / 750 km, 180 days / 5,000 km, 365 days / 10,000 km).
- **Vehicle registration:** modal form with full validation (mobile, email, registration format, purchase date, odometer).
- **Service history:** timeline of past services, with the option to add new records.
- **Cost estimator:** pick services (general service, oil, air filter, brakes, chain, full inspection) and see an indicative total.
- **Reminders:** configurable reminder window, in-dashboard alerts, and browser notifications only after the user grants permission.
- **Booking:** validated booking form (no Sundays or past dates) with a confirmation screen and booking ID.
- **Responsive:** designed for desktop, tablet and mobile, with reduced-motion support.

## Tech

- HTML5, CSS3, Vanilla JavaScript
- One file: `index.html` (CSS, JS and images are all inlined)
- No frameworks, no build step, no dependencies (Google Fonts are loaded from the CDN, with system fallbacks)

## Run locally

```bash
git clone <your-repo-url>
cd <repo-folder>
# just open the file
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

## Demo login

On first load a demo customer is created automatically:

| Field | Value |
|---|---|
| Registration | `HP38AB1234` |
| Mobile | `9876543210` |
| Vehicle | TVS Apache RTR 160 |

Or click **Use demo customer** in the Track your service section.

## Data storage

Everything is saved under one `localStorage` key, `tvs_smartcare_v1`: customers, service history, bookings, service plan and reminder preferences. Clear site data in your browser to reset the demo.

## Limitations

- No real SMS or WhatsApp reminders. These need a backend and a messaging API.
- Browser notifications only fire while the page is open.
- Service intervals and costs are **demo values**. Use your vehicle's official maintenance schedule and your dealership's actual rates. Final pricing depends on inspection.

## Roadmap

- [ ] Node.js + Express + MongoDB backend
- [ ] WhatsApp Business API / SMS gateway for automatic reminders
- [ ] Scheduled reminders with cron jobs
- [ ] Customer login (OTP)
- [ ] Admin panel for dealership staff

| Capability | This demo | With backend |
|---|---|---|
| Service date calculation | Yes | Yes |
| Estimated amount | Yes | Yes |
| Customer registration | localStorage | Database |
| Service history | localStorage | Database |
| WhatsApp / SMS | No | Messaging API |
| Scheduled reminders | Limited | Cron jobs |

## Disclaimer

This is an independent demo project and is not affiliated with or endorsed by TVS Motor Company. TVS, model names and product images are trademarks and property of their respective owners. Replace the images with your own licensed assets before any commercial use.

## License

MIT (add a `LICENSE` file to your repo)
