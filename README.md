# AI Video Credit Budgeting & Unit Economics

A transparent engineering reference for estimating real per-second video generation costs, retry burn rates, and credit rollover behavior before committing to paid AI video tiers.

## Runway Credit Burn Matrix (Per Second & Per 5s Clip)

| Model | Credit Rate | 5-Second Clip | 10-Second Clip | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Gen-4.5 / Gen-4** | 12 credits / sec | 60 credits | 120 credits | Highest fidelity, rapid budget burn on retries |
| **Gen-4 Turbo (Max)** | 5 credits / sec | 25 credits | 50 credits | Lowest cost tier on Max plan |
| **Gen-4 Turbo (Standard / Pro)** | ~6 credits / sec | ~30 credits | ~60 credits | Derived from pricing card monthly yield figures |

## Monthly Plan Yield & Cost Per Credit (Yearly vs. Monthly)

| Plan | Yearly Price | Monthly Price | Credits / Cycle | Cost / Credit (Yearly) | Gen-4.5 Yield / Cycle |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Free** | $0 | $0 | 125 (one-time) | Trial only | ~10.4 sec total (watermarked) |
| **Standard** | $12/mo | $15/mo | 625 | $0.0192 | 52 sec |
| **Pro** | $28/mo | $35/mo | 2,250 | $0.0124 | 187 sec |
| **Max** | $76/mo | $95/mo | 9,500 | $0.0080 | 791 sec |

## The Retry Burn Trap

Generating a single usable 5-second shot rarely succeeds on the first prompt:
* **10 prompt retries** on a 5-second Gen-4.5 clip consume **600 credits**.
* On the **Standard** plan (`625` monthly credits), ten retries consume **96%** of your entire billing allowance.
* Standard and Pro credits reset at the end of the billing cycle and do not roll over (only **Max** rolls over unused plan credits for one cycle).

## Credit Spend Waterfall

When multiple credit types exist on an account, spending follows this strict order:
1. Monthly plan allowance credits (expire on cycle reset, except Max 1-cycle rollover)
2. Rolled-over credits (Max only)
3. Purchased top-up packs ($0.01/credit, minimum 1,000 credits for $10, never expire, requires Standard or higher)

---

### Full Verified Documentation & Comparisons
* **Primary Runway Dossier:** [Runway Pricing, Credits & Limits Breakdown](https://smartremotegigs.com/software/runway-ml/)
* **Structured Video Prompts:** [Copyable Prompt Blocks for Kling, Runway, Luma & Pika](https://smartremotegigs.com/ai-prompts-for-video/)
* **Head-to-Head Comparison:** [Runway vs Pika Labs: Camera Control & Credit Costs](https://smartremotegigs.com/pika-labs-vs-runwayml-comparison/)
* **Free Alternatives:** [Best Free AI Video Generators & Watermark Rules](https://smartremotegigs.com/free-ai-video-generators/)
