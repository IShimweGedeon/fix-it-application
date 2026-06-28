# FixIt — Home Appliance Repair Guides

A website that helps people diagnose and fix their own home appliances:
search what's broken, get a step-by-step guide, see exactly which tools
you need, and learn what each tool is for in the built-in Tool Glossary.

**Stack:** React (Vite) frontend + Node.js (Express) backend.

## Project structure

```
fixit-site/
├── server/              Node.js + Express API
│   ├── data/
│   │   ├── appliances.js   16 appliance repair guides
│   │   └── tools.js        12-entry tool glossary
│   └── index.js            API routes
├── client/               React (Vite) frontend
│   └── src/
│       ├── components/      SearchBar, GuideCard, Header, SearchResults
│       └── pages/            Home, GuideDetail, Tools
└── package.json          Root script to run both at once
```

## Running it

You'll need [Node.js](https://nodejs.org) (v18+) installed.

```bash
# 1. Install everything (run once)
npm run install:all

# 2. Start both the API and the website together
npm run dev
```

This opens:
- **Website:** http://localhost:5173
- **API:** http://localhost:4000

The frontend dev server proxies `/api/*` requests to the backend automatically,
so you only ever need to open the website URL in your browser.

### Running them separately (optional)

```bash
npm run server   # just the API, on port 4000
npm run client   # just the website, on port 5173
```

## What's inside

- **Search bar** — searches both appliance guides and tools at once. Type an
  appliance name ("fridge"), a nickname ("washer"), or what's wrong ("leaking",
  "won't turn on") and it finds matches live as you type.
- **Repair guides** — each one has a difficulty level, time estimate, exact
  list of tools needed, common issues, and numbered steps you can check off
  as you go.
- **Tool Glossary** — for anyone who doesn't know a hex key from a nut driver.
  Tap any tool to see what it's for and how to use it safely.
- **Safety warnings** — guides that involve real risk (electrical, gas,
  refrigerant) include a clear warning about when to stop and call a
  licensed professional instead.

## Adding more appliances or tools

Everything lives in two plain JavaScript files — no database needed:

- `server/data/appliances.js` — add a new object to the array following the
  existing shape (`id`, `name`, `category`, `blurb`, `difficulty`, `time`,
  `tools`, `commonIssues`, `steps`, `warning`).
- `server/data/tools.js` — same idea, add a new tool object.

The site picks up new entries automatically — no other code changes needed.

## Notes on scope

This starter covers 16 of the most commonly DIY-repairable household
appliances pulled from a broader 100-item appliance list, plus the tools
most often needed for them. It's built so you can keep adding entries to
those two data files to grow the catalog over time. For anything involving
gas lines, refrigerant, or high-voltage components, guides intentionally
stop short of step-by-step instructions and point to a licensed professional
instead — that's a safety choice, not a gap to fill in later.
# fix-it-application
