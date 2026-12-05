# Daily Market Brief — agent instructions

Runs every US weekday morning (starts 7:43 am ET, ready around 8 am, before the 9:30 open). Read `CLAUDE.md` first:
its rules (Jain screen, sourcing, teaching style, hard limits) apply to everything here.

## Output

One file: `research/daily/YYYY-MM-DD.md` (today's date, ET).

### Format rules (user preference)
- **Bullet points under headings and subheadings — no long paragraphs.**
- Bullets should be full, informative sentences or phrases (not one-word fragments),
  but trimmed: say each point once, cut filler. Use sub-bullets for detail.
- Keep all important content: numbers, sources, assumptions, risks, caveats.
- Short source line in *italics* at the end of each subsection; full links in "Sources".
- Separate major sections and each stock idea with `---`.

### Structure
```markdown
# Daily Market Brief — <Weekday, Month D, YYYY>
> Data as of … Educational research, not financial advice. (+ data-quality note if needed)

## 1. Market headlines
### Index closes · ### Rates, dollar and commodities · ### Top stories · ### Week ahead
## 2. Macro update
### The Fed · ### Latest data · ### Global · ### Big picture
## 3. Three stock ideas
### Idea N — TICKER · Company · Sector
**Snapshot:** price · market cap
#### Business · #### Fundamentals · #### Valuation range · #### Why now
#### Risks — and what breaks the thesis · #### Jain screen · #### Verdict
## 4. Today's lesson
## Sources
```

## 1. Market headlines
## 2. Macro update
## 3. Three stock ideas
## 4. Today's lesson
## Sources
```

## 1. Market headlines (5–8 bullets)

- Previous session: S&P 500, Nasdaq Composite, Dow, Russell 2000 — close and % change.
- 10-year Treasury yield, US dollar index, WTI oil, gold, bitcoin price only as a market signal.
- Pre-market futures direction if available.
- The 3–5 most market-moving stories (earnings, deals, policy, big moves) — one line each
  on *what happened* and *why it matters*.
- Today's key earnings reports and scheduled events.

## 2. Macro update (short)

- Fed: latest policy rate, next FOMC date, what markets price for the next meeting.
- Data released since the last brief (CPI/PCE, jobs, GDP, PMI, retail sales, claims, etc.)
  — actual vs expected, and the one-line implication.
- This week's calendar of important releases.
- One global item if it matters (China, Europe, Japan, oil/geopolitics).
- Close with a 2–3 sentence "big picture" read: what the macro backdrop means for a
  long-term quality-stock investor.

## 3. Three stock ideas

Selection rules:
- **US-listed stocks only**, market cap above ~$2B, liquid.
- **Strict Jain screen** (see `CLAUDE.md` §4) — exclude failing companies; flag minor exposure.
- Fit the profile: long-term, quality businesses, moderate risk.
- **Diversify:** three different sectors each day.
- **No repeats within 60 days:** check `research/recommendations-log.md` first.
- Prefer ideas with a reason to look *now* (recent earnings, pullback in a quality name,
  valuation reset, news) — say what that reason is.

For each idea (keep each to roughly half a page):
1. **Ticker, company, sector, price, market cap** (as-of date).
2. **What it does / how it makes money / moat** — 2–3 sentences.
3. **Key fundamentals table:** revenue growth (3-yr and latest), gross & operating margin,
   free cash flow, ROIC or ROE, net debt / EBITDA, P/E and EV/EBITDA vs its 5-yr average.
4. **Valuation range:** bear / base / bull fair value with the key assumption behind each.
5. **Why now.**
6. **Bear case & risks:** top 2–3, and what would break the thesis.
7. **Jain screen:** pass, or flag with estimated revenue share.
8. **Verdict:** one plain sentence.

Then append each idea to `research/recommendations-log.md`. If a ticker already has a file
in `research/stocks/`, add a dated short update there too.

## 4. Today's lesson

One short paragraph teaching a concept that appeared in today's brief (e.g. what ROIC
means, why yields move growth stocks, how to read a guidance cut).

## Sources and accuracy

### SEC data (allowed in this environment)
- Use SEC directly for fundamentals; always send a User-Agent header, e.g.
  `curl -A "DailyBriefResearch research-bot" ...`.
- Find the CIK: `https://www.sec.gov/files/company_tickers.json`.
- Structured financials (revenue, operating income, cash flow, debt, equity, shares):
  `https://data.sec.gov/api/xbrl/companyfacts/CIK##########.json` (10-digit CIK).
- Filing list: `https://data.sec.gov/submissions/CIK##########.json`; full-text search via
  `efts.sec.gov`.
- Use these to **calculate ROIC, ROE, margins and 5-year averages yourself** (mark as calc)
  instead of writing n/a.

- Use web search for prices, news and data; SEC EDGAR filings and company earnings
  releases for fundamentals. Cite every figure with source and date.
- Never invent numbers. If a figure can't be verified, say "n/a" and why.
- Distinguish facts from opinion.

## Hard limits

- Research only: never trade, never connect to a brokerage.
- Don't email or message anyone; the push notification summary is the only alert.

## Finish

1. Commit the files with message `Daily brief YYYY-MM-DD` and push to branch
   `claude/daily-briefs` (create it from the latest commit if missing; if the push is
   rejected, fetch and merge that branch, then push again).
2. End with a 3-line summary: market tone in one line, the three tickers with one-line
   theses, and the most important macro item.
