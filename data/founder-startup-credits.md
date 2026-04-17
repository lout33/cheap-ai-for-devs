# Founder + Startup AI Credits

> Seed dataset for the founder/startup credits section of **Cheap AI for Devs**.
>
> Verification rule: prefer official program pages as the main source of truth. Public amounts and requirements can vary by tier, geography, partner access, and application status.

Last updated: 2026-04-02

## Recommended Seed Entries

| Program | Type | Best For | Public Amount | Amount Confidence | Access Type | Friction Level | Generic Founder Friendly? | Key Requirements / Notes | When To Apply | When To Skip | Last Checked | Official Source |
|---|---|---|---:|---|---|---|---|---|---|---|---|---|
| AWS Activate Founders / Portfolio | Cloud + AI infra credits | Startups using Bedrock and AWS infra | $1,000 Founders; up to $100,000 Portfolio | high | open application / provider-linked | low for Founders, medium-high for Portfolio | yes for Founders | Startup under 10 years old, pre-Series B, working website; Portfolio requires AWS Activate Provider | Early, especially if bootstrapped or pre-seed | You already exhausted AWS credits or do not fit startup criteria | 2026-04-02 | https://aws.amazon.com/startups/lp/aws-activate-credits |
| Google for Startups Cloud Program | Cloud + AI credits | Gemini, Vertex AI, GCP infra | up to $2,000 Start; $100,000 Year 1 + up to $100,000 Year 2 Scale; up to $350,000 AI-first | high | open application / funding-gated by tier | low-medium for Start, medium-high for AI tier | yes for Start tier | Different tracks by stage; AI startup program is strongest for funded AI-first teams | Apply early if using Gemini/Vertex/GCP and especially if AI-first | You are not using GCP/Vertex enough to justify the effort | 2026-04-02 | https://cloud.google.com/startup/benefits |
| Microsoft for Startups | Cloud + Azure AI | Azure AI / Azure OpenAI / cloud infra | up to $150,000 | medium | application / startup ecosystem | medium | yes, but with review friction | Public signup exists; referral/investor network can help | If you want high upside and can handle some review friction | You need the simplest, fastest approval path | 2026-04-02 | https://www.microsoft.com/en-us/startups/ |
| Azure startup credit offer | Cloud credits | Very early builders new to Azure | $1,000 immediately; up to $5,000 total | high | new-customer application | low-medium | yes | Separate from larger startup ecosystem; extra verification for higher tier | If you are very early and just need starter Azure credits | You want a larger program and can access full startup ecosystem instead | 2026-04-02 | https://learn.microsoft.com/en-us/azure/signups/overview |
| DigitalOcean Startups | Cloud credits | Budget infra, AI-native startups | amount varies; 12 months of credits | low-medium | open application | medium | yes | Prioritizes AI-native startups; requires website, domain email, DO team account, ≤$10m raised | If your infra fits DO and you want simpler cloud economics | You need a clearly published large credit amount | 2026-04-02 | https://www.digitalocean.com/startups |
| Modal for Startups | GPU / AI workload credits | Teams running AI workloads without infra management | $500–$25,000 | high | application | medium | yes | New Modal customers; Seed to Series A or scaling startup paths | If GPU-heavy AI workloads are central to your product | You do not plan to use Modal as part of core infra | 2026-04-02 | https://modal.com/startups |
| Fireworks for Startups | Model / inference credits | Inference, fine-tuning, embeddings, GPU workloads | amount not public | low | application | high | no, usually not | For-profit, privately held, <5 years old, venture-backed with >$500k, not Series D+ | If you are VC-backed and already want Fireworks for model infra | You are bootstrapped or want predictable public amounts | 2026-04-02 | https://fireworks.ai/startups |
| Anthropic for Startups | Model credits | Claude-based startups | amount not public | low | VC-partner gated | high | no | Official program exists, but tied to partner-backed startups | If your VC is a partner and Claude is core to your product | You are a generic solo founder or unfunded startup | 2026-04-02 | https://claude.com/programs/startups |
| MongoDB for Startups | Data + AI stack credits | AI apps using Atlas / vector search / data layer | Atlas credits + Voyage AI tokens, amount not public | low | application | medium | yes | Early-stage, <7 years old, Series A or earlier, active website + LinkedIn | If Atlas/vector search is part of your stack | You do not need MongoDB in the stack | 2026-04-02 | https://www.mongodb.com/solutions/startups |
| OpenAI for Startups | Startup program / ecosystem | OpenAI-based builders | public amount unclear | low | program / watchlist | medium | unclear | Official startup page exists, but public credit amount is not clearly published | Track it and apply if product fit is strong | Do not headline it as a concrete public credit amount yet | 2026-04-02 | https://openai.com/startups |

## Suggested Tiers For Repo Display

### Tier 1 — strongest public-credit entries

- AWS Activate
- Google for Startups Cloud Program
- Microsoft for Startups
- Azure startup credit offer
- Modal for Startups

### Tier 2 — valuable but less transparent on amount

- DigitalOcean Startups
- Fireworks for Startups
- Anthropic for Startups
- MongoDB for Startups

### Tier 3 — watchlist

- OpenAI for Startups

## Suggested Extra Fields To Add Later

- `last_checked`
- `credit_amount_confidence`
- `geo_restrictions`
- `card_required`
- `accelerator_or_vc_required`
- `best_for`
- `notes_on_approval`

## Editorial Notes

- Public amount alone is not enough; the repo should clarify friction and eligibility.
- Programs tied to VC partners or startup ecosystems should be labeled clearly.
- Official pages should outrank perk aggregators as verification sources.

## Most Actionable Shortlist For README

For a generic founder, highlight these first:

1. **AWS Activate Founders**
2. **Google for Startups — Start tier**
3. **Microsoft for Startups**
4. **Azure startup credit offer**
5. **Modal for Startups**

Keep these as second-tier or gated opportunities:

- DigitalOcean Startups
- Fireworks for Startups
- Anthropic for Startups
- MongoDB for Startups
- OpenAI for Startups watchlist
