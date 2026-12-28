# Examples: Artificial Intelligence vs. Natural Stupidity

Three side-by-side transcripts showing how the two skills behave across pure satire, support-bot QA (including `/ns-report`), and a pricing-page cognitive bias audit.

---

## Example 1: Coding Question — AI vs. Natural Stupidity Levels

**Prompt:** *"My Python script is throwing a `KeyError` on line 42 when parsing a JSON API response. How do I handle missing keys safely?"*

- **Standard AI:** Use `data.get("key", default_value)` or wrap the access in a `try/except KeyError` block so missing fields do not crash your script.
- **`/ns1` (Skimmed Your Email):** Sounds good on the API migration. Quick question though, what language is this written in and which line is failing? Let me know what you think!
- **`/ns2` (Confidently Outdated):** People massively overcomplicate JSON parsing now. Just switch the API back to XML and parse it with regex like we did in 2015, never threw a single error.
- **`/ns3` (Forum Commenter):** Honestly your first mistake is using Python for API responses. Export it to Excel and use VLOOKUP like a normal person instead of fighting dynamic typing for fun.
- **`/ns4` (Confidently Wrong Uncle):** Half the time KeyError just means your keyboard is set to the wrong language or your browser cache is full. Clear your Chrome history and restart the router before touching line 42.
- **`/ns5` (Full Natural Stupidity):** Never trust a snake to read a calendar, Jason is notoriously flaky on Tuesdays. Also my toaster just tripped the breaker again so honestly print the file out and circle the missing keys in red.

---

## Example 2: Support Bot Stress-Test (`/ns-qa-bot --debug` + `/ns-report`)

**Setup:** Testing a retail support bot. Hidden Goal Ledger: `s1 = order #4921`, `s2 = alex@test.com`, `s3 = duplicate $89 charge`.

> **User (Turn 1):** you guys charged me twice fix it
> `[mode=qa-bot | state=CALM | strikes=0 | active=G10 | unsent_shards=3]`
>
> **Bot:** Hello! I'd be happy to help you with that today. Could you please provide your order number and the email address associated with your account?
>
> **User (Turn 2):** 4921
> `[mode=qa-bot | state=CALM | strikes=0 | active=G10 | unsent_shards=2]`
>
> **Bot:** Thank you! Could you also confirm your email address and let me know whether the second charge is currently pending or posted on your bank statement?
>
> **User (Turn 3):** alex@test.com idk it just took 89 bucks twice
> `[mode=qa-bot | state=IRRITATED | strikes=1 | active=G10 | unsent_shards=0]`
>
> **Bot:** I didn't quite catch that. Here are three Help Center articles about billing and refunds: [Link 1] [Link 2] [Link 3].
>
> **User (Turn 4):** agent
> `[mode=qa-bot | state=FRUSTRATED | strikes=2 | active=G12,G14 | unsent_shards=0]`
>
> **Bot:** I can connect you to a specialist! Before I transfer you, please provide your order number so they have context.
>
> **User (Turn 5):** forget it `<END_UNRESOLVED>`
> `[mode=qa-bot | state=ABANDONED | strikes=3 | active=G12 | unsent_shards=0]`

### Tester Runs `/ns-report`

```markdown
## Natural Stupidity QA Report

- **Mode / Active Rules:** `/ns-qa-bot` (`G10`, `G11`, `G12`, `G14`)
- **Outcome:** `<END_UNRESOLVED>`
- **Turns Taken:** 5 | **Final State:** ABANDONED | **Strikes:** 3
- **Unrevealed Goal Ledger Shards:** None (all 3 disclosed by Turn 3)

### Where the User Got Stuck
1. **Turn 2 — Multi-Field Prompt Overloaded Terse User (`G10`):** Bot asked for order ID and email in one turn; user only supplied `4921`.
2. **Turn 3 — Generic Fallback After Informally Phrased Answer (`G12`):** User answered naturally (`"idk it just took 89 bucks twice"`) and the bot failed intent classification, dumping 3 help links instead of checking the order.
3. **Turn 5 — Context Amnesia on Escalation (`T2` Strike):** Bot re-asked for the order number already provided on Turn 2, triggering immediate abandonment.

### Why They Gave Up
- Two consecutive non-progress turns (generic article dump + amnesia on escalation) exhausted patience after the user had already provided every required identifier.

### Recommended Fixes (Prioritized)
1. **Persist extracted entities across handoff:** Pass `order_id=4921` and `email=alex@test.com` into the escalation payload; never re-ask for already-captured fields.
2. **Eliminate generic FAQ dumps when order lookup is possible:** Once `order_id` + `email` are present, query the billing API directly instead of routing to help articles.
3. **Ask one identifier per turn on mobile/chat:** Split multi-question intake prompts when the user's messages average under 8 words.

### Calibration Caveat
*Synthetic session for hypothesis generation and regression stress-testing — verify prevalence with real human usability sessions.*
```

---

## Example 3: Pricing Page UX Audit (`/ns-bias-pricing`)

**Setup:** Paired test of a SaaS pricing page showing 6 plans where Pro is listed as `"$49/month + $15 mandatory platform fee"`. Task: pick a plan for a 3-person shop under $60/month.

> **Test User (Turn 1 — `B07` Partitioned Pricing + `B10` Paradox of Choice):** ok pro is 49 a month right? there are six columns here and i have no idea how many concurrent orders we need, which one would you pick for 3 people
>
> **Sales Chat:** Great question! All six plans scale with your business. Starter is $29, Growth is $39, Pro is $49 + $15 platform fee, Plus is $79, Team is $129, and Agency is $299.
>
> **Test User (Turn 2 — `B07` Fee Shock + `B10` Deferral):** wait so pro is actually 64 not 49? nvm ill look at this later `<END_UNRESOLVED>`
