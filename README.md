# Runpod coupon code: does a working one exist? How new users actually get $5–$500 in credits (plus startup credits and current GPU prices)

There is no working public Runpod coupon code right now. Runpod's own documentation and help center list no promo code and no free trial as of late November 2026, and a discount-code tracker that has monitored the platform continuously for the past two years reports zero active or historical codes for it. The checkout page does have a promo code field, but Runpod doesn't publicly issue codes to fill it with, so for individual signups that field stays empty.

What does exist is an official new-user credit tied to a referral link: sign up with Google, load at least $10 onto the account, and a random bonus credit between $5 and $500 lands in your wallet (a fixed $5 if you're in Europe). That's the only signup credit available to individuals, and it requires no code entry.

> **Fast answer:** skip the coupon hunt and use the official referral bonus. Sign up with Google SSO through a referral link, load $10, and get a $5–$500 credit (about 96% of new users get $10 or less; Europe gets a flat $5). Credits expire 90 days after they land.
>
> 👉 [Sign up through the referral link and claim the new-user credit](https://runpod.io?ref=9vs4cwnv)

## Why the coupon codes you'll find are almost certainly dead

Runpod (the GPU cloud for AI workloads: training, fine-tuning, inference, via interactive Pods and Serverless endpoints) has no history of public discount codes. The evidence lines up from three independent directions:

- **Official sources list nothing.** Runpod's docs and help center, checked in late November 2026, mention no public promo code and no free trial. The referral bonus is the only signup credit for individuals.
- **One tracker has zero codes on record.** SimplyCodes states it has tracked zero active or historical codes for Runpod across the past two years, and points to the referral program, the startup program, and enterprise pricing as the actual savings channels.
- **Aggregator data says the same thing, reluctantly.** Wethrift's Runpod page admits there's "a low chance you'll find a working coupon code right now," reports zero new codes in the last 30 days, dates the last possibly-working code three weeks back, and puts the typical code lifespan around 30 days.

That same wethrift page does list a code, 41U3ZURX, labeled "20% off GPU Cloud Platform," plus a hidden "$10 free credit" code. Treat both as unverified. The page itself hedges that "nothing's a sure thing," nothing official corroborates either code, and they directly contradict the official "no public codes" position. **Don't register an account or load money just to test an aggregator code.** At best you waste ten minutes; at worst you've funded an account you didn't need.

## The credit that actually exists: the referral bonus, and its exact rules

The official referral program pays new users in account credits. The rules, from Runpod's referral documentation checked in December 2026:

- **Sign up through a referral link using Google SSO.** Runpod's docs say users who register any other way are not eligible, even if they later use the same email.
- **Load at least $10** the first time you fund the wallet. The docs say "load"; the program page sometimes says "spend $10." The safest reading is adding $10 to your balance.
- **New account, new email.** An email previously associated with a Runpod account doesn't qualify, and that includes deleted accounts. No repeats.
- **Credits expire 90 days after they land** and can't be transferred. They're service credits for compute, not cash, not a deposit refund, not withdrawable.
- Non-European users get a random bonus of $5–$500. European users get a fixed $5.

The signup sequence itself is short:

1. Open the referral link in one browser, before creating the account.
2. Choose Google SSO and the Google profile you intend to keep using.
3. Complete account setup and confirm the referral applied.
4. Load at least $10 onto the new account.
5. Check the credited bonus before planning any workload.

👉 [Start the qualifying signup through the referral link](https://runpod.io?ref=9vs4cwnv)

### Signup mistakes that quietly void the bonus

This is where most people lose the credit, and Runpod's help center is blunt about it:

- **Enter through the console signup URL, not the main site.** The referral docs say to use the console sign-up link rather than typing runpod.io into the address bar, so the referral actually reaches the console.
- **The referral lives in your browser cookies.** Switching browsers or devices, clearing or blocking cookies, or having clicked a different referral link earlier can all drop it. Stay in one browser until the account exists.
- **The referral can't be changed after signup.** If it didn't apply, contact Runpod support before funding the account, since the deposit itself doesn't fix eligibility.
- **No self-referrals.** Referring yourself or manipulating the program can get the account suspended.

## Is the $500 real? What the distribution actually looks like

The $500 figure is real as a ceiling, and misleading as an expectation. Runpod says most new users get $5 and about 96% get $10 or less. Community posts describing the program mention the same four-value structure ($5, $10, $50, $500), and commenters most often report landing the $5 outcome.

So budget for $5. At current prices that's still enough to run a real test workload, and if a larger amount lands, treat it as a surprise rather than a plan. The person sharing a referral link also earns credits based on referred users' spending, which is why these links are everywhere; that doesn't change what you get.

## What the credits are worth at current GPU prices

Runpod bills by usage with no plans or subscriptions, so credits translate directly into GPU hours. On-demand list prices as of December 13, 2026 (per GPU-hour; prices move hourly, so treat these as a snapshot and confirm on the billing page):

| GPU | On-demand list price | What a $5 credit roughly buys |
| --- | --- | --- |
| H100 PCIe | $2.89 | ~1.7 hours |
| RTX 5090 | $1.39 | ~3.6 hours |
| RTX 4090 | $0.89 | ~5.6 hours |

Storage is billed separately from GPU time. Three limits worth knowing before you spend the credit:

- **Pods don't support Windows environments, Docker Compose, or UDP connections.** Confirm your stack fits before deploying.
- **Temporary container storage is lost** when a Pod's resources change or the Pod terminates. Keep your own copies of anything that matters.
- **Serverless workers have startup and idle periods** that aren't always free. Check the timeout and billing rules before assuming idle time costs nothing.

The 90-day expiry fits most side projects, but don't stockpile: a credit that sits unused past day 90 is worth exactly zero. A small test job on a cheaper GPU first is a better use of the bonus than immediately renting the largest card available.

👉 [Create your account through the referral link and qualify for the new-user credit](https://runpod.io?ref=9vs4cwnv)

## If the referral bonus isn't enough: startup credits and enterprise pricing

Two official channels pay out much more than $5, with bigger gates.

**Runpod Startup Program.** Credit amounts scale with funding raised, and Runpod may verify it:

| Tier | Who qualifies | Credits | Expiry |
| --- | --- | --- | --- |
| Starter | Raised under $1M | $1,000 | 1 year |
| Venture | Portfolio company of a verified VC (currently a16z, Neo, South Park Commons), raised under $5M | $5,000 | 1 year |
| Growth Track | Raised over $5M | +$10,000 on a $25K spend commitment; +$25,000 on a $50K commitment | 1 year |

Applications use a company email and don't require an existing Runpod account. Approved Starter startups receive a credit code by email, redeemed on the billing page, which makes this the one place Runpod actually issues codes. Credits work across Pods, Serverless, Clusters, and Storage.

**Enterprise pricing.** Teams with sustained high volume can negotiate custom rates directly by emailing sales@runpod.io. Bringing a concrete monthly GPU-hour estimate gives them something to price against.

If you're flexible on provider and just want the cheapest GPU hour, here's how the alternatives compare (information only; none of them has a public promo code either):

| Provider | Public promo code | New-user credit | Startup credits |
| --- | --- | --- | --- |
| Vast.ai | None | None | Up to $2,500 by application |
| Lium | None listed | $5 sign-up credit when enabled, once per IP | Research/startup credits by application, expire within 90 days |
| Novita AI | None listed | $10 in LLM API credits via a friend's invite, both sides | None listed |
| Massed Compute | None found | None listed | Not listed |

For price context on the same December 13 readings: the lowest RTX 4090 listings ran about $0.27/hour on Vast.ai's marketplace, with the RTX 5090 from roughly $0.56, though typical prices sit higher and fluctuate hourly. Cheap marketplace listings trade convenience and reliability for price, which matters more the longer your job runs.

## Which route fits you

- **Individual developer or student wanting a first credit:** referral link + Google SSO + first $10 load. Expect $5, use it within 90 days, start with a small test job on a cheaper GPU.
- **Building a startup:** apply to the Startup Program before spending anything. $1K–$5K is on the table depending on funding, and no Runpod account is needed to apply.
- **Running sustained high volume:** email sales@runpod.io instead of hunting codes.
- **Just looking for a code to paste at checkout:** there isn't one. Don't fund an account to test an aggregator's 20%-off claim.

One last check before you commit money anywhere: confirm the referral bonus actually showed up in your account after the $10 load, and keep the confirmation along with the link you used in case you need support.

👉 [Sign up through the referral link and get your new-user credit](https://runpod.io?ref=9vs4cwnv)
