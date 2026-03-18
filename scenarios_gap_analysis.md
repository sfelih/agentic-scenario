# Gap Analysis: Scenarios vs. Source Document

Cross-referencing the four scenarios in `scenarios_output.md` against the [Agentic AI Tech Analysis](https://www.notion.so/3267244fed1c80408bb8c383e86d64e2).

---

## What the scenarios got right

- **Protocol stack basics** — MCP, A2A, Agent Cards, UCP, AP2, ACP are all present and correctly described in their roles.
- **Channel collapse framing** — Scenario 1 captures the doc's core thesis ("build capabilities, not channels") accurately.
- **Disruption handling as litmus test** — All four scenarios test IROPS, which aligns with the doc's emphasis that mass irregular operations are where agentic systems prove or fail.
- **Context as competitive advantage** — Scenario 1's power map captures the doc's argument that domain context (live inventory, IROPS state, pricing rules) is the airline's defensible moat.
- **Composable topology** — Scenario 1's distribution stack implicitly captures the "agents all the way down" architecture.

---

## What the scenarios missed or underweighted

### 1. Agent Skills — completely absent

The doc describes **Agent Skills** (`SKILL.md`) as a third open standard alongside MCP and A2A, originated by Anthropic, adopted by 30+ platforms. They're "atomic, portable, composable, and version-controlled — the building blocks of agent capability." None of my four scenarios mention Agent Skills. This matters because Skills are the mechanism by which airline capabilities become reusable across agent platforms — they're the "shared library" layer of the agentic OS.

**Fix:** Scenarios 1 and 2 should include Agent Skills as part of the protocol stack. In Scenario 1, airlines publish Skills (e.g., a "rebooking skill" that any compliant agent can invoke). In Scenario 2, consumer agents use Skills to handle airline-specific workflows without needing deep carrier integration.

### 2. The Two-Layer Infrastructure Model — not addressed

The doc is explicit: agentic AI runs on **Layer 1** (classic IT: cloud, databases, APIs) and **Layer 2** (agentic: vector DBs, MCP servers, model routing, context management, LLM firewalls). A system fails at its weakest layer. Total infrastructure requirement is roughly **double** traditional SaaS.

My scenarios don't engage with this. They describe distribution outcomes but skip the infrastructure investment required to get there. This matters because the Layer 2 buildout is the primary barrier to Scenarios 1 and 2 materializing — and its failure is what makes Scenarios 3 and 4 plausible.

**Fix:** Each scenario should take a position on Layer 2 maturity. Scenario 1 assumes airlines invested in Layer 2 successfully. Scenario 4 should explicitly cite Layer 2 failure (airlines couldn't build it; consumer agents brute-forced around it).

### 3. The Cognitive Tax / 30x cost multiplier — mentioned but not operationalized

The doc's most striking quantitative claim: a clean API call costs ~$0.002; a messy legacy API forces frontier-model reasoning at $5–8 per interaction — a **30x token inflation**. "AI is the most expensive workaround for bad infrastructure."

My scenarios mention API complexity but never use this cost asymmetry as a strategic driver. It should be: in Scenarios 1 and 3, airlines that cleaned up their APIs have a massive cost advantage per agent interaction. In Scenario 4, the chaotic scraping-based model is economically brutal — agents burn frontier-model tokens parsing messy airline websites.

**Fix:** Add cost-per-interaction estimates to each scenario's distribution stack section. Make the cognitive tax a visible factor in which scenarios are economically sustainable.

### 4. Dynamic Model Routing — absent

The doc prescribes routing 90% of work to small specialist models ($0.10/M tokens) and reserving frontier models for the 10% that need them, achieving up to **85% cost reduction**. This is described as requiring measurement infrastructure (observability) to know which model handles which task.

None of my scenarios address model routing strategy. This matters because it determines whether airline agent endpoints are economically viable at scale. An airline publishing agents that default to frontier models for every interaction will go bankrupt. Smart model routing is a prerequisite for Scenarios 1 and 3.

**Fix:** Scenario 1's distribution stack should mention that airline agents use mixed model tiers (the doc's own table shows "Mixed routing," "Frontier for complex, nano for lookups," etc.). Scenario 4 should note that consumer agents scraping airline sites are forced into frontier-model reasoning (no clean structured data), making the whole system expensive.

### 5. Context Providers as a new player type — missed

The doc introduces **context providers**: "services that specialize in structuring and delivering domain-specific context to agents at inference time." Examples: real-time schedule aggregators, policy engines with agent-readable outputs, operational data brokers for IROPS/weather/ATC, pricing context services. "These are MCP servers by implementation, but their value is in the curation and structuring."

My scenarios don't include context providers as a player type. This is a gap because context providers could become a new intermediary layer — analogous to what GDSs were for booking flow, but for data flow. They're particularly relevant to the indirect retail question.

**Fix:** Add context providers to Scenarios 1 and 2. In Scenario 1, airlines either build their own or partner with third-party context providers. In Scenario 2, context providers may emerge as a way for airlines to retain some value even when demand-side agents control the booking.

### 6. AG-UI and A2UI protocols — absent

The doc describes two agent-to-user interface protocols:
- **AG-UI** (CopilotKit) — event-based streaming of agent state to frontends. Adopted by Microsoft, Oracle.
- **A2UI** (Google) — declarative JSON for agent-generated cross-platform UIs.

These are absent from all four scenarios. They matter because how agent results are *presented* to travelers affects trust, brand visibility, and the airline's ability to differentiate. In Scenario 2, if Google's agent uses A2UI to render booking results, the airline's brand is reduced to whatever Google's UI template allows.

**Fix:** Scenarios 2 and 4 should address the UI layer. When demand-side agents control the interaction, the UI protocol determines whether the airline gets any brand presence at all.

### 7. ANP (Agent Network Protocol) — absent

The doc lists **ANP** as a peer-to-peer discovery protocol with decentralized identity (W3C DID) and end-to-end encryption, governed by the W3C AI Agent Protocol Community Group. It's in "active development."

My scenarios don't mention ANP. This matters because ANP represents an alternative discovery/identity model to Agent Cards — one based on decentralized identity rather than DNS-like endpoints. In a world where ANP wins, the identity layer looks very different.

**Fix:** Minor gap. Could be mentioned as a wildcard in Critical Uncertainties for Scenario 1 (if ANP displaces Agent Cards, the DNS-like model breaks).

### 8. The Migration Path (Shadow → Assist → Supervised → Autonomous) — absent

The doc lays out a four-phase migration: Shadow (agents run alongside, responses logged not delivered) → Assist (agents draft for human review) → Supervised (agents handle tasks, humans oversee) → Autonomous (independent operation within policy boundaries). Each phase produces value independently.

My scenarios jump to end-states without discussing the path. This matters because by 2032, different airlines will be at different phases. A realistic scenario should show airlines distributed across the maturity curve, not all at the same stage.

**Fix:** Each scenario should indicate where the typical airline sits on this maturity curve by 2032. In Scenario 1, top carriers are at Supervised/Autonomous. In Scenario 3, most are at Assist/Supervised. In Scenario 4, many are stuck at Shadow because the adversarial agent environment makes Autonomous mode too risky.

### 9. AP2 cryptographic mandates — mentioned but not used

The doc describes AP2's specific mechanism: **Intent Mandate** (captures user's instruction, e.g., "find flights under €500") and **Cart Mandate** (locks the purchase with tamper-proof consent). This is the mechanism that makes agent-mediated purchasing trustworthy.

My scenarios mention AP2 generically but never use the mandate mechanism in a traveler story. In Scenario 2 (Maria booking through Google's agent), the Intent Mandate → Cart Mandate flow is exactly how the transaction would work — and it's what makes the "agent books on your behalf" model legally and commercially viable.

**Fix:** Scenario 2's traveler story should show the mandate flow. Maria's intent ("find a good price, direct or easy connection, aisle with legroom") becomes an Intent Mandate. When the agent selects the TAP flight, it presents a Cart Mandate for Maria's approval before payment executes.

### 10. Commerce protocol governance details — imprecise

The doc is very specific about who governs what:
- **UCP**: Google + Shopify, with Target, Walmart, Zalando, Best Buy, etc. Payments: Adyen, Mastercard, Visa, Stripe.
- **ACP**: OpenAI + Stripe (founding maintainers), path to neutral foundation.
- **AP2**: Google, with Mastercard, American Express, PayPal, Coinbase.

My scenarios lump these together as "commerce protocols." The governance split matters strategically: UCP is Google-led (retail-first), ACP is OpenAI+Stripe-led (developer-first). An airline choosing which to support is making a bet on which ecosystem wins. This is a real strategic decision that my scenarios should surface.

**Fix:** Scenario differentiation should include which commerce protocols dominate. In Scenario 1, UCP wins (it has the biggest coalition). In Scenario 2, all three coexist but consumer agents abstract the differences. In Scenario 3, none achieve critical mass — airlines use proprietary commerce flows. In Scenario 4, ACP might dominate because OpenAI's consumer agents (ChatGPT) use it natively.

### 11. "Human in the loop is non-negotiable" — underweighted

The doc is emphatic: "Anyone pitching fully autonomous agents with no human oversight is selling a demo, not a production system." Escalation design — when to involve humans, what to surface, how quickly — is "itself an engineering discipline."

My Scenario 1 and 2 traveler stories show near-fully autonomous agent behavior with minimal human intervention. This is aspirational for 2032, but the doc suggests it's unrealistic even then for complex travel transactions. The disruption handling in Scenario 1 (Yuki's trip) involves no human escalation at all — the agent handles a 12-person multi-carrier rebooking autonomously. Per the doc's own framing, this is a demo, not a production system.

**Fix:** Traveler stories should include at least one human escalation moment, especially for complex scenarios. Yuki's 12-person rebooking should involve a TMC agent flagging the plan for human review before execution. Maria's disruption in Scenario 2 might trigger a human review because of the refund + rebooking complexity.

### 12. Hallucination risk and guardrails — absent from scenarios

The doc dedicates significant space to hallucination: it's "tightly coupled to the cognitive tax," worsened by messy inputs, and requires LLM firewalls, structured tool outputs, and observability. This is absent from all four scenarios.

**Fix:** Scenario 4 (Algorithmic Bazaar) should explicitly cite hallucination as a source of the 4% error rate — agents forced to parse messy, scraped data hallucinate fare rules, baggage policies, and connection requirements. Scenario 3 should cite hallucination reduction as a *benefit* of proprietary agent systems (the airline controls the data quality).

---

## Summary: Priority fixes

| Priority | Gap | Impact |
|---|---|---|
| High | Two-Layer Infrastructure Model | Explains *why* different scenarios are plausible |
| High | Cognitive Tax (30x) with real cost numbers | Changes economic viability of each scenario |
| High | Human-in-the-loop escalation | Makes traveler stories credible per the doc's own standard |
| Medium | Agent Skills as protocol layer | Completes the stack in Scenarios 1 & 2 |
| Medium | Context Providers as player type | Adds a new strategic role airlines could play |
| Medium | Dynamic Model Routing | Determines economic sustainability of airline agents |
| Medium | Commerce protocol governance splits | Surfaces a real strategic choice |
| Low | AG-UI/A2UI protocols | Affects brand visibility in demand-side scenarios |
| Low | ANP as alternative discovery | Wildcard for Scenario 1 |
| Low | Migration path maturity curve | Adds realism about adoption state by 2032 |
