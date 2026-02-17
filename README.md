# Dlishe x Ink Forge Program Proposal
https://dlishe.com

## Application: Ink Forge Builder Program
**Project:** Dlishe: Recipe/Cooking app with onChain creator reputation
**Applicant:** Naoufal Brahmi:  Solo founder, full stack engineer

**Date:** February 2026

---

## 1. What is Dlishe

Dlishe helps you turn inspiration into real meals.
Whether you’re browsing online, watching food videos, or flipping through a cookbook, Dlishe makes it easy to capture, structure, and revisit what you want to cook.

With Dlishe you can:

• Save recipes from links and online sources
• Scan recipes from cookbooks or handwritten notes
• Organize meals in a clean, distraction free space
• Generate grocery lists based on your recipes
• Track pantry items and ingredients
• Quickly revisit your saved favorites
• Plan your meals for a whole week.

Designed for people who love cooking but prefer clarity and simplicity in the kitchen.



**Current status:**
- Live on iOS TestFlight (Apple App Store review in progress)
- Live on Google Play Store (closed testing)
- 30 active users in first month
- 130+ recipes created
- Full backend deployed (Go, PostgreSQL, Redis)
- Subscription model live via RevenueCat (free / pro tiers)

**Stack:** React Native (Expo) + Go backend + PostgreSQL + Redis + Gemini AI

Dlishe is not a concept, it's a shipped product with real users cooking real food.

---

## 2. The Problem

Creator economies are broken. Recognition is based on likes, views, and algorithmic favoritism, signals that are noisy, gameable, and disconnected from real value.

A recipe with 100K views but that nobody actually cooks is worth less than a recipe cooked by 50 real people. But no platform today can distinguish between the two.

There is no verifiable, portable system for:
- Proving someone is a skilled chef/ recipe creator
- Proving a user actually cooked something
- Rewarding consistent participation over passive scrolling

---

## 3. The Vision: OnChain Creator Reputation

Dlishe becomes the first recipe platform where reputation is earned through verifiable behavior, not vanity metrics.

**How it works for users:**

Users open Dlishe. They save recipes, cook meals, complete weekly challenges. They see badges appear on their profile: "Home Cook", "Week Streak x4", "Italian Explorer". These badges look like normal app achievements, but they're credentials minted on Ink, tied to the user's identity, and portable.

**How it works for creators:**

A creator publishes recipes. When other users actually cook those recipes (confirmed via the app's cooking mode), the creator earns reputation. After reaching thresholds, they unlock "Verified Creator" status: an Onchain credential that proves expertise through real community outcomes, not follower counts.

**The blockchain is invisible.** No wallet setup. No gas prompts. No seed phrases. Users sign up with email (existing Clerk auth). Ink credentials are minted via backend using gasless sponsored transactions. Users don't know or need to know they're interacting with a blockchain.

---

## 4. What Gets Minted on Ink

Every Onchain action is triggered by real user behavior inside the app. Nothing is speculative.

### User Achievements (Soulbound / Non-Transferable)

| Badge | Trigger | OnChain Data |
|-------|---------|---------------|
| First Recipe | User saves their first recipe | user_id, timestamp, type |
| Home Cook | User confirms cooking 10 recipes | user_id, cook_count, timestamp |
| Week Streak | User cooks at least 1 recipe per week, 4 weeks | user_id, streak_length |
| Explorer: [Cuisine] | User cooks 5 recipes from one cuisine | user_id, cuisine, count |
| Challenge Complete | User finishes a weekly challenge | user_id, challenge_id, week |
| Pantry Pro | User scans pantry 10 times | user_id, scan_count |

### Creator Credentials (Soulbound / Non-Transferable)

| Credential | Trigger | OnChain Data |
|-----------|---------|---------------|
| Recipe Author | Creator publishes 5+ recipes | creator_id, recipe_count |
| Trusted Cook | 10+ unique users cook creator's recipes | creator_id, cook_count |
| Verified Creator | 50+ cooks + consistency threshold | creator_id, verification_level |
| Challenge Host | Creator's recipe featured in weekly challenge | creator_id, challenge_id |

### Why Soulbound

All credentials are non transferable (soulbound). This is intentional:
- Reputation can't be bought or sold
- Creator status reflects genuine contribution
- User achievements reflect real participation
- No speculation, no trading, no floor price dynamics

This follows the soulbound token model outlined by Vitalik Buterin — identity-bound proofs that create a foundation for trust.

---

## 5. Technical Architecture

```
┌─────────────────────────────────────────────┐
│                 DLISHE APP                   │
│          (React Native / Expo)               │
│                                              │
│  User cooks recipe → API call to backend     │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│              DLISHE BACKEND                  │
│              (Go / PostgreSQL)               │
│                                              │
│  1. Validate action (cook, publish, streak)  │
│  2. Check threshold met                      │
│  3. Queue credential mint                    │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│            CREDENTIAL SERVICE                │
│                                              │
│  - Smart account per user (linked to email)  │
│  - Gasless mint via Paymaster (EIP-4337)     │
│  - Soulbound ERC-721 / ERC-1155             │
│  - Ink L2 mainnet                            │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│              INK L2 (MAINNET)                │
│                                              │
│  - Credential smart contract                 │
│  - User smart accounts (EIP-4337)            │
│  - Sponsored gas via Paymaster               │
│  - Soulbound (non-transferable)              │
│  - Queryable OnChain reputation registry    │
└─────────────────────────────────────────────┘
```

### Zero-Friction Identity

- Users sign up with **email only** (Clerk authentication, already live)
- Backend creates an **EIP-4337 smart account** per user, invisible to them
- Smart account is linked to user's internal ID, no wallet, no seed phrase
- All minting is **gas-sponsored** via Paymaster, user pays nothing
- Users can optionally link an external wallet later to claim portability

### Smart Contracts (Ink Mainnet)

- `DlisheCredentials.sol` — Soulbound ERC-1155 multi-token contract
  - Each badge type = unique token ID
  - Non-transferable (overridden transfer functions)
  - Metadata: badge type, timestamp, user hash (privacy-preserving)
- `DlishePaymaster.sol` — Sponsors gas for all credential mints
- Deployed on Ink L2 for low cost and fast finality

### Why Ink Specifically

- **Gasless via EIP-4337 + Paymaster** — critical for zero friction UX
- **Kraken rails** — Kraken wallet and payment infrastructure for future monetization
- **Consumer-friendly philosophy** — Ink's stated goal is bringing the next billion users OnChain, which aligns with Dlishe's invisible blockchain approach
- **Low transaction costs** — minting thousands of badges monthly is economically viable

---

## 6. Projected OnChain Activity

Based on current growth trajectory (30 users in month 1):

| Month | Active Users | Cooks/Week | Credentials Minted/Month | Cumulative |
|-------|-------------|------------|-------------------------|------------|
| 1 | 30 | 60 | ~50 | 50 |
| 2 | 80 | 200 | ~300 | 350 |
| 3 | 200 | 600 | ~1,200 | 1,550 |
| 4 | 500 | 1,500 | ~3,500 | 5,050 |
| 6 | 1,500 | 5,000 | ~12,000 | 25,000+ |

These are real transactions from real user behavior, not bot activity or incentivized farming.

---

## 7. Execution Plan   60 Days, 4 Phases

### Phase 1: Foundation (Week 1-2)

**Deliverables:**
- Deploy `DlisheCredentials.sol` on Ink Sepolia testnet
- Implement EIP-4337 smart account creation (linked to email/user ID)
- Set up Paymaster for gas sponsoring
- Backend credential service: action validation + mint queue

**Milestone:** First credential minted on Ink testnet from a real app action.

### Phase 2: Core Badges (Week 3-4)

**Deliverables:**
- Implement user achievement badges (First Recipe, Home Cook, Week Streak)
- Implement creator credentials (Recipe Author, Trusted Cook)
- Badge UI in app profile (display earned credentials)
- Cooking confirmation flow (cooking mode + "I cooked this" button)

**Milestone:** 5+ badge types mintable. Internal testing with 10 users.

### Phase 3: Mainnet + Challenges (Week 5-6)

**Deliverables:**
- Deploy contracts to Ink mainnet
- Launch weekly cooking challenges (themed: "Italian Week", "Under 30 Min", etc.)
- Challenge participation credentials
- Creator leaderboard based on OnChain cook count
- Public profile pages showing earned credentials

**Milestone:** First 100 credentials minted on Ink mainnet.

### Phase 4: Scale + Polish (Week 7-8)

**Deliverables:**
- Cuisine Explorer badges (auto-detected from recipe metadata)
- Streak mechanics and notifications
- Creator verification flow (threshold-based, OnChain)
- Analytics dashboard: credentials minted, active creators, weekly participation
- App Store update with credential features

**Milestone:** 500+ credentials minted. 3+ active weekly challenges. Creator verification live.

---

## 8. Success Metrics

| Metric | Target (60 days) |
|--------|-----------------|
| Credentials minted on Ink | 500+ |
| Active users earning badges | 100+ |
| Weekly challenge participation rate | 30%+ |
| Creator credentials issued | 20+ |
| Repeat minting users (2+ badges) | 50%+ |
| App Store rating maintained | 4.5+ |

---

## 9. Long-Term Vision (Post Forge)

After the 60-day execution:

**Creator Monetization**
- Premium creator kitchens (subscription access, gated by OnChain creator credential)
- Recipe NFTs for creators who want to monetize popular recipes
- Tipping via Kraken wallet rails

**Cross-App Reputation**
- Dlishe credentials portable across Superchain apps
- "Verified Creator" status recognized on other platforms
- API for third-party apps to query Dlishe reputation

**Community Expansion**
- Multilingual support (French, Arabic), targeting Francophone Africa and MENA
- Share Extension (extract recipes from any app)
- Hands-free cooking mode with TTS

---

## 10. Why Dlishe for Ink

Most Ink applications today are DeFi protocols. Dlishe is different:

**Real consumer app.** Not a dashboard or a swap interface, a product people open daily to cook dinner.

**Non-speculative OnChain activity.** Every transaction is a credential earned through real behavior. No farming, no speculation, no token price dependency.

**Invisible blockchain.** Users never see a wallet, gas fee, or transaction hash. This is the UX standard Ink advocates for.

**Already shipped.** Live product, real users, real recipes, real engagement. The blockchain layer extends an existing product — it doesn't require building a product from scratch.

**Kraken alignment.** Dlishe's future monetization (creator subscriptions, tipping) can run through Kraken payment rails, driving volume to the Kraken ecosystem.

---

## 11. About the Builder

**Naoufal Brahmi** — Solo founder & full-stack engineer
https://www.linkedin.com/in/brahmi-naoufal/


- 7 years backend engineering
- Cloud infrastructure and distributed systems experience
- Built Dlishe end to end: mobile app, Go backend, AI pipeline, DevOps
- Experienced with EVM smart contracts, L2 architecture, account abstraction patterns

I build and ship fast. Dlishe went from zero to a production app with 30 users in one month. The Ink integration extends an existing, working product, not a whitepaper.

---
