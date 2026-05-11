# SubTrack

SubTrack is a modern stateless subscription tracker built with Next.js, React, and Tailwind CSS.

**Tagline:** Know exactly where your money goes every month.

## Problem Statement

Many users pay for recurring services such as OTT platforms, productivity tools, cloud storage, gym plans, phone bills, and education apps. These small monthly payments can become difficult to track. SubTrack helps users see their monthly spend, upcoming renewals, active services, and paused subscriptions in one clean dashboard.

## Features

- Add a subscription with service name, monthly price, category, billing date, and status.
- Delete subscriptions.
- Pause and resume subscriptions.
- Filter subscriptions by All, Active, Paused, and Due Soon.
- Dashboard summary cards for:
  - Total Monthly Spend
  - Active Subscriptions
  - Due This Week
  - Paused Subscriptions
- Subscription cards with category badges, renewal date, days until renewal, and clear action buttons.
- Category-wise visual spend breakdown.
- Load Demo Data button.
- Clear All button.
- Friendly validation messages.
- Success toast after adding or loading subscriptions.
- Responsive premium SaaS-style interface.
- Indian-user friendly rupee formatting.

## Tech Stack

- Next.js
- React
- Tailwind CSS
- lucide-react icons

## Stateless Behavior

SubTrack is fully stateless. It does not use a database, backend persistence, localStorage, sessionStorage, cookies, or IndexedDB.

All subscription data is stored only in React state using `useState`. This means the app works perfectly while the page is open, but all added subscriptions disappear when the page is refreshed.

## How to Run Locally

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL shown in the terminal, usually:

```bash
http://localhost:3000
```

## How to Deploy on Vercel

1. Push this project to a GitHub repository.
2. Open [Vercel](https://vercel.com).
3. Import the repository.
4. Keep the default Next.js settings.
5. Click Deploy.

No environment variables or database setup are required.
