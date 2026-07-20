# Bhav — Design Rationale
Supporting research and data points behind the key decisions in the product document

---

## 1. The opportunity is bigger than the brief's headline stat suggests

The brief cites <1% direct participation as the problem. Recent data shows that gap is already closing fast among young Indians — which is an argument *for* building this now, not against it:

- NSE data puts nearly 69% of India's investor base under age 40 as of June 2025 — a generational shift already underway.
- A 2025 World Economic Forum report found 41% of Gen Z respondents started learning about investing in early adulthood or university, roughly double the 16% of Baby Boomers who did the same at a comparable age — younger cohorts are starting to engage earlier than any prior generation.
- The same WEF analysis notes over 120 million people in India entered capital markets for the first time between 2019 and 2023, driven partly by tech-enabled guidance — exactly the lever a learning-first product pulls.

**Implication for Bhav:** we're not creating demand from nothing — we're catching a cohort that's already curious, earlier in their journey (13–19 instead of 18–25), before habits and platforms are locked in.

## 2. The fear is specific, not general

Multiple 2025–26 industry analyses converge on the same nuance: young Indian investors aren't risk-averse in the way older generations were — they're *information-averse-turned-anxious*. One analysis put it as young investors having high confidence paired with limited foundational understanding — a confidence-knowledge gap, not a confidence deficit.

**Implication for Bhav:** the product shouldn't over-index on reassurance ("investing is safe!") — it should over-index on foundational literacy delivered fast enough that confidence and competence grow together. This is why every phase pairs a concept with an immediate, low-stakes practice rep rather than a wall of theory.

## 3. When young investors do commit, they default to low-drama instruments

Data from PhonePe's Share.Market platform (Aug 2024–Jul 2025) found 92% of its 18–30 investors used SIPs, with roughly ₹1,000 as the average monthly amount, and 84% of Gen Z investors in a separate 2023 YouGov survey favoured equity mutual funds over direct stock-picking.

**Implication for Bhav:** the "Real Deal" phase should default new real-money users toward SIPs and small recurring amounts, not single lump-sum stock bets — this matches both regulatory reality (minor accounts can't do direct speculative buying anyway) and how young investors already prefer to start.

## 4. Gamified habit loops have a well-documented, measurable effect on retention

This is the strongest evidence base for the "gamification" half of the brief, and it comes from the single most-studied case in the category — Duolingo:

- Streaks are the single highest-leverage mechanic on record: users who hold a 7-day streak are reported to be roughly 3.6x more likely to stay engaged long-term, and Duolingo's push into deeper gamification helped cut monthly churn from about 47% (2020) toward the high-20s% by 2025–26.
- Leaderboards (their "Leagues" feature) and streak mechanics are frequently cited as the specific levers behind sustained daily-active-user growth, rather than content alone.

**Implication for Bhav:** the streak flame, weekly-resetting Trading League, and XP (Bhav Points) aren't decoration — they're the single best-evidenced lever available for solving the "we built good lessons but nobody came back" failure mode that most financial literacy content faces.

## 5. The legal structure of minor investing in India is a design input, not a footnote

SEBI rules (as implemented by depository participants like Zerodha, Groww, and others) establish that a minor's demat account must be opened and operated by a natural or court-appointed guardian; the minor cannot self-direct buy orders, and the account is restricted to non-speculative activity (SIPs, mutual funds, IPO allotments, gifted shares) — no F&O, no intraday, no margin.

**Implication for Bhav:** this isn't a rule we can design around — it's a rule we design *with*. Phase 6 ("Real Deal") is built assuming the guardian is structurally present for anyone under 18, so the product's job is to make that a smooth, earned handoff (via Trust Score) rather than a friction point bolted on late.

## 6. What we didn't have time to verify — and are flagging honestly

- We have not conducted primary user interviews with actual Indian teens (see `Bhav_User_Research.md` for the interview script we'd run and a set of desk-research-based personas built from the sources above, clearly labelled as such).
- Figures above are drawn from industry blogs, platform-published data (PhonePe/Share.Market, NSE), and one WEF report — solid directional evidence, but not a substitute for a formal primary study before a real build.
