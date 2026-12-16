<div align="center">

# Delay Repay Bot

**UK rail passengers are owed money for late trains but rarely claim it. Paste an e-ticket email; get a finished claim in one tap.**

`TypeScript` · `React 19` · `Tailwind v4` · `Replit`

</div>

> Built at the **Corgi Cafe hackathon** (London, Nov 2026), theme: *save time*.

## The problem

Any UK train that's 15+ minutes late earns Delay Repay compensation, but claiming means finding the ticket, checking the delay, working out the refund band and filling in a form within 28 days. So most people don't.

## What it does

1. **Paste an e-ticket email**: operator, route, times, price and booking reference are extracted (regex first, with an optional LLM fallback)
2. **Check each journey**: the delay is matched against the timetable and the Delay Repay bands applied (15–29 min → 25%, 30–59 → 50%, 60+ → full single, 120+ → full return)
3. **See what you're owed**: one banner with the month's total
4. **One tap, one claim**: a ready-to-submit claim with booking ref, times, delay, amount and the 28-day deadline

Refund bands and claim drafting are **pure functions** shared by every screen, so the numbers on the banner and in the claim can't disagree.

## My part (Naman)

Most of the app's commits are mine:

- Ticket input with **regex parsing**, mock rail delays and refund bands
- The **ticket wallet** with persistence, and claim drafting, replacing external form links with downloadable claim drafts
- The **auto-filled managed claim simulation** with masked payout cards, and one-click demo passenger setup
- The final **white, minimal passenger UI** with clear steps, and fixes for routing and redirect loops on deploy

**Mocked for the demo:** delay data comes from a mock timetable, not a live rail API, and claims are drafted, not submitted.

## Run it

```bash
npm install
npm run dev     # http://localhost:5000, app at /app/
```

## Team

[Sanjiv Karthikeyan](https://github.com/CriticalRegion) · **Naman Tiwari**

Forked from [CriticalRegion/corgi-cafe-ui](https://github.com/CriticalRegion/corgi-cafe-ui), which also contains the team's shared UI registry.
