# Bhav — Design Brief & Iterations
How we got from the brief to the final direction

---

## 1. Naming — four options considered

| Name | Why it was on the table | Why it moved / didn't |
|---|---|---|
| **Stonks** | Instantly recognisable meme word, zero explanation needed | Rejected — it's a global internet meme, not an Indian one; borrows humour instead of building identity, and every fintech-adjacent product has already reached for it |
| **Tijori** (Hindi: treasure chest) | Warm, indigenous, evokes savings/value | Rejected — leans nostalgic/traditional; the brief wants energetic and gamified, not heirloom |
| **Nivesh Ninja** (Hindi: "investment ninja") | Playful, alliterative-ish | Rejected — reads as a name an adult marketer thinks Gen-Z will like, rather than a word Gen-Z actually says. Cringe risk is high |
| **Bhav** ✅ | Real Hindi/Hinglish slang teens already use for "price" or "the vibe of something" ("kya bhav hai?") | Chosen — authentic without explanation, short enough for a wordmark and an app icon, and it doubles as both a finance term (price) and a slang term (vibe), which mirrors the product's whole pitch: market literacy that feels like your world, not a textbook |

## 2. Visual direction — what we tried before landing on the final palette

**First pass — cream background, terracotta accent, serif display type.**
This is the default a lot of AI-assisted design tools reach for right now, and it was worth ruling out explicitly: it reads as warm and editorial, which is wrong for a trading app aimed at teens — it looks like a lifestyle blog, not a market simulator. Rejected.

**Second pass — pure black background, single acid-green accent, all-caps mono type.**
This leaned into a "hacker terminal" trading aesthetic. It tested well for "looks serious" but poorly for "looks fun" — and fun/game-like is a non-negotiable from the brief. Also risked looking like a crypto-scam landing page, which is the opposite of the trust we need with parents. Rejected.

**Final direction — deep ink-navy (not pure black), with three functional accents.**
- Signal green for gains, warm gold for XP/rewards, coral for losses (used sparingly, never as a "scary" dominant colour)
- Display type: a bold geometric sans (Space Grotesk) for headlines — playful without being cartoonish
- Body type: Inter, for readability at small sizes on a phone
- A monospace face (JetBrains Mono) reserved specifically for prices, XP counts, and chip balances — this is the one deliberate typographic "risk": using a real trading-terminal typographic cue gives the numbers authority, while everything else around them stays soft and game-like

**Signature element:** a scrolling ticker-tape strip at the top of every screen, styled like a real NSE price ticker but carrying gamified content — XP earned, badges unlocked, friends overtaking you — instead of only stock prices. It's the one visual idea unique to Bhav: the metaphor of "your progress is a stock" made literal, rather than decorative.

## 3. Structural iteration — home screen

- **v1 idea:** a settings-style vertical list of lesson modules (like a course syllabus). Rejected in review — it read as homework, which is precisely the tone the brief says to avoid.
- **Final:** a vertical "game path" of six level nodes, current level highlighted, locked levels visibly dimmed. Progress is something you *see* on load, not something you have to infer from a percentage bar.

## 4. Gamification currency — one active debate

We considered letting Chips (virtual currency) be purchasable with real money, the way many freemium games sell in-game currency. We ruled this out (see product document, section 6) — the moment practice trading power can be bought, the simulator stops teaching risk-awareness and starts teaching "money solves the discomfort of not knowing." Chips stay earned-only.

## 5. What we'd iterate on next with more time

- Test whether the ticker-tape signature element is genuinely legible/likeable to a 14-year-old, or whether it reads as visual noise — this is a real assumption, not a validated one (see `Bhav_User_Research.md`)
- A/B the "Real Deal" unlock copy with actual parents — "review his trades" is our best guess at language that feels protective rather than alarming, but it's untested
