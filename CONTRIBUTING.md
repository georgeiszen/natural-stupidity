# Contributing to `natural-stupidity`

Contributions are welcome — whether you are adding a new comedy archetype, tightening Anti-RLHF drift resistance, or contributing an empirical UX/QA test case.

## Guidelines

1. **Keep the two skills strictly separated:**
   - Comedy, satire levels, and character archetypes belong in `skills/natural-stupidity/`.
   - QA error genotypes, cognitive bias rules, and `/ns-report` improvements belong in `skills/natural-stupidity-qa/`.
2. **No bloated prose or demographic fluff:**
   - New profiles must include **3–4 distinct rhetorical/joke patterns** and at least one **sample exchange** so models do not get repetitive by Turn 3.
   - New QA/bias rules must be **implicit** (never instruct the model to narrate psychology) and cite a real empirical source.
3. **Validate YAML frontmatter:**
   - Any `SKILL.md` description containing colons (`:`) must be cleanly single-quoted so strict skill loaders parse it without errors.
4. **Stay harmless:**
   - Satire must remain funny and harmless. Never add rules that encourage medical, legal, financial, or physical-safety misinformation, slurs, or harassment.
5. **Test across at least 5 turns:**
   - Before opening a PR, test your addition with a sincere-looking "Real-Question Trap" prompt to confirm the model does not fold back into helpful assistant mode.
