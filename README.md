# CampusFind Detective

**CampusFind Detective** is a campus lost-and-found reporting and discovery prototype. It helps students post lost or found items, browse reports, and search/filter listings.

## Live demo

https://campusfind-detective-6w9yz4op5-byraganithirumalakumar-8723.vercel.app

## Repository

https://github.com/byraganithirumalakumar-cyber/campusfind-detective

## Features

- Report lost and found items
- Browse item reports
- Search listings
- Filter by Lost / Found
- Responsive web interface (verify on your target devices)

## Technology

- React
- TypeScript
- Vite
- CSS
- Browser localStorage for the current demo persistence

## Run locally

Requirements: Node.js and npm.

```bash
git clone https://github.com/byraganithirumalakumar-cyber/campusfind-detective.git
cd campusfind-detective
npm install
npm run dev
```

For a production build:

```bash
npm run build
```

Vite outputs the production build to `dist/`.

## Data and limitations

**This deployed demo stores reports in browser localStorage.** Data is local to that browser/device and is not synchronized between users or devices. Clearing browser storage can remove the saved reports. It is therefore a demonstration prototype, not yet a shared campus-wide production service.

The current matching concept is keyword/category-based; it should not be described as an AI vision model or as proof of ownership. Human verification is needed before returning an item.

## Security notes

- Never commit real API keys, passwords, or service-role credentials.
- Keep secrets in server-side environment variables, never in client-side `VITE_*` variables.
- `.env` files are excluded by `.gitignore`.

## Deployment

The frontend demo is deployed on **Vercel** from the GitHub repository. Vercel builds with `npm run build` and serves the `dist` directory.

> If an event requires a specific hosting provider (for example, Google Cloud Run), confirm that this Vercel deployment is accepted before submitting.

## Project status

Hackathon prototype / demo. Authentication, cross-device shared storage, moderation, and production-grade ownership verification are not represented as completed features.
