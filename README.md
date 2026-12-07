# ChurnShield

Churn intervention engine that intercepts cancellation requests in real-time. It scores churn risk, segments users, picks the best retention offer via a Thompson Sampling bandit, and writes a personalized message — all in one shot.

**Live demo:** https://churner-two.vercel.app

---

When a user hits cancel:

1. Behavioral features are pulled from Redis (engagement decay, login recency, feature adoption, payment reliability)
2. A GradientBoostingClassifier scores churn risk 0–1 and surfaces the top contributing factors
3. The user is classified into a segment (e.g. `price_sensitive`, `binge_cliff`, `guilt_churn`)
4. A Thompson Sampling bandit picks the offer with the best track record for that segment
5. A message is generated via Claude API, or falls back to hand-crafted templates if no key is set
6. The outcome (accepted / rejected) is recorded and the bandit updates its distributions

The bandit starts with no prior knowledge - Beta(1,1) for every segment-offer pair and converges over time toward whichever offers actually convert. No fixed exploration schedule, no manual tuning.

## Verticals

The same engine runs across 4 domains with different signals and segments per vertical:

| Vertical | Segments |
|----------|----------|
| B2B SaaS | price_sensitive, underutilizer, frustrated, disengaged, at_risk |
| Streaming | binge_cliff, passive_subscriber, content_mismatch, price_shopper, at_risk |
| Fitness | guilt_churn, plateau, hobbyist_cliff, seasonal_dropper, at_risk |
| Marketplace | bad_experience, frequency_decay, competitor_switch, promo_dependent, at_risk |

## Stack

| | |
|---|---|
| Backend | FastAPI + Python 3.11 |
| ML | scikit-learn GradientBoostingClassifier |
| Offer selection | Thompson Sampling (Beta-Bernoulli bandit) |
| Database | PostgreSQL |
| Cache / events | Redis sorted sets |
| LLM | Anthropic Claude API (optional) |
| Frontend | React + Vite + Tailwind + Recharts |
| Hosting | Vercel + Render |
