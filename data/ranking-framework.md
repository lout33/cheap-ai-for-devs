# Ranking Framework

This file defines how **Cheap AI for Devs** should rank models, providers, tools, and startup-credit opportunities.

The key idea is simple:

> fast-moving social platforms tell us what users are trying and trusting right now
>
> official docs and benchmarks tell us whether the claim survives verification

Last updated: 2026-04-02

## Core principle

Do not rank on price alone.

Cheap AI for Devs should rank based on a combination of:

1. **community momentum**
2. **practical use reports**
3. **cost reality**
4. **quality sanity checks**
5. **trust and risk**

## The four evidence layers

### 1. Reddit and X = fast update layer

Use Reddit and X to detect:

- new models people actually switch to
- routing behavior
- token-burn complaints
- subscription fatigue
- trust decay
- startup-credit friction
- payment and billing pain

This is the best place to spot changes early.

### 2. Official docs = hard-rules layer

Use official pages to verify:

- price
- limits
- rate limits if public
- credit coverage
- eligibility
- exclusions

This prevents the repo from becoming rumor-driven.

### 3. Benchmarks = quality sanity layer

Use benchmarks to check whether a model that is trending is actually strong enough.

This should never be the only ranking input, but it stops the repo from overreacting to hype.

### 4. Repo judgment = final editorial layer

The repo should not blindly mirror social media.

It should synthesize the evidence into a useful ranking for real builders.

## What should move something up the ranking

### Strong positive signals

Move a model, provider, or tool **up** when several of these happen at once:

- multiple Reddit threads describe it as a real default or fallback
- multiple X builders show real usage, not just announcement hype
- users describe concrete workflow wins
- users describe better price-to-output value
- users say it is “good enough” for daily throughput
- users are switching to it from a more expensive default
- official pricing is clearly attractive
- benchmark signals are at least directionally supportive

Extra strong up-signals from Reddit/X:

- explicit “daily driver” language
- explicit switching posts with a concrete reason
- shipped-output bragging tied to the tool/model
- repeated reports that a premium tier removed friction instead of just sounding better on paper

## What should move something down the ranking

### Strong negative signals

Move a model, provider, or tool **down** when several of these happen at once:

- repeated reports of trust failure
- repeated reports of token inefficiency / excessive verbosity
- repeated quota or hidden-limit complaints
- users say it is only good for narrow tasks, despite hype
- billing or pricing surprises show up repeatedly
- the social signal is mostly marketing or launch excitement with weak real-user follow-through

Extra strong down-signals from Reddit/X:

- repeated quota pain in unchanged workflows
- repeated trust-decay language such as “silent nerf”, “unreliable”, or “can’t trust it anymore”
- repeated token-burn or hidden-overhead complaints
- same-day switching away after a bad experience

## What should move something to watchlist status

Put a model or tool on **watchlist** when:

- X excitement is strong but Reddit use reports are still thin
- benchmark performance is promising but real workflow evidence is weak
- pricing looks attractive but trust concerns are unresolved
- there is a surge of free access / temporary availability that may not last
- users are experimenting, but no stable pattern has formed yet

Extra watchlist signals from Reddit/X:

- strong launch-day hype but thin long-session use reports
- fallback usage without real primary adoption
- excitement driven mainly by announcements or insiders rather than ordinary builders

## Ranking buckets

The repo should avoid pretending that one model is “best” in every sense.

Use buckets instead.

### Recommended buckets for models/providers

- **throughput picks** — cheap enough for daily work, good enough to use heavily
- **judgment picks** — more expensive, but trusted for hard reasoning, debugging, and review
- **speed picks** — latency-sensitive and throughput-efficient
- **specialist picks** — embeddings, rerank, retrieval, etc.
- **watchlist** — promising, trending, but not yet proven enough

### Recommended buckets for credits

- **most actionable** — generic founders can realistically pursue them
- **high-upside but gated** — large value, but harder access
- **coverage-risky** — worth noting, but easy to misunderstand
- **watchlist** — interesting, but details are too unclear to headline yet

## Ranking dimensions

Use the following dimensions when scoring any entry.

### A. Community momentum

Questions:

- are people actually switching to it?
- are multiple people describing the same use case?
- are users recommending it as a default, fallback, or specialist?

Signals:

- repeated raw phrases in Reddit/X
- repeated fallback/routing behavior
- strong builder usage posts
- explicit switching posts
- daily-driver language
- shipped-output posts

### B. Practical usefulness

Questions:

- what kind of work is it actually good for?
- does it help with throughput or judgment?
- do users describe it as easy to trust?

Signals:

- “good enough” reports
- planning vs execution role
- trust or instruction-following language
- long-session coherence reports
- repeat-use / real-project reports

### C. Cost reality

Questions:

- is the pricing actually cheap?
- does token burn erase the price advantage?
- do quotas or subscriptions make it less attractive in practice?

Signals:

- official pricing
- Reddit/X token-burn complaints
- quota / stacked-subscription pain
- hidden-overhead complaints
- “one prompt ate a huge chunk” style complaints

### D. Quality sanity

Questions:

- do benchmarks support the basic quality claim?
- is it actually strong enough for the category it is being ranked in?

Signals:

- Artificial Analysis
- Arena Code / Text / Search
- SWE-bench Verified
- Terminal-Bench
- LiveCodeBench
- MTEB

### E. Trust and risk

Questions:

- do users trust it?
- are there recurring privacy, billing, or reliability concerns?
- is the excitement likely to last?

Signals:

- trust complaints
- billing surprises
- marketplace / partner-model confusion
- localization / payment friction
- silent-change / silent-nerf complaints
- explicit switching away because trust broke

## Suggested scoring model

Use a lightweight editorial score out of 5 for each dimension:

- **community momentum**
- **practical usefulness**
- **cost reality**
- **quality sanity**
- **trust and risk**

Then compute a final editorial score.

Example weights:

- community momentum: **20%**
- practical usefulness: **25%**
- cost reality: **20%**
- quality sanity: **20%**
- trust and risk: **15%**

This weighting keeps the repo community-informed, but prevents hype from dominating.

## Weekly and monthly movement rules

### Weekly up-signals

Consider moving something up within a week if you see:

- 3+ independent switching or adoption posts with concrete reasons
- repeated daily-driver language
- repeated shipped-output posts tied to the same tool/model

### Weekly down-signals

Consider moving something down within a week if you see:

- 3+ credible token-burn or rate-limit complaints
- repeated reliability/trust complaints
- users explicitly switching away because the same workflow became worse

### Weekly watchlist signals

Keep something on watchlist when:

- hype is strong but real adoption is still thin
- users are testing it but not switching to it
- it is mostly described as a fallback

### Monthly promotion rules

Promote more confidently when:

- launch hype converts into repeat daily-driver language
- shipped-output posts keep appearing
- Reddit and X both show stable adoption

### Monthly demotion rules

Demote more confidently when:

- quota pain persists beyond a short flare-up
- trust-decay complaints remain strong
- premium plans stop removing the pain they were meant to solve

## Scoring rules of thumb

### Throughput picks

To rank highly as a throughput pick, something should be:

- cheap enough to use heavily
- repeatedly described as “good enough” for real work
- trusted for scoped, low-risk tasks
- not destroyed by token inefficiency
- repeatedly used as a daily driver or default workflow tool

### Judgment picks

To rank highly as a judgment pick, something should be:

- repeatedly trusted for planning, debugging, and review
- strong enough on benchmarks or broad user confidence
- expensive, but justified for ambiguous or hard work

### Watchlist-specific rule

Something should stay on watchlist if it is impressive, but still missing one of:

- stable daily use
- clear repeat switching behavior
- trust under long-session or real-project conditions

### Credits

To rank highly as a credit program, it should be:

- actually accessible to the target founder
- clear enough about coverage
- worth the effort to apply
- not likely to surprise the user later with exclusions

## Ranking labels

Each ranked item should carry a status label.

Recommended labels:

- **proven** — strong repeated community signal + verified docs/quality support
- **rising** — strong current momentum, but still early
- **watchlist** — interesting, but not stable enough yet
- **high-risk** — useful, but trust/billing/coverage issues matter
- **declining** — still relevant, but sentiment and value are weakening

## Best social signals to track every week

### Reddit

Track:

- daily-driver language
- quota pain in unchanged workflows
- “worth paying more” logic
- fallback/routing behavior
- long-session coherence comments
- “good enough” language tied to low-risk work

### X

Track:

- switching posts
- shipped-output bragging
- token-burn complaints
- routing / rotation language
- launch hype vs post-launch stickiness
- trust and reliability complaints

## Update cadence

### Weekly

Use Reddit and X to check:

- what people are switching to this week
- what new model suddenly looks good
- what pricing or quota complaints are flaring up
- what startup-credit confusion or coverage complaints appeared

### Monthly

Re-rank with:

- official pricing confirmation
- benchmark sanity checks
- updated editorial labels

### Quarterly

Revisit the ranking framework itself.

If users are clearly valuing different things, the framework should change.

## What should never happen

- ranking purely on hype
- ranking purely on benchmarks
- ranking purely on official pricing
- treating one viral post as consensus
- promoting credit programs without coverage caveats

## The most important editorial rule

The repo should not ask:

> what is the best model?

It should ask:

> what is the best value for this kind of work, with this level of trust, at this moment?

That question is what makes the repo useful.
