# Ajay Pandey — Personal Profile & Portfolio Card

A minimalist, responsive, monochrome (black, white, and grey) single-page personal profile and portfolio webpage built with pure HTML, CSS, and vanilla JavaScript. Includes a persistent light/dark mode toggle, expandable resume sections, one-click contact actions, print-friendly styling, and an embedded AI profile assistant powered by the Gemini API via a secure Cloudflare Worker proxy.

**Live Site:** `https://ajay-profile-chat.ajaypandey91700.workers.dev/`  
*(Update this URL if deploying to a different repository name.)*

---

## Features

- **Minimalist Monochrome Design:** Clean editorial black, white, and slate-grey aesthetic with crisp hairline borders and responsive layout across desktop and mobile.
- **Light / Dark Mode Toggle:** Smooth theme switching with preference saved in `localStorage` (defaults to dark mode).
- **Highlighted Core Skills:** Prominently showcases top three technical pillars:
  - `C# & ASP.NET Core`
  - `Python & Agentic AI`
  - `React.js & SQL Server`
- **Expandable Resume Sections:** Collapsible `<details>` panels keeping the page clean while providing full details on Experience, Key Projects, Technical Toolkit, Education, and Certifications.
- **One-Click Copy Email:** Copies `pandeyajaysdr@gmail.com` to the clipboard with a monochrome toast notification.
- **Print / Save Summary:** Clean `@media print` CSS formats the page into a sharp black-and-white printable resume summary (hiding buttons, chat widgets, and interactive chrome).
- **AI Profile Assistant (Bottom-Right Floating Widget):**
  - Strictly scoped via `systemInstruction` to answer **only** questions about Ajay Pandey's profile and resume content shown on this page.
  - Politely declines unrelated questions (general knowledge, math, weather, coding help, etc.).
  - Automatic model fallback (`gemini-helium` → `gemini-2.5-flash`) on HTTP `503` (high demand) or `429` (rate limit) responses.

---

## Security Architecture (Cloudflare Worker Proxy)

Static sites hosted on GitHub Pages expose all frontend HTML/JavaScript to visitors. **GitHub Secrets cannot hide an API key in client-side code.**

To keep the Gemini API key completely hidden while hosting on GitHub Pages, this project separates the frontend and API call:

```text
Visitor Browser (GitHub Pages)
        │  POST { question }
        ▼
Cloudflare Worker Proxy (holds GEMINI_API_KEY as an encrypted secret)
        │  POST with x-goog-api-key + locked systemInstruction
        ▼
Google Gemini API (gemini-helium → fallback: gemini-2.5-flash)
