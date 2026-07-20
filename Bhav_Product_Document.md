# Bhav — Know your bhav.
### A gamified stock market learning platform for Indian teens
Product Design Document — Intern Assignment

---

## 1. The problem, reframed

Less than 1% of Indians directly invest. The brief names two root causes: **fear of loss** and **lack of awareness**. Most existing solutions (Zerodha Varsity, Groww blogs, YouTube explainers) attack the *awareness* half with content. Almost none attack the *fear* half, because fear isn't solved by information — it's solved by **repeated, low-stakes exposure** before real money is on the line.

So Bhav's core bet: **make the first 50 "trades" a teenager ever makes be fake, fun, and social — so the 51st, with real money, doesn't feel like a leap into the dark.**

## 2. Who we're designing for

Indian teens, 13–19, on Android phones, already fluent in Duolingo streaks, BGMI/Free Fire ranks, Instagram close-friends stories, and cricket fantasy leagues. They don't lack intelligence or curiosity — they lack a low-pressure sandbox and a reason to care before the stakes feel real.

**Key assumption we're designing around:** under SEBI rules, a minor *can* have a demat account in their own name, but it must be opened and operated by a parent/legal guardian, and it's restricted — no self-directed trading, no F&O or intraday, no buying shares directly; a minor's account can hold shares via IPO allotment, gifts, or guardian-directed mutual funds/SIPs, and the guardian is the one who can sell. In practice, this means a teen's "real money" journey is never fully self-serve until 18 — the guardian is structurally in the loop by law, not just by our design choice. Rather than treat this as a blocker, we treat it as the product's real unlock moment: the "graduate to real money" step is designed to *require and reward* pulling a parent in, turning a legal constraint into a growth loop (parents become co-users, not gatekeepers).

## 3. Ideology — three beliefs that shaped every decision

1. **Confidence before capital.** Nobody should risk real rupees before they've made (and survived) dozens of fake mistakes. Loss aversion isn't irrational for a 15-year-old with ₹500 pocket money — the app's job is to make losing *cheap to learn from*.
2. **Learning should feel like leveling up, not like homework.** Every lesson is short enough to finish in a bus queue. Progress is visible as a game board, not a syllabus.
3. **Markets are social.** Teens don't do things alone — they compete, compare, and screenshot. If Bhav isn't shareable, it isn't sticky.

## 4. The learning ecosystem — six phases (the "game levels")

| # | Phase | What they learn | How | Unlocks |
|---|-------|------------------|-----|---------|
| 0 | **Vibe Check** (onboarding) | Nothing yet — this is a personality quiz, not a lesson | 4 tap-quick questions → investor archetype (e.g. "The Curious Bull") | Trader Card + 10,000 starter Chips (virtual currency) |
| 1 | **Rookie** | What is a stock, exchange, index, IPO | 60–90 sec microlessons + slang glossary | Ability to "watch" real stocks (delayed price) |
| 2 | **Chart Whiz** | Reading candlesticks, trends, volume | Swipe-based candlestick matching mini-game | Chart overlays on watchlist |
| 3 | **Portfolio Builder** | Diversification, risk, sectors | Drag-and-drop: build a portfolio, see a risk meter react live | First simulated buy order |
| 4 | **Strategist** | Order types, SIPs, fundamental vs technical basics | Scenario simulations ("market just dropped 5% — what do you do?") | Full simulator vs delayed real market data |
| 5 | **Market Pro** | Reading news, portfolio review, patience under volatility | Weekly Trading League (fantasy-style contest) | Trust Score — a track record based on simulated decisions, not luck |
| 6 | **Real Deal** | Bridging to actual investing | 18+: self-KYC, own account, small starting limits. Under 18: parent links their own demat account, teen's Trust Score becomes a "recommend a trade" feature the parent approves | Real ₹ investing, small guardrails-on limits |

Each phase is a level on a visual game-board home screen (think a mobile game's world map), not a settings-style list — progress should be *seen*, not just tracked.

## 5. Feature list

**Learning core**
- Microlessons (60–90 sec, single concept each)
- In-app slang dictionary ("bull," "bhav," "SIP," "IPO" — explained the way a friend would)
- Mini-games per concept (candlestick match, portfolio drag-drop, risk-meter slider)
- Daily "Market Mood" — one real (15-min delayed, free-tier) market data point turned into a 10-second trivia card
- "Ask the Bull" — in-app doubt-solving chat, kept inside the ecosystem so users never bounce to Google/YouTube mid-lesson

**Gamification**
- Bhav Points (XP) and levels
- Streak flame for daily opens
- Badges (e.g. "Diamond Hands," "Dip Buyer," "First Bhav")
- Trader Card — a visual avatar/stat card that visibly levels up (this doubles as the shareable social object)
- Chips — virtual currency used for all simulated trading, earned through lessons and streaks (never purchasable — see rationale)

**Social**
- Friend leaderboard + national leaderboard
- Weekly Trading League — fantasy-league-style contest using Chips, resets weekly so late joiners aren't permanently behind
- Squad Challenges — school-vs-school or friend-group contests
- Share card — auto-generated portfolio performance card, sized for Instagram/WhatsApp stories
- Refer-a-friend to start a "Trading Crew"

**Bridge to real investing**
- Trust Score built from simulated decision quality (not luck/returns alone)
- Parent-linked account flow for under-18s; self-KYC flow for 18+
- Capped, guardrailed first real trades

## 6. Key design decisions & why

- **Virtual currency (Chips) is earned, never bought.** The moment you can pay real money for fake trading power, the simulator stops teaching risk-awareness and starts teaching "throw money at the problem." Chips stay a learning signal, not a monetisation lever.
- **No leaderboard is unwinnable by a late joiner.** Weekly resets on the Trading League specifically counter the "I joined in week 6, I can never catch the week-1 users" drop-off pattern common in gamified apps.
- **Losses are visible, not hidden.** Many fintech apps for beginners soften downside numbers. Bhav shows red numbers plainly, in the safety of simulation — because the first time someone sees a red number should not be with real money.
- **Parents are a growth loop, not a wall.** Since minors legally need a guardian's account, we design the *ask* to happen after the teen has a Trust Score worth showing off — "I've made 40 good simulated calls, can we link your account so I can try one for real?" is a very different conversation than "can I use your money to gamble."
- **Everything stays in-app.** Glossary, news, doubt-solving, and practice all live inside Bhav so the learning ecosystem is self-contained — every trip outside the app is a chance to lose the user to a forum, a WhatsApp group, or nothing at all.

## 7. Success signals we'd track post-launch

- Day-7 and Day-30 retention (proxy for "did the game-board/streak loop work")
- % of users who complete Phase 3 (Portfolio Builder) — the first real test of whether learning is sticking
- Share-card generation rate (proxy for organic/social growth)
- Conversion from Trust Score milestone → parent-link initiated (the real test of the core hypothesis)
