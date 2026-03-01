# 🏦 TradeWars — SIM Token Economy Blueprint v1.0

> **Status:** Draft for Brainstorm  
> **Date:** 24 Feb 2026  
> **Token:** SIM (Soul-bound ERC20 — non-transferable)  
> **Backing:** USDT Treasury  

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Core Asset — SIM Token](#2-core-asset--sim-token)
3. [Onboarding & Minting](#3-onboarding--minting)
4. [Energy System](#4-energy-system)
5. [Arena Structure & Match Economics](#5-arena-structure--match-economics)
6. [Burn Mechanisms](#6-burn-mechanisms)
7. [ELO Gating System](#7-elo-gating-system)
8. [Internal DEX & Swap Mechanics](#8-internal-dex--swap-mechanics)
9. [Direct Company Token Sale](#9-direct-company-token-sale)
10. [Leverage System](#10-leverage-system)
11. [NFT Utility Layer](#11-nft-utility-layer)
12. [Full Economic Flow Diagram](#12-full-economic-flow-diagram)
13. [Supply Simulation — Year 1](#13-supply-simulation--year-1)
14. [Safety Mechanisms](#14-safety-mechanisms)
15. [Loopholes Found & Fixes Applied](#15-loopholes-found--fixes-applied)
16. [Collapse Stress Tests](#16-collapse-stress-tests)
17. [Revenue Streams Summary](#17-revenue-streams-summary)
18. [Key Ratios Cheat Sheet](#18-key-ratios-cheat-sheet)

---

## 1. System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                     TRADEWARS ECONOMY MAP                          │
│                                                                     │
│   ┌──────────┐    ┌──────────────┐    ┌───────────────┐            │
│   │  NEW USER │───▶│ GAME TREASURY│───▶│ SIM MINTED    │            │
│   │  (joins)  │    │  (contract)  │    │ (5,000/user)  │            │
│   └──────────┘    └──────┬───────┘    └───────┬───────┘            │
│                          │                     │                    │
│                          ▼                     ▼                    │
│   ┌──────────────────────────────────────────────────────┐         │
│   │                   GAME LOOP                           │         │
│   │                                                       │         │
│   │   Player A ──stake──▶ MATCH POT ◀──stake── Player B  │         │
│   │                         │                              │         │
│   │               ┌────────┼────────┐                     │         │
│   │               ▼        ▼        ▼                     │         │
│   │           WINNER    TREASURY   BURN                   │         │
│   │          (90%)      (5%)       (5%)                   │         │
│   └──────────────────────────────────────────────────────┘         │
│                          │                                          │
│          ┌───────────────┼───────────────┐                         │
│          ▼               ▼               ▼                         │
│   ┌───────────┐   ┌───────────┐   ┌───────────────┐               │
│   │ INTERNAL  │   │ DIRECT    │   │ USDT          │               │
│   │ DEX       │   │ SALE      │   │ WITHDRAWAL    │               │
│   │ (ELO 1200+)  │ (Company) │   │ (ELO 1800+)   │               │
│   └───────────┘   └───────────┘   └───────────────┘               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**One-line summary:**  
Players earn SIM by winning PvP trading matches → SIM is burned through fees, losses, and purchases → only top-skilled players can extract USDT → treasury backs every withdrawal.

---

## 2. Core Asset — SIM Token

| Property          | Value                                              |
|-------------------|----------------------------------------------------|
| Name              | SIM                                                |
| Standard          | ERC20 (soul-bound / non-transferable)              |
| Max Supply        | **None** (elastic supply)                          |
| Minting           | Only by Game Treasury Contract                     |
| Transferable      | **No** (wallet-to-wallet blocked)                  |
| Allowed Actions   | Stake in matches, Buy NFTs, Swap on Internal DEX   |
| Burnable          | Yes (multiple sinks — see §6)                      |
| Decimals          | 18                                                 |
| Chain             | TBD (Polygon/Base recommended for low gas)         |

### What SIM is NOT:
- ❌ Not a governance token
- ❌ Not stakeable for APY
- ❌ Not tradable on Uniswap/external DEX
- ❌ Not redeemable until ELO 1800

---

## 3. Onboarding & Minting

### Per New User:
```
┌──────────────┐       ┌─────────────────┐       ┌──────────────┐
│  User Signs  │──────▶│  KYC / Proof of │──────▶│  Treasury    │
│  Up (free)   │       │  Humanity Check │       │  Mints 5,000 │
│              │       │  (anti-smurf)   │       │  SIM to user │
└──────────────┘       └─────────────────┘       └──────────────┘
```

| Parameter             | Value                    |
|-----------------------|--------------------------|
| SIM minted per user   | **5,000 SIM**            |
| Starting ELO          | 1,000                    |
| Starting Energy Cap   | 10                       |
| Starting Arena        | Beginner Arena           |
| Free SIM redeemable?  | **No** (until ELO 1800)  |

### Scaling Table — Onboarding Mint

| Total Users | Total SIM Minted | Notes                              |
|-------------|------------------|------------------------------------|
| 1,000       | 5,000,000        | Seed phase                         |
| 10,000      | 50,000,000       | Early growth                       |
| 50,000      | 250,000,000      | Mid growth                         |
| 100,000     | 500,000,000      | Target Year 1                      |
| 500,000     | 2,500,000,000    | Aggressive growth — burns must scale|

> ⚠️ **Critical:** Minting is NOT inflationary because:
> 1. Free SIM has zero redemption value until ELO 1800  
> 2. ~70% of players will lose net SIM (burned via match fees + losses)  
> 3. Onboarding SIM is "dead weight" until proven by skill  

---

## 4. Energy System

Energy is the **hard throttle** that prevents infinite grinding.

### Base Players (No NFT)

| Parameter           | Value                    |
|---------------------|--------------------------|
| Energy Cap          | 10                       |
| Regen Rate          | 1 energy / 3 hours       |
| Auto Claim          | **No** (must log in)     |
| Missed Refill       | Lost forever             |
| Cost per Match      | 1 energy                 |
| Realistic Max/Day   | **8 matches**            |

### NFT Holders — Energy Boost Tiers

| Tier    | Price (USDT) | Energy Cap | Regen Rate   | Auto Claim | Max Matches/Day |
|---------|-------------|------------|--------------|------------|-----------------|
| Basic   | $50         | 20         | 1 / 2 hrs   | ✅ Yes     | 12              |
| Pro     | $150        | 30         | 1 / 1.5 hrs | ✅ Yes     | 18              |
| Elite   | $500        | 50         | 1 / 1 hr    | ✅ Yes     | 24              |

### Energy Flow Diagram

```
                    ┌─────────────┐
                    │  CLOCK TICK │
                    │ (every hr)  │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              ▼                         ▼
     ┌────────────────┐       ┌────────────────┐
     │  NFT Holder?   │       │  Base Player?  │
     │  Auto +1 energy│       │  Must log in   │
     │  (if < cap)    │       │  to claim +1   │
     └────────┬───────┘       └────────┬───────┘
              │                         │
              ▼                         ▼
     ┌────────────────┐       ┌────────────────┐
     │  Play match    │       │  Play match    │
     │  (-1 energy)   │       │  (-1 energy)   │
     └────────────────┘       └────────────────┘
```

> **Key:** NFTs do NOT mint SIM. They only let you play more.  
> More matches ≠ more profit. A bad trader with Elite NFT just burns faster.

---

## 5. Arena Structure & Match Economics

### 🔑 Two-Arena System (Beginner Fee Fix)

To prevent fee exploitation of new players, the game has **two separate arenas:**

```
┌─────────────────────────────────────────────────────┐
│                                                      │
│  ┌─────────────────────┐  ┌───────────────────────┐ │
│  │   BEGINNER ARENA    │  │     MAIN ARENA        │ │
│  │                     │  │                        │ │
│  │  ELO < 1200         │  │  ELO ≥ 1200           │ │
│  │  OR < 30 matches    │  │  AND ≥ 30 matches     │ │
│  │                     │  │                        │ │
│  │  Fee: 0%            │  │  Fee: 10%             │ │
│  │  Winner gets: 200   │  │  Winner gets: 180     │ │
│  │  Treasury gets: 0   │  │  Treasury gets: 20    │ │
│  │                     │  │                        │ │
│  │  ⚠ Cannot re-enter  │  │  Leverage available   │ │
│  │  once graduated     │  │  at ELO 1600+         │ │
│  └─────────────────────┘  └───────────────────────┘ │
│                                                      │
│  Graduation: ELO ≥ 1200 AND ≥ 30 matches played    │
│  ONE-WAY DOOR — cannot go back to Beginner Arena     │
│                                                      │
└─────────────────────────────────────────────────────┘
```

### Why Two Arenas?
1. **Beginners learn risk-free** (no fee = full reward for winning)
2. **Prevents smurf farming** (you can't re-enter Beginner Arena)
3. **Graduated players fund the treasury** (10% fee kicks in)
4. **Match count gate (30)** prevents quick ELO manipulation to skip learning

### Match Economics — Main Arena (ELO ≥ 1200)

| Parameter              | Value                    |
|------------------------|--------------------------|
| Base Stake             | **100 SIM** per player   |
| Total Pot              | **200 SIM**              |
| Winner Receives        | **180 SIM** (90%)        |
| Treasury Fee           | **20 SIM** (10%)         |
| Fee Split — Burned     | **10 SIM** (5% of pot)   |
| Fee Split — Reserve    | **10 SIM** (5% of pot)   |

### Match Economics — Beginner Arena (ELO < 1200)

| Parameter              | Value                    |
|------------------------|--------------------------|
| Base Stake             | **100 SIM** per player   |
| Total Pot              | **200 SIM**              |
| Winner Receives        | **200 SIM** (100%)       |
| Treasury Fee           | **0 SIM** (0%)           |
| Burned                 | **0 SIM**                |

### Daily Volume Projection (Steady State — Main Arena)

| Metric                   | Value                       |
|--------------------------|-----------------------------|
| Active Users (Main)      | 40,000                      |
| Avg Matches/Day/User     | 6                           |
| Total Matches/Day        | **120,000**                 |
| Total SIM Volume/Day     | 120,000 × 200 = **24M SIM**|
| Treasury Intake/Day      | 120,000 × 20 = **2.4M SIM**|
| Burned/Day (from fees)   | **1.2M SIM**                |
| Reserve/Day              | **1.2M SIM**                |
| Monthly Treasury Intake  | **~72M SIM**                |
| Monthly Burn (fees only) | **~36M SIM**                |

---

## 6. Burn Mechanisms — Complete Sink Map

```
                         BURN SOURCES
                              │
         ┌────────────┬───────┼───────┬────────────┐
         ▼            ▼       ▼       ▼            ▼
   ┌──────────┐ ┌─────────┐ ┌────┐ ┌──────────┐ ┌──────────┐
   │ Match    │ │Liquidatn│ │NFT │ │Withdrawal│ │ Inactive │
   │ Fee Burn │ │ Penalty │ │Burn│ │ Buyback  │ │ Decay    │
   │          │ │         │ │    │ │ + Burn   │ │          │
   │ 5% of   │ │ 5% of   │ │30% │ │ 5% of   │ │ See §15  │
   │ every    │ │ liq.    │ │of  │ │ withdraw │ │          │
   │ match pot│ │ stake   │ │NFT │ │ amount   │ │          │
   │          │ │         │ │cost│ │ bought   │ │          │
   │          │ │         │ │in  │ │ back &   │ │          │
   │          │ │         │ │SIM │ │ burned   │ │          │
   └──────────┘ └─────────┘ └────┘ └──────────┘ └──────────┘
```

### Burn Rate Table — Monthly Estimates (at 40K active users)

| Burn Source             | Trigger                        | Rate              | Monthly Burn (SIM) |
|-------------------------|--------------------------------|-------------------|--------------------|
| Match Fee Burn          | Every Main Arena match         | 5% of pot         | **36,000,000**     |
| Liquidation Penalty     | Leverage liquidation event     | 5% of stake       | **4,500,000**      |
| NFT SIM Burn            | NFT purchased with 30% SIM    | 30% of NFT cost   | **2,000,000**      |
| Withdrawal Buyback Burn | ELO 1800+ USDT withdrawal     | 5% of amount      | **3,000,000**      |
| Inactive Wallet Decay   | 90-day inactive accounts       | 2% /month of bal  | **5,000,000**      |
| **TOTAL MONTHLY BURN**  |                                |                   | **~50,500,000**    |

### Burn vs Mint — Steady State Check

| Flow Direction | Monthly SIM         | Source                        |
|----------------|---------------------|-------------------------------|
| 🟢 Minted     | ~25,000,000         | New users (5K users × 5K SIM)|
| 🔴 Burned     | ~50,500,000         | All sinks combined            |
| **Net Flow**   | **-25,500,000 SIM** | **DEFLATIONARY** ✅           |

> ✅ **Result:** In steady state, burns exceed mints by ~2x. Supply shrinks naturally.

---

## 7. ELO Gating System

```
ELO PROGRESSION & PRIVILEGE UNLOCKS

   1000          1200           1600           1800          2000+
    │              │              │              │              │
    ▼              ▼              ▼              ▼              ▼
┌────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│BEGINNER│   │ STANDARD │   │ ADVANCED │   │  ELITE   │   │  LEGEND  │
│        │   │          │   │          │   │          │   │          │
│• Play  │   │• Main    │   │• 5x      │   │• SELL SIM│   │• Higher  │
│  only  │   │  Arena   │   │  leverage│   │  for USDT│   │  daily   │
│• 0% fee│   │• BUY SIM │   │• Higher  │   │• 10% tax │   │  sell cap│
│• No DEX│   │  w/ USDT │   │  stakes  │   │• 5K SIM  │   │• 10K SIM │
│  access│   │• 10% fee │   │  unlocked│   │  /day cap│   │  /day cap│
│• No    │   │• Internal│   │          │   │          │   │          │
│  buying│   │  DEX     │   │          │   │          │   │          │
└────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
    │              │              │              │              │
    └──────────────┴──────────────┴──────────────┴──────────────┘
                    ONE-WAY PROGRESSION
               (Seasonal reset: -200 every 90 days)
```

### ELO Privilege Table — Complete

| ELO Range   | Arena         | Fee  | Buy SIM | Sell SIM | Leverage | Daily Sell Cap |
|-------------|---------------|------|---------|----------|----------|----------------|
| < 1200      | Beginner      | 0%   | ❌      | ❌       | 1x only  | N/A            |
| 1200–1599   | Main          | 10%  | ✅      | ❌       | 1x–3x   | N/A            |
| 1600–1799   | Main          | 10%  | ✅      | ❌       | 1x–5x   | N/A            |
| 1800–1999   | Main          | 10%  | ✅      | ✅       | 1x–5x   | 5,000 SIM/day  |
| 2000+       | Main          | 10%  | ✅      | ✅       | 1x–5x   | 10,000 SIM/day |

### Seasonal ELO Reset

| Parameter          | Value                                      |
|--------------------|--------------------------------------------|
| Cycle              | Every **90 days**                          |
| Reset Amount       | **-200 ELO** (hard reduction)              |
| Floor              | **1000** (cannot drop below starting ELO)  |
| Effect on 1800     | Drops to 1600 → must re-earn sell access   |
| Effect on 2000+    | Drops to 1800+ → retains sell but lower cap|

> **Why reset?** Prevents permanent "extract class" of players who reach 1800 and stop improving. Forces continuous skill proof.

---

## 8. Internal DEX & Swap Mechanics

### DEX Overview

This is a **company-operated internal DEX** — NOT a public AMM.

```
┌────────────────────────────────────────────────────────┐
│                   INTERNAL DEX                          │
│                                                         │
│   BUYER (ELO 1200+)              SELLER (ELO 1800+)   │
│   Sends USDT ──────▶ ◄────────── Sends SIM            │
│   Receives SIM       │           Receives USDT          │
│                      │                                  │
│              ┌───────┴───────┐                          │
│              │  SWAP ENGINE  │                          │
│              │               │                          │
│              │  Buy Fee: 1%  │                          │
│              │  Sell Fee: 1% │                          │
│              │  Total: 2%    │                          │
│              └───────┬───────┘                          │
│                      │                                  │
│              ┌───────┴───────┐                          │
│              │  FEE SPLIT    │                          │
│              │               │                          │
│              │  70% → LP     │                          │
│              │  Pool Support │                          │
│              │               │                          │
│              │  30% → Treas. │                          │
│              │  Reserve      │                          │
│              └───────────────┘                          │
│                                                         │
└────────────────────────────────────────────────────────┘
```

### DEX Fee Structure

| Side       | Fee   | Purpose                            |
|------------|-------|------------------------------------|
| Buyer      | **1%**| Supports LP depth                  |
| Seller     | **1%**| Discourages rapid dump cycling     |
| **Total**  | **2%**| Healthy for illiquid internal pair |

### Fee Distribution

| Destination           | Share | Purpose                                    |
|-----------------------|-------|--------------------------------------------|
| Liquidity Pool        | 70%   | Deepens pool, reduces slippage over time   |
| Treasury Reserve      | 30%   | Operational reserve, backs withdrawals     |

### DEX Pricing Formula

The internal price is **treasury-backed**, not speculative.

```
Price = Treasury_USDT / (Circulating_SIM × 0.40)
```

| Variable           | Description                                              |
|--------------------|----------------------------------------------------------|
| Treasury_USDT      | Total USDT held by game treasury                         |
| Circulating_SIM    | Total SIM in **active wallets** (not burned, not decayed)|
| 0.40               | **40% backing ratio** — safety buffer                    |

### DEX Price Example

| Treasury USDT | Circulating SIM | Backing Price | Floor Price |
|---------------|-----------------|---------------|-------------|
| $500,000      | 200,000,000     | $0.00625      | $0.01       |
| $1,000,000    | 300,000,000     | $0.00833      | $0.01       |
| $2,000,000    | 300,000,000     | $0.01667      | $0.01667    |
| $5,000,000    | 250,000,000     | $0.05000      | $0.05000    |

> **Rule:** Price can NEVER go below **$0.01 floor** (Company Sale Price sets the min).  
> If the formula gives < $0.01, the DEX price = $0.01.

### DEX Circuit Breakers

| Condition                           | Action                           |
|-------------------------------------|----------------------------------|
| Treasury backing < 35%             | **Sell side disabled**           |
| Daily sell volume > 2% of treasury | **Sell paused until next day**   |
| Price drops > 20% in 24hrs         | **15-min cooldown between sells**|

---

## 9. Direct Company Token Sale

### Philosophy: Simple, Fixed, Premium

The company sells SIM directly to players at a **fixed premium price** above the DEX floor. This is the simplest way for players to buy SIM.

```
┌──────────────────────────────────────────┐
│          COMPANY DIRECT SALE             │
│                                          │
│   Fixed Price:  $0.02 per SIM            │
│                                          │
│   Who Can Buy:  ELO ≥ 1200              │
│   Min Purchase: 500 SIM ($10)            │
│   Max Purchase: 25,000 SIM ($500) /day   │
│                                          │
│   100% of USDT → Treasury               │
│                                          │
│   Price Review: Every 90 days            │
│   (aligned with seasonal reset)          │
│                                          │
└──────────────────────────────────────────┘
```

### Why $0.02?

| Factor                    | Reasoning                                        |
|---------------------------|--------------------------------------------------|
| Not too cheap             | $0.001 would feel worthless                      |
| Not too expensive         | $0.10 would scare casual buyers                 |
| Clean math                | 5,000 SIM (free signup) = $100 "notional value" |
| 2x above floor            | $0.02 vs $0.01 floor = healthy premium           |
| Reasonable buy-in         | 500 SIM = $10, 25K SIM = $500 — accessible       |

### Company Sale vs DEX Comparison

| Feature         | Company Sale          | Internal DEX          |
|-----------------|----------------------|-----------------------|
| Price           | Fixed $0.02          | Variable (formula)    |
| Fee             | 0% (price is premium)| 2% (1% each side)    |
| Speed           | Instant              | May have slippage     |
| Available       | Always               | Subject to liquidity  |
| Who             | ELO 1200+            | ELO 1200+ buy, 1800+ sell |
| Revenue goes to | Treasury (100%)      | LP (70%) + Treasury (30%) |

> 💡 **Player logic:** Buy from company when DEX price > $0.02 (for cheaper fixed rate). Buy from DEX when DEX price < $0.02 (for market discount). This creates natural price discovery around the $0.02 anchor.

---

## 10. Leverage System

### Overview

Leverage amplifies both **SIM risk** and **ELO movement**.

```
┌──────────────────────────────────────────────┐
│              LEVERAGE SYSTEM                  │
│                                              │
│   Stake: 100 SIM at 3x leverage             │
│   Effective Position: 300 SIM               │
│   Your Risk: 100 SIM (can lose it all)      │
│                                              │
│   If WIN:                                    │
│   Profit = (300 × win_rate) - fees          │
│   ELO impact = base_change × 1.5            │
│                                              │
│   If LOSE:                                   │
│   Loss = up to 100 SIM (full stake)         │
│   ELO impact = base_change × 1.5            │
│                                              │
│   If LIQUIDATED (loss > stake):              │
│   Lose 100% of stake                        │
│   + 5% penalty BURNED from remaining balance│
│   ELO impact = base_change × 2.5            │
│                                              │
└──────────────────────────────────────────────┘
```

### Leverage Tiers

| Leverage | Required ELO | ELO Impact Multiplier | Liquidation Risk |
|----------|-------------|----------------------|------------------|
| 1x       | 1000+       | 1.0x                 | None             |
| 2x       | 1200+       | 1.2x                 | Low              |
| 3x       | 1200+       | 1.5x                 | Medium           |
| 4x       | 1600+       | 2.0x                 | High             |
| 5x       | 1600+       | 2.5x                 | Very High        |

### Liquidation Burn Math

| Scenario                | Stake | Leverage | Effective | Loss   | Penalty Burn | Total Destroyed |
|-------------------------|-------|----------|-----------|--------|-------------|-----------------|
| Lose at 3x              | 100   | 3x       | 300       | 100    | 5 SIM       | **105 SIM**     |
| Lose at 5x              | 100   | 5x       | 500       | 100    | 5 SIM       | **105 SIM**     |
| Partial loss at 3x      | 100   | 3x       | 300       | 60     | 0           | **60 SIM**      |

> **Liquidation = when loss exceeds initial stake.** The 5% penalty is taken from the user's remaining wallet balance and burned immediately. This is the strongest burn mechanism per event.

### Monthly Liquidation Burn Estimate

| Metric                        | Value                   |
|-------------------------------|-------------------------|
| Players using leverage        | ~15,000 (37.5% of 40K) |
| Avg leverage matches/day      | 3                       |
| Liquidation rate              | ~10% of leveraged matches|
| Liquidations/day              | ~4,500                  |
| Avg penalty per liquidation   | ~10 SIM                 |
| **Daily liquidation burn**    | **~45,000 SIM**         |
| **Monthly liquidation burn**  | **~1,350,000 SIM**      |

---

## 11. NFT Utility Layer

### NFT Purchase Flow

```
┌──────────────────────────────────────────────┐
│              NFT PURCHASE                     │
│                                              │
│   Player wants to buy "Pro" NFT ($150)       │
│                                              │
│   Payment:                                   │
│   ├── 70% in USDT = $105 → Treasury          │
│   └── 30% in SIM  = $45 worth → BURNED 🔥   │
│                                              │
│   At $0.02/SIM:                              │
│   $45 / $0.02 = 2,250 SIM burned            │
│                                              │
└──────────────────────────────────────────────┘
```

### NFT Full Spec Table

| Tier    | Price  | USDT Portion | SIM Burned (at $0.02) | Energy Cap | Regen      | Auto | Max Games/Day |
|---------|--------|-------------|----------------------|------------|------------|------|---------------|
| Basic   | $50    | $35         | 750 SIM              | 20         | 1/2hrs     | ✅   | 12            |
| Pro     | $150   | $105        | 2,250 SIM            | 30         | 1/1.5hrs   | ✅   | 18            |
| Elite   | $500   | $350        | 7,500 SIM            | 50         | 1/1hr      | ✅   | 24            |

### NFT Revenue to Treasury (Monthly Estimate)

| Assumption           | Value                                    |
|----------------------|------------------------------------------|
| NFT sales/month      | ~2,000                                   |
| Avg NFT price        | ~$100 (mix of tiers)                     |
| USDT to treasury     | 2,000 × $70 = **$140,000/month**        |
| SIM burned           | 2,000 × 1,500 avg = **3,000,000 SIM**   |

---

## 12. Full Economic Flow Diagram

```
                          ┌──────────────────┐
                          │   NEW USERS       │
                          │   (onboarding)    │
                          └────────┬─────────┘
                                   │
                          MINT 5,000 SIM each
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                        SIM SUPPLY POOL                          │
│                    (all player wallets)                          │
└───┬──────────┬──────────┬──────────┬──────────┬────────────────┘
    │          │          │          │          │
    ▼          ▼          ▼          ▼          ▼
┌───────┐ ┌───────┐ ┌────────┐ ┌────────┐ ┌────────────┐
│MATCHES│ │  NFT  │ │COMPANY │ │INTERNAL│ │ WITHDRAWAL │
│(PvP)  │ │PURCHASE│ │ SALE  │ │  DEX   │ │(ELO 1800+) │
└───┬───┘ └───┬───┘ └───┬────┘ └───┬────┘ └─────┬──────┘
    │         │         │          │              │
    ▼         ▼         ▼          ▼              ▼
┌───────┐ ┌───────┐ ┌────────┐ ┌────────┐ ┌────────────┐
│WINNER │ │ 30%   │ │ USDT   │ │Swap Fee│ │  10% Tax   │
│gets   │ │ SIM   │ │ goes   │ │ 2%     │ │            │
│90%    │ │BURNED │ │ to     │ │total   │ │ 5%→Treasury│
│       │ │       │ │Treasury│ │        │ │ 5%→Buyback │
│TREAS. │ │ 70%   │ │        │ │70%→LP  │ │    +Burn   │
│gets   │ │ USDT  │ │ SIM    │ │30%→Tres│ │            │
│10%    │ │ to    │ │minted  │ │        │ │            │
│       │ │Treas. │ │to buyer│ │        │ │            │
└───┬───┘ └───────┘ └────────┘ └────────┘ └────────────┘
    │
    ▼
┌────────────────────────┐
│    TREASURY FEE SPLIT  │
│                        │
│  50% → BURNED 🔥       │
│  50% → Reserve 🏦      │
└────────────────────────┘

                    🔥 ALL BURN DESTINATIONS 🔥

    ┌──────────────────────────────────────────────┐
    │              PERMANENT BURN                   │
    │              (supply removed)                 │
    │                                              │
    │  Sources:                                    │
    │  • 5% of every Main Arena match pot          │
    │  • 5% liquidation penalty                    │
    │  • 30% of NFT price (SIM portion)            │
    │  • 5% withdrawal buyback                     │
    │  • Inactive wallet decay                     │
    │                                              │
    │  Estimated: ~50M SIM/month                   │
    └──────────────────────────────────────────────┘
```

### Money Flow — USDT Side

```
    USDT INFLOWS                          USDT OUTFLOWS
    ──────────                            ────────────
┌─────────────────┐                  ┌──────────────────┐
│ Company SIM Sale│ ─── USDT ──────▶│                  │
│ (ELO 1200+)    │                  │                  │
├─────────────────┤                  │    TREASURY      │
│ NFT Sales       │ ─── USDT ──────▶│    (USDT)        │──── USDT ──▶ Withdrawals
│ (70% of price)  │                  │                  │              (ELO 1800+)
├─────────────────┤                  │                  │              (max 2%/day)
│ DEX Fees        │ ─── USDT ──────▶│                  │
│ (30% of 2% fee) │                  │                  │
├─────────────────┤                  │                  │
│ Withdrawal Tax  │ ─── USDT ──────▶│                  │
│ (5% of withdraw)│                  └──────────────────┘
└─────────────────┘
```

---

## 13. Supply Simulation — Year 1

### Assumptions

| Parameter                    | Value            |
|------------------------------|------------------|
| New users/month (avg)        | 8,000            |
| Total users by Month 12      | ~100,000         |
| Active rate                  | 40%              |
| Active users (steady)        | ~40,000          |
| Avg matches/user/day         | 6                |
| % in Beginner Arena          | 25%              |
| % using leverage             | 37.5%            |
| NFT buyers/month             | 2,000            |
| ELO 1800+ players            | ~5% of active    |

### Month-by-Month Supply Table

| Month | New Users | Total Minted (cumul.) | Monthly Burn | Circulating SIM | Net Change   |
|-------|-----------|----------------------|--------------|-----------------|--------------|
| 1     | 5,000     | 25,000,000           | 8,000,000    | 17,000,000      | —            |
| 2     | 7,000     | 60,000,000           | 15,000,000   | 45,000,000      | +28M         |
| 3     | 8,000     | 100,000,000          | 22,000,000   | 78,000,000      | +33M         |
| 4     | 9,000     | 145,000,000          | 30,000,000   | 115,000,000     | +37M         |
| 5     | 9,000     | 190,000,000          | 36,000,000   | 154,000,000     | +39M         |
| 6     | 8,500     | 232,500,000          | 42,000,000   | 190,500,000     | +36.5M       |
| 7     | 8,500     | 275,000,000          | 46,000,000   | 229,000,000     | +38.5M       |
| 8     | 8,000     | 315,000,000          | 48,000,000   | 267,000,000     | +38M         |
| 9     | 8,000     | 355,000,000          | 50,000,000   | 305,000,000     | +38M         |
| 10    | 8,000     | 395,000,000          | 50,500,000   | 344,500,000     | +39.5M       |
| 11    | 8,000     | 435,000,000          | 50,500,000   | 384,000,000     | +39.5M       |
| 12    | 8,000     | 475,000,000          | 50,500,000   | 423,500,000     | +39.5M       |

> **Note:** Early months are inflationary (more minting than burning). This is expected. By Month 6+, burn rate catches up as the active player base grows. By Year 2 with stable user count, the system turns deflationary.

### Year 1 End State

| Metric               | Value                    |
|-----------------------|--------------------------|
| Total Minted          | ~475,000,000 SIM         |
| Total Burned          | ~448,500,000 SIM         |
| Circulating Supply    | ~300,000,000 SIM*        |
| Treasury USDT         | ~$2,000,000              |
| Backing Price         | $2M / (300M × 0.4) = **$0.0167** |
| Company Sale Price    | **$0.02** (still valid)  |

*Circulating includes inactive wallets. Active float is ~200M.

---

## 14. Safety Mechanisms

### Complete Safety Table

| # | Mechanism                     | Trigger                            | Action                             |
|---|-------------------------------|------------------------------------|------------------------------------|
| 1 | **Energy Throttle**           | Always active                      | Limits match velocity per player   |
| 2 | **ELO Gate — Buy**            | ELO < 1200                        | Cannot buy SIM                     |
| 3 | **ELO Gate — Sell**           | ELO < 1800                        | Cannot sell SIM for USDT           |
| 4 | **Daily Sell Cap**            | Per player per day                 | Max 5,000–10,000 SIM/day          |
| 5 | **Treasury Outflow Cap**      | Daily                              | Max 2% of treasury USDT/day       |
| 6 | **Backing Ratio Lock**        | Treasury backing < 35%            | Sell side disabled on DEX          |
| 7 | **Price Crash Cooldown**      | DEX price drops > 20% in 24hrs    | 15-min cooldown between sells      |
| 8 | **Seasonal ELO Reset**        | Every 90 days                      | -200 ELO, forces re-qualification  |
| 9 | **Beginner Arena Isolation**  | ELO < 1200 AND < 30 matches       | Separate pool, no fee exploitation |
| 10| **No External Transfer**      | Always                             | SIM is non-transferable            |
| 11| **No Emission/Staking APY**   | By design                          | Zero inflationary pressure         |
| 12| **Inactive Wallet Decay**     | 90+ days no activity               | 2% monthly SIM decay (burned)      |
| 13| **KYC / Proof of Humanity**   | Onboarding                         | Prevents smurf account farming     |

```
SAFETY HIERARCHY

    Level 1: PREVENTION (Design)
    ├── Non-transferable token
    ├── No emission / No staking rewards
    ├── Skill-only redistribution
    └── Energy throttle

    Level 2: RESTRICTION (Gates)
    ├── ELO requirements for buy/sell
    ├── Daily sell caps per player
    ├── Arena separation (beginner/main)
    └── Match count requirements

    Level 3: PROTECTION (Circuit Breakers)
    ├── Treasury backing ratio lock (35%)
    ├── Daily treasury outflow cap (2%)
    ├── Price crash cooldown
    └── Seasonal ELO reset

    Level 4: CLEANUP (Sinks)
    ├── Match fee burn (5%)
    ├── Liquidation burn (5%)
    ├── NFT SIM burn (30%)
    ├── Withdrawal buyback burn (5%)
    └── Inactive wallet decay (2%/month)
```

---

## 15. Loopholes Found & Fixes Applied

### ⚠️ Loophole 1: Smurf Account Farming

**Problem:** Player creates 100 accounts → gets 500,000 free SIM → plays against own accounts to consolidate.

**Fix Applied:**
- ✅ KYC / Proof of Humanity at signup (phone + email + device fingerprint)
- ✅ SIM is non-transferable (cannot move between accounts)
- ✅ Even if you win on Account A vs Account B, you can't extract — both need ELO 1800
- ✅ Matchmaking algorithm detects same-IP / same-device matches → flagged and voided

---

### ⚠️ Loophole 2: Beginner Arena Exploitation

**Problem:** Skilled player intentionally keeps ELO below 1200 to farm beginners with 0% fee.

**Fix Applied:**
- ✅ **Match count gate:** Must play 30+ matches to be eligible for graduation check
- ✅ **One-way door:** Once you graduate, you CANNOT return to Beginner Arena
- ✅ **Win streak detection:** If a player wins >70% in Beginner Arena over 20 matches, forced graduation
- ✅ **No fee means no treasury loss** — worst case, a farmer redistributes free SIM among beginners (zero-sum, no treasury damage)

---

### ⚠️ Loophole 3: ELO Tanking to Avoid Seasonal Reset Pain

**Problem:** Player at ELO 1810 intentionally loses to drop to 1790 before reset, then claims it's unfair.

**Fix Applied:**
- ✅ Seasonal reset applies to ALL players above 1000, regardless
- ✅ Reset is -200 with floor of 1000 — not targeted
- ✅ Selling access requires **current ELO ≥ 1800** at time of sell — checked per transaction
- ✅ Player cannot "bank" sell access

---

### ⚠️ Loophole 4: Liquidity Drain / Bank Run

**Problem:** All 1800+ players sell simultaneously, draining treasury.

**Fix Applied:**
- ✅ Daily treasury outflow cap: **2% max per day**
- ✅ Individual daily sell cap: **5,000–10,000 SIM**
- ✅ Backing ratio auto-lock at **35%** — sells disabled
- ✅ At treasury = $2M, max daily outflow = $40,000 — mathematically impossible to drain

**Bank Run Math:**
| Treasury | Daily Cap (2%) | Days to Drain 50% | Reality                          |
|----------|---------------|-------------------|----------------------------------|
| $2M      | $40,000       | 25 days           | Burns + new sales refill treasury|
| $5M      | $100,000      | 25 days           | Same — system self-heals         |

> The 2% cap + continuous inflow makes a true bank run **mathematically impossible**.

---

### ⚠️ Loophole 5: Infinite Onboarding Inflation

**Problem:** If the game goes viral and 1M users join in a month, that's 5B SIM minted instantly.

**Fix Applied:**
- ✅ **Onboarding rate limiter:** Max 50,000 new accounts per week (configurable)
- ✅ Free SIM is non-redeemable until ELO 1800 — so 5B minted ≠ 5B withdrawable
- ✅ Inactive decay (2%/month) cleans up abandoned accounts
- ✅ Burns scale with activity — more players = more matches = more burns

---

### ⚠️ Loophole 6: NFT Arbitrage

**Problem:** Buy NFT with 30% SIM when SIM is cheap on DEX, then sell NFT later.

**Fix Applied:**
- ✅ NFTs are **non-tradeable** between players (soul-bound like SIM)
- ✅ NFTs have **no resale market** — utility only
- ✅ NFT purchase is a permanent commitment (energy boost forever)

---

### ⚠️ Loophole 7: Company Sale Price vs DEX Price Mismatch

**Problem:** If DEX price goes below $0.02, nobody buys from company. If DEX price goes above $0.02, everyone buys from company and sells on DEX.

**Fix Applied:**
- ✅ Company sale mints NEW SIM → increases supply → naturally pushes DEX price down
- ✅ DEX sell has 1% fee + 10% withdrawal tax → profit margin must exceed 13% to arbitrage
- ✅ Daily buy cap from company: 25,000 SIM/day limits arbitrage volume
- ✅ This is actually **healthy**: company sale acts as a soft price ceiling, DEX floor acts as price floor

```
PRICE CORRIDOR

    Company Sale Price ($0.02) ─────── SOFT CEILING
            │
            │  ← Healthy trading range
            │
    Treasury Floor Price ──────────── HARD FLOOR
    (Treasury / Circulating × 0.4)
    (minimum $0.01)
```

---

### ⚠️ Loophole 8: Dead Wallet Token Lock-up

**Problem:** Players who quit leave SIM in wallets forever → artificially inflates circulating supply → depresses DEX price.

**Fix Applied:**
- ✅ **Inactive Wallet Decay:** After 90 days of zero activity:
  - 2% of wallet balance burned per month
  - After ~3 years of inactivity, wallet reaches near-zero
- ✅ DEX pricing formula uses **active wallet SIM only** (logged in within 90 days)
- ✅ This naturally cleans dead supply

---

## 16. Collapse Stress Tests

### Stress Test 1: Mass Exodus (50% of players leave in 30 days)

| Before             | After                 | Impact                      |
|--------------------|-----------------------|-----------------------------|
| 40,000 active      | 20,000 active         | Match volume drops 50%      |
| 120K matches/day   | 60K matches/day       | Treasury intake drops 50%   |
| Burns: 50M/month   | Burns: 25M/month      | But minting drops too       |
| Treasury: $2M      | Treasury: $1.8M       | Only $200K withdrawn (caps) |

**Result:** System survives. Backing ratio actually IMPROVES because supply burns from inactive decay while treasury holds steady. Price goes UP.

---

### Stress Test 2: All ELO 1800+ Players Sell Max Daily

| Metric                         | Value                         |
|--------------------------------|-------------------------------|
| ELO 1800+ players              | ~2,000 (5% of 40K)           |
| Max sell per player             | 5,000 SIM/day                |
| Max total sell volume           | 10,000,000 SIM/day           |
| At $0.017/SIM                   | $170,000 USDT demand         |
| Treasury daily cap (2%)        | $40,000/day                  |
| **Actual outflow**              | **$40,000/day** (cap binds)  |

**Result:** Cap holds. Even in worst case, treasury loses $40K/day. With $140K+/month from NFT sales and company SIM sales, treasury replenishes faster than it drains.

---

### Stress Test 3: NFT Sales Drop to Zero

| Before              | After              | Impact                          |
|---------------------|--------------------|---------------------------------|
| NFT revenue: $140K/m| NFT revenue: $0    | Treasury USDT inflow drops      |
| SIM burn from NFTs: 3M/m | Burn: 0      | Less burn pressure              |
| Company sale still active | Still active  | Still brings in USDT            |

**Result:** System still functions. Match fees + company sales + withdrawal taxes still feed treasury. NFT revenue is a bonus, not a dependency. Economy is **match-fee primary**.

---

## 17. Revenue Streams Summary

### Monthly Revenue Projections (at 40K active users)

| Revenue Source           | Monthly USDT       | Monthly SIM Burned  |
|--------------------------|--------------------|---------------------|
| Company SIM Sale         | ~$200,000          | 0 (mints new SIM)   |
| NFT Sales (USDT portion) | ~$140,000          | ~3,000,000          |
| DEX Fees (30% to treasury)| ~$15,000          | 0                   |
| Withdrawal Tax (5%)      | ~$10,000           | ~3,000,000 (buyback)|
| Match Fee Reserve (5%)   | 0 (SIM held)       | 0 (reserve)         |
| **TOTAL**                | **~$365,000/month**| **~6,000,000 SIM**  |

### Annual Revenue Projection

| Year | Users  | Monthly Revenue | Annual Revenue | Treasury Size |
|------|--------|-----------------|----------------|---------------|
| 1    | 100K   | ~$365,000       | ~$4,400,000    | ~$2,000,000   |
| 2    | 250K   | ~$800,000       | ~$9,600,000    | ~$5,000,000   |
| 3    | 500K   | ~$1,500,000     | ~$18,000,000   | ~$12,000,000  |

---

## 18. Key Ratios Cheat Sheet

| Ratio / Metric                      | Target Value       | Red Flag            |
|-------------------------------------|--------------------|---------------------|
| Burn-to-Mint ratio (monthly)        | > 1.5x             | < 0.8x              |
| Treasury backing ratio              | > 40%              | < 35% (auto-lock)   |
| % of players at ELO 1800+           | 3–7%               | > 15% (too easy)    |
| Daily treasury outflow vs inflow    | Outflow < 50% of inflow | Outflow > inflow |
| Active player retention (monthly)   | > 40%              | < 25%               |
| Company sale price vs DEX price     | Company ≥ DEX      | Company << DEX      |
| Avg SIM balance per active player   | 5,000–15,000 SIM   | > 50,000 (hoarding) |
| Leverage usage rate                 | 30–40%             | > 60% (too risky)   |

---

## Quick Reference — All Hard Numbers

| Parameter                      | Value                |
|--------------------------------|----------------------|
| SIM per new user               | 5,000                |
| Starting ELO                   | 1,000                |
| Beginner graduation            | ELO 1200 + 30 games  |
| Match stake (base)             | 100 SIM              |
| Match fee (Main Arena)         | 10% (5% burn + 5% reserve) |
| Match fee (Beginner Arena)     | 0%                   |
| Leverage max                   | 5x                   |
| Liquidation penalty            | 5% of remaining balance |
| NFT payment split              | 70% USDT / 30% SIM burned |
| Company sale price             | $0.02 per SIM        |
| Company sale daily cap         | 25,000 SIM           |
| DEX buy fee                    | 1%                   |
| DEX sell fee                   | 1%                   |
| DEX fee split                  | 70% LP / 30% treasury |
| Withdrawal tax                 | 10% (5% treasury + 5% buyback burn) |
| Daily sell cap (ELO 1800)      | 5,000 SIM            |
| Daily sell cap (ELO 2000+)     | 10,000 SIM           |
| Treasury daily outflow cap     | 2%                   |
| Treasury backing ratio lock    | 35%                  |
| DEX price floor                | $0.01                |
| Seasonal ELO reset             | -200 every 90 days   |
| Inactive wallet decay          | 2%/month after 90 days |
| Onboarding rate limit          | 50,000/week max      |
| Energy cap (base)              | 10                   |
| Energy regen (base)            | 1 per 3 hours        |
| Win streak forced graduation   | >70% over 20 matches |

---

> **Next steps for brainstorm:**  
> 1. Core game loop mechanics (how does a "trading match" work exactly?)  
> 2. Smart contract architecture (which contracts, what functions)  
> 3. Matchmaking algorithm (ELO-based pairing logic)  
> 4. Frontend economic dashboard (what players see)  
> 5. Investor pitch deck numbers  
>  
> Drop your game mechanic details and we build the core logic next. 🎯
