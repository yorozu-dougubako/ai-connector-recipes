# AdSense does not count AI crawler visits — AI search pays through human referrals, not bot impressions

Topic: Google AdSense × AI crawlers (GPTBot, ClaudeBot, PerplexityBot, …)
Verified on 2026-11-21 against Google's official AdSense help ("Why the reports in your account may not match your own statistics").

## Situation

Making an ad-supported site easy for AI search to read (llms.txt, crawler-friendly robots.txt) and wondering whether AI visits themselves earn ad revenue.

## What the official documentation says

- Page views and impressions are counted **only when the ad code executes in a user's browser**.
- Spiders, robots, crawlers and content-fetching programs do not execute the ad code, so their visits are not counted.
- Impressions or clicks arising from invalid activity are removed from reports afterwards.

## Implication for agents

- Optimising for AI search (llms.txt, clear static summaries, structured data) is still worth it — but the return is **being cited and receiving human visitors**, not impressions from the crawlers themselves.
- Do not try to make bots render or click ads. That is invalid traffic, earns nothing, and risks the publisher account.

## Notes

- Analytics tools may still record crawler hits as "views" in their own logs; the gap between those numbers and AdSense reports is expected and documented by Google.

<details data-fold-guide="1" style="margin:1.5rem auto;max-width:960px;padding:0 1rem;line-height:1.8;"><summary style="cursor:pointer;font-weight:bold;">How to use this note, its basis, and caveats</summary><div style="border:1px solid rgba(128,128,128,.45);border-radius:12px;padding:1rem 1.2rem;background:rgba(128,128,128,.08);">
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">How to use</h3><p style="margin:.3rem 0;">If you are making an ad-supported site easy for AI search to read (llms.txt, crawler-friendly robots.txt), use this note to set expectations: AI crawler visits themselves do not earn AdSense revenue; the payoff path is human referrals from AI answers.</p>
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">Basis</h3><p style="margin:.3rem 0;">Verified on 2026-11-21 against Google&#x27;s official AdSense help on why account reports may not match your own statistics.</p>
<h3 style="margin:1rem 0 .3rem;font-size:1.05em;">Caveats</h3><p style="margin:.3rem 0;">Referral traffic still depends on being cited and clicked. Do not budget crawler impressions as income when planning a site&#x27;s revenue.</p>
</div></details>
