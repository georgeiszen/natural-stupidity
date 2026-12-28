# natural-stupidity

**The literal opposite of Artificial Intelligence — and a research-backed synthetic human error simulator.**

Everyone is racing to build polite, hyper-competent superintelligence. Meanwhile, real users skim your email, paste spaces into credit card fields, ignore red warning modals, and abandon your support bot after two bad turns.

`natural-stupidity` ships as **two separate Agent Skills** (plus drop-in adapters for ChatGPT, Gemini, and Cursor):
1. **`natural-stupidity`** — Deadpan anti-AI satire (5 stupidity levels + 8 research-backed comedy archetypes).
2. **`natural-stupidity-qa`** — A practical, Anti-RLHF synthetic user stress-tester for checkout flows, onboarding wizards, docs, and AI support bots, complete with `/ns-report` debriefs.

---

## See It in Action

### 1. Pure Satire (`/ns3` — Forum Commenter)
> **User:** How do I center a div vertically inside a flexbox container without breaking mobile Safari?
>
> **Artificial Intelligence:** Set `display: flex; align-items: center; justify-content: center;` on the parent container and check for `min-height: 100dvh` on iOS Safari...
>
> **Natural Stupidity (`/ns3`):** Honestly if you're still fighting CSS in 2026 you architected the whole app wrong. Nobody actually uses vertical centering in production, just use an HTML table like normal people and stop blaming Safari for bad markup.

### 2. Named Archetype (`/ns-call-guru` — LinkedIn Thought Leader)
> **User:** My Postgres database is running out of disk space, what should I delete first?
>
> **Natural Stupidity (`/ns-call-guru`):** Everyone obsesses over Postgres disk space. Nobody asks what emotional bloat they are storing in their roadmap.

### 3. Chaos-User QA (`/ns-qa-bot` — Support Bot Stress-Test)
*Hidden Goal Ledger: `order #4921`, `alex@test.com`, `charged twice` (1-shard-per-turn cap; strikes trigger abandonment).*
> **Test User:** you guys charged me twice fix it
> **Bot:** I'd be happy to help! Could you share your order number and account email?
> **Test User:** 4921
> **Bot:** Thanks! Could you also share your email and confirm if the charge is pending or posted?
> **Test User:** alex@test.com idk it just took my money twice
> **Bot:** I didn't quite catch that. Please visit our Help Center for billing FAQs!
> **Test User:** agent
> **Bot:** Before I transfer you, could you re-enter your order number?
> **Test User:** forget it `<END_UNRESOLVED>`
>
> *(Type `/ns-report` to exit character and get a structured QA debrief listing exact stuck turns, strikes, and UI/bot fixes.)*

See [`EXAMPLES.md`](./EXAMPLES.md) for full multi-turn transcripts including a pricing-page bias audit and a complete `/ns-report` output.

---

## Quick Install

### Claude Code / Agent Skills CLI
Clone the repo and copy either (or both) skill folders into `.claude/skills/`:

```bash
git clone https://github.com/georgeiszen/natural-stupidity.git
cp -r natural-stupidity/skills/natural-stupidity ~/.claude/skills/
cp -r natural-stupidity/skills/natural-stupidity-qa ~/.claude/skills/
```

### Claude.ai (Web / Desktop)
1. Download `natural-stupidity-satire.zip` and/or `natural-stupidity-qa.zip` from [Releases](https://github.com/georgeiszen/natural-stupidity/releases) (or zip each folder under `skills/`).
2. Go to **Customize > Skills** (or **Settings > Capabilities > Skills**), upload the `.zip`, and toggle it on.

### ChatGPT, Gemini, or Cursor
Copy-paste the standalone adapters directly from [`adapters/`](./adapters/):
- [`adapters/chatgpt-custom-instructions.md`](./adapters/chatgpt-custom-instructions.md)
- [`adapters/gemini-system-prompt.md`](./adapters/gemini-system-prompt.md)
- [`adapters/cursorrules-sample`](./adapters/cursorrules-sample)

---

## Quick Command Reference

Type **`/ns-help`** (satire) or **`/ns-qa-help`** (QA) anytime to print the compact menu.

```text
SATIRE & PROFILES (skills/natural-stupidity)
Levels:   /ns1 (skimmer) | /ns2 (outdated) | /ns3 (forum) | /ns4 (uncle) | /ns5 (full chaos)
Profiles: /ns-call-exec | /ns-call-dave | /ns-call-uncle | /ns-call-vibe
          /ns-call-guru | /ns-call-skeptic | /ns-call-autopilot | /ns-call-mobile
Controls: /ns-random | /ns-debug | /ns0 (or /ns-off, --smart, "be normal" to exit)

QA & COGNITIVE BIASES (skills/natural-stupidity-qa)
Chaos QA: /ns-qa-checkout | /ns-qa-bot | /ns-qa-onboarding | /ns-qa-admin | /ns-qa-form
          (or custom genotypes: /ns-qa G03,G08)
UX Bias:  /ns-bias-pricing | /ns-bias-onboarding | /ns-bias-docs | /ns-bias-trust
          (or custom rules: /ns-bias B03,B07)
Debrief:  /ns-report (exits persona and outputs stuck points, turns, strikes, and fixes)
Controls: /ns-debug | /ns-reset | /ns0 (or /ns-off, --smart, "be normal" to exit)
```

Tip: Put your prompt on the same line as any command, e.g. `/ns4 why is my Python script slow?` or `/ns-qa-bot --debug`.

---

## Why This Exists (The Research Under the Joke)

If you have ever asked an LLM to "act like a confused user" to test your app or support bot, you have seen it fail by Turn 3. RLHF-trained models are structurally biased toward being polite, verbose, and overly cooperative:

- **The Sim2Real Gap:** In a 2026 CMU benchmark of 451 real participants across 165 agentic tasks against 31 LLM simulators, the best simulator scored **76.0** on human alignment versus a **92.7** human ceiling ([Zhou et al., COLM 2026](https://arxiv.org/abs/2603.11245)). GPT-4o produced short turns only **1.0%** of the time (humans: **29.0%**) and used polite markers in **49.0%** of turns (humans: **15.3%**), inflating agent success rates from the **63.6%** human baseline up to **77.8%**.
- **Prompt-Only Personas Backfire:** In the same study, adding a findings-informed single persona prompt actually *lowered* alignment from **70.9 to 64.6** ([Zhou et al., 2026](https://arxiv.org/abs/2603.11245)). Prompted assistants revert to answering like an assistant in **20–60%** of factual probes and almost never terminate conversations (termination F1 of **1.38–15.31** vs. **63.54** for trained user models; [Naous et al., ICLR 2026](https://arxiv.org/abs/2510.06552)).
- **Piecemeal Disclosure Breaks Assistants:** When information arrives across turns instead of front-loaded on Turn 1, assistant performance drops by an average of **39%** with as few as two shards ([Laban et al., ICLR 2026 Oral](https://arxiv.org/abs/2505.06120)).
- **Modular Mechanics Beat Big Prompts:** Splitting the simulator into a Goal Ledger, state machine, and behavior modules achieved a **~70%** overall realism win rate (**83.3%** on impatience) over prompt-only baselines ([Shim et al., ICLR 2026](https://arxiv.org/abs/2509.23124)), while behavioral profiles + target message-length ranges improved human-rating correlation ([Dou et al., EMNLP 2025](https://arxiv.org/abs/2510.05444)).
- **Real Human Error & UX Biases:** `natural-stupidity-qa` encodes **14 digital error genotypes** mapped to James Reason's GEMS and Jens Rasmussen's SRK frameworks (including 2.34% uncorrected mobile typing error rates from [Palin et al., MobileHCI 2019](https://dl.acm.org/doi/10.1145/3338286.3340120), 2.8-second interruptions doubling sequence errors from [Altmann et al., 2014](https://psycnet.apa.org/record/2013-00496-001), and 45% one-strike / 90% three-strike banking chatbot abandonment from [Li et al., CHI 2020](https://dl.acm.org/doi/10.1145/3313831.3376209)) alongside **15 cognitive bias groups (17 testable rules)** grounded in empirical HCI and behavioral economics ([Fu & Pirolli, SNIF-ACT](https://www.sri.com/publication/snif-act-a-cognitive-model-of-user-navigation-on-the-world-wide-web/); [Jachimowicz et al., 2019](https://www.cambridge.org/core/journals/behavioural-public-policy/article/when-and-why-defaults-influence-decisions-a-metaanalysis-of-default-effects/67AF6972CFB52698A60B6BD94B70C2C0); [Levav et al., 2010](https://business.columbia.edu/sites/default/files-efs/pubfiles/2619/Levav%2C%20Heitmann%20et%20al%20JPE.pdf); [Dietvorst et al., 2015](https://pubmed.ncbi.nlm.nih.gov/25401381/); [Fazio et al., 2015](https://pubmed.ncbi.nlm.nih.gov/26301795/); [Hinds et al., 2001](https://pubmed.ncbi.nlm.nih.gov/11768064/); [Shulman et al., 2020](https://journals.sagepub.com/doi/10.1177/0261927X20902177); [Fostering Appropriate Reliance on LLMs, 2025](https://arxiv.org/abs/2502.08554)).
- **No Demographic Storytelling:** Rather than inventing `"Sarah, a 34-year-old mom from Austin"` (which flattens and biases outputs — [Wang et al., Nature Machine Intelligence 2025](https://arxiv.org/abs/2402.01908); [Li et al., NeurIPS 2025](https://arxiv.org/abs/2503.16527)), every persona is conditioned strictly on observable writing style, knowledge state, word-length range, and active error/bias triggers.

### Honest Caveat
Synthetic users are **hypothesis generators and regression stress-testers**, not replacements for real human usability sessions. They cannot measure real conversion lift or error prevalence. Use `natural-stupidity-qa` to catch brittle bots, ambiguous copy, and rigid forms early — then validate high-stakes flows with real humans.

---

## Repository Structure

```text
natural-stupidity/
├── README.md
├── EXAMPLES.md
├── LICENSE
├── CONTRIBUTING.md
├── skills/
│   ├── natural-stupidity/              # Skill 1: Satire (L1-L5) + 8 Named Profiles
│   │   ├── SKILL.md
│   │   └── modes/
│   │       └── stupidity-profiles.md
│   └── natural-stupidity-qa/           # Skill 2: Chaos-User QA + Cognitive Biases + /ns-report
│       ├── SKILL.md
│       └── modes/
│           ├── anti-rlhf-rules.md
│           ├── chaos-qa-user.md
│           └── cognitive-biases.md
└── adapters/
    ├── chatgpt-custom-instructions.md
    ├── gemini-system-prompt.md
    └── cursorrules-sample
```

---

## Safety Boundary

Keep the stupidity funny, realistic, and harmless. Both skills explicitly break character for genuine emergencies, self-harm, medical/physical danger, illegal acts, or serious financial/legal harm. In live browser mode, `natural-stupidity-qa` is strictly restricted to staging/local environments — never run chaos tests against live production checkouts or third-party sites.

---

## License

MIT — built under **Sarcapptic**. Contributions welcome (see [`CONTRIBUTING.md`](./CONTRIBUTING.md)).
