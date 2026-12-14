# VideoGen AI Review: What a Minute of Video Really Costs, Whether You Can Get a Refund, and Which Plan Is Worth Paying For (Credit Math, Billing Risks, and How It Compares)

VideoGen costs $29, $59 or $149 per user per month, or $19, $39 and $99 on annual billing, and the sticker is the smallest part of the decision. The real cost lives in its credit system. The same 60 seconds of video can burn 300 credits or 6,000 depending on quality settings, plan credits reset to zero every month, and the terms of service make every purchase non-refundable. The product itself is capable and the workflows are mature. The problems, judging by recent user reviews, cluster around billing, cancellation and support.

My recommendation, after going through the pricing page, the public rate card, the help center and recent Trustpilot reviews, is simple: start with Pro on monthly billing, run one real project through it, and only consider annual billing or a higher tier once you know the output works for you.

> **Most readers should start with Pro at $29/month, paid monthly.** That covers roughly six minutes of generative video or 37 minutes of still-image video each month, enough for blog-to-video explainers and short social ads. Stay monthly, because there are no refunds and annual billing is one large non-refundable charge. 👉 [Compare VideoGen's plans and current prices](https://videogen.io/pricing?fp_ref=cash)

## The three plans, side by side

VideoGen's pricing page currently shows three tiers, all priced per user, with annual billing discounted up to 34%. The minute figures are VideoGen's own estimates at Standard quality.

| Plan | Monthly | Annual (per month) | Credits / month | What that roughly buys | Link |
| --- | --- | --- | --- | --- | --- |
| Pro | $29 | $19 | 6,000 | ~6 min generative, ~7 min AI avatar, or ~37 min still-image video; 15 GB storage | [Get Pro](https://videogen.io/pricing?fp_ref=cash) |
| Advanced | $59 | $39 | 18,000 | ~20 min generative, ~23 min avatar, or ~112 min still-image; 100 GB; Max quality (Seedance 2.5, GPT 6 Astra) | [Get Advanced](https://videogen.io/pricing?fp_ref=cash) |
| Ultra | $149 | $99 | 60,000 | ~69 min generative, ~78 min avatar, or ~375 min still-image; 2 TB; Max quality | [Get Ultra](https://videogen.io/pricing?fp_ref=cash) |

Three things the table doesn't show:

- **Extra credits cost $1 per 100**, sold in packs from 2,000 to 100,000. Bought credits roll over and never expire. Plan credits reset monthly, so a quiet month is money gone.
- **There's no full free tier on the pricing page.** The help center describes a Free plan with 1 GB storage and a small credit allowance, and the site invites you to make a first video free, but exporting a finished video requires a paid plan.
- **Rates move.** In October 2026, VideoGen raised motion graphics from 30 to 100 credits, and in early November its API page still listed a price that disagreed with the pricing page. Recheck the numbers at checkout.

Per-seat pricing also adds up: three Advanced seats on annual billing run $117 a month.

## What a minute of video actually costs

VideoGen publishes a public rate card, which is more transparency than most competitors offer, and it changes how you should budget. AI video is billed per second by quality tier: 5 credits (Low), 10 (Standard), 50 (High) or 100 (Max). AI avatars use the same ladder, AI images cost 2.5 to 100 credits depending on tier, and agent messages are billed by token.

At Standard, a 60-second generated clip costs 600 credits, about $6 at the top-up price. VideoGen's own plan arithmetic implies more in practice: 6,000 Pro credits are advertised as "about 6 minutes" of generative video, roughly 1,000 credits a minute, or $10 at top-up rates. Budget against the second number.

Quality is where bills explode. High costs five times Standard per second, so one High-quality minute is 3,000 credits, and two of them would drain a Pro month entirely. Max costs 100 credits a second, meaning a single minute equals Pro's whole monthly allowance, and it's only available on Advanced and above anyway.

The playbook that follows from these numbers:

1. Draft at Low or Standard, then re-render only the final shots at a higher tier.
2. Use still-image scenes wherever motion adds nothing; images cost 5 credits each at Standard.
3. Export at 1080p, which is free. 4K costs 2 credits per second.
4. When usage spikes, buy extra credits instead of upgrading, because purchased credits roll over and plan credits don't.

👉 [Check the rate card against the plan estimates on VideoGen's pricing page](https://videogen.io/pricing?fp_ref=cash)

## Billing, cancellation and the Trustpilot record

Trustpilot is where the reputation problem shows up in numbers. As of a November 16, 2026 snapshot, VideoGen's profile showed a 2.7 out of 5 ("Poor") from 108 reviews, with 55% five-star and 35% one-star. Only 12 reviews had come in over the previous 12 months, and half of the 20 most recent one-star reviews were posted between January and July 2026. Trustpilot's badge also noted that the company hadn't replied to negative reviews.

Of those recent one-star reviews, roughly 12 described billing, cancellation or refund trouble: charges continuing after cancellation, hard-to-find cancel flows, refused refunds. About 9 complained about support, describing chatbot loops and unanswered emails. Around 7 covered product bugs such as failed downloads and repetitive output, and a few people couldn't work out where their credits went. Some called the service a scam; that's their word, not a verified finding, but a dozen similar billing reports deserve weight. Positive reviews, for balance, tend to praise the interface and speed. The smaller sites tell a thinner story: Capterra showed 1.2 from five reviews, Product Hunt 3.3 from four older ones. One November 2026 review scored VideoGen 7.5/10 and summed it up as a capable product held back by its billing reputation.

The mechanics behind those complaints matter before you pay. The terms of service state that all purchases are non-refundable. You can cancel anytime without a fee, and cancellation takes effect at the end of the current billing period, with no refund for unused time. Subscriptions auto-renew by default, and a failed payment doesn't count as a cancellation; the system may retry the charge. Automatic credit top-ups can also be enabled by default, which quietly raises your bill. Check that setting the day you sign up.

To cancel: sign in at the app, open Settings, then Billing, click the three-dot menu next to your plan, and choose Cancel subscription. Plan credits vanish when the subscription ends, though purchased credits stay. Storage drops to the free plan's 1 GB, and media above that limit may be permanently removed, so export anything you care about before cancelling.

## What the product does, and what the output looks like

VideoGen started as a script-to-video tool and has widened considerably. You can begin from a script, a one-line idea, a slide deck, a voiceover, a storyboard, an existing URL or a blank editor, and the platform assembles visuals, captions and narration. There are 200+ voices across 50+ languages, or you can record your own and let it trim pauses and filler words. You can save reusable actors, products, locations and props, reference them with @ in prompts, and import a brand kit (logo, colors, fonts) from a URL. Every paid tier includes API, MCP, SDKs, CLI, webhooks, Zapier, n8n, Pipedream, Make, a Premiere Pro integration and a ChatGPT plugin, which is unusual at the $29 tier. Team workspaces share one credit pool, and agent messages are billed per token.

Generated clips come from a pool of third-party models that VideoGen routes based on its own evaluations, so results vary run to run. The changelog is active: version 4.5 in early November added video-to-video restyling and Zapier automations. October's Model 1, which generates up to ten minutes of video with sound from one prompt, is in a limited partner release with an invisible watermark. VideoGen says Model 1 costs "50%+ less" than comparable models, but that's an internal figure and independent benchmarks are still pending, so don't treat it as a reason to buy yet. The company's claim of 5 million users is likewise a vendor claim.

On output quality, a February 2026 hands-on review by Cybernews found that long scripts produced overlong videos padded with random stock footage, and the voiceover sounded noticeably AI-generated, though short ad-style scripts were usable for social. The same review credited VideoGen with speed, a simple idea-to-video flow, and exports in multiple aspect ratios up to 4K. A July 2026 review published by a competing AI video platform called the output "fast but shallow," closer to a structured draft than a finished product, and flagged that VideoGen follows source content too literally about what to emphasize or cut. Given that source's conflict of interest, treat it as one data point. But it matches the general pattern across reviews: a fast first draft that still needs a human edit before publishing. 👉 [See VideoGen's script-to-video workflows](https://videogen.io/ai-video-generator?fp_ref=cash)

## Who should pay for VideoGen, and who should look elsewhere

**Pro, monthly ($29), is right for the content marketer** turning blog posts into narrated explainers. Still-image video is the cheapest format by far, and Pro's allowance covers about 37 minutes a month, so four five-minute explainers fit comfortably. Ad testing fits too: a 30-second Standard generative clip costs 300 credits at the rate card, so three variants plus images stay inside Pro.

**Advanced ($59 monthly) makes sense** if you need Max-quality models or roughly 20 minutes of generative footage a month. Remember that Max pricing changes the math completely.

**Ultra ($149 monthly) is for training teams** producing long avatar video. An hour of Standard AI avatar video runs about 36,000 credits, which Advanced's 18,000 can't cover.

**Skip it if** you want lots of polished, high-quality generative footage (the per-minute cost climbs steeply and visual consistency is the softest part of the product), if refund protection is non-negotiable for you, or if your core need is avatar-led presenter and translation video, where HeyGen is more specialized. 👉 [Test Pro on one real project this month](https://videogen.io/pricing?fp_ref=cash)

## How it compares

A recent SaaSPic comparison scored VideoGen 6.6, against 6.8 for InVideo, 7.3 for Fliki and 8.0 for HeyGen. The differences that actually matter for a purchase:

| Tool | Starting price | Free plan | Best for |
| --- | --- | --- | --- |
| InVideo | $20/mo | Yes | Editing your own footage with AI-generated shots |
| Fliki | $28/mo | Free forever | Voiceover-led videos from scripts and blog posts (300 voices, 80+ languages) |
| HeyGen | $29/mo | 3 watermarked videos/mo | Avatar-led presenter and translation videos |

One detail worth weighing: VideoGen's terms make all purchases non-refundable, while InVideo's terms allow refunds on unused plans within seven days. If you want an exit ramp, that's a real difference. VideoGen's counterargument is breadth: it covers script-to-video editing, generative clips and avatar work in one editor, and it's the only one here putting API and MCP access on its cheapest paid plan.

## Before you click buy

The selection rule in one pass: mostly still-image explainers, slide videos and scripted social clips → Pro, monthly. Need Max quality or around 20 minutes of generative footage → Advanced, still monthly. Long avatar-based training series → Ultra. And don't buy annual until you've completed at least one real project on a monthly plan, because the terms give you nothing back if you change your mind.

Two things to do the day you sign up. First, find the automatic top-up setting and turn it off if you don't want surprise charges. Second, locate the cancellation path now (Settings → Billing → three-dot menu next to your plan) and export any project you'd hate to lose, since storage drops to 1 GB on the free plan and excess media may be removed. 👉 [Pick your plan on VideoGen's pricing page](https://videogen.io/pricing?fp_ref=cash)
