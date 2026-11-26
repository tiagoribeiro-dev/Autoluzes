# Autoluzes — Community Road-Safety App

Drivers rarely know when one of their car lights is out. **Autoluzes** lets anyone report a broken light on another car by its licence plate, and the owner gets an instant, friendly alert — no fines, just neighbours looking out for each other.

## Features

- **Report a broken light** — enter the licence plate, choose the light and optionally add a photo.
- **AI photo analysis** — Google Gemini checks the uploaded photo to identify which light is out.
- **Instant email alerts** — vehicle owners are notified as soon as a report arrives (Resend).
- **Vehicles & reports** — register your cars, see reports sent and received, and acknowledge fixes.
- **Accounts** — sign-up with email verification and password reset (NextAuth).
- **Anonymous reporting** and a **bilingual** Portuguese / English interface (next-intl).

## Tech stack

Next.js 16 · React 19 · TypeScript · MongoDB + Mongoose · NextAuth · Google Gemini API · Resend · next-intl · Zod · Tailwind CSS

## Getting started

```bash
git clone https://github.com/Kayo04/Autoluzes.git
cd Autoluzes
npm install
```

Create a `.env.local` file:

```env
MONGODB_URI=
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=
GEMINI_API_KEY=
RESEND_API_KEY=
```

```bash
npm run dev   # http://localhost:3000
```

## Author

**Tiago Ribeiro** — [LinkedIn](https://www.linkedin.com/in/tiago-dos-santos-ribeiro-4b8572200/) · [GitHub](https://github.com/Kayo04)
