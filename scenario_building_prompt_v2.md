## Scenario Building Prompt v2: Travel Distribution in the Agentic Era

**Source material:** [Agentic AI Tech Analysis](https://www.notion.so/lih/Agentic-AI-Tech-Analysis-3267244fed1c80408bb8c383e86d64e2) | [agentic-retailing-research](https://github.com/lh-innovationhub/agentic-retailing-research)

---

### Context

A new infrastructure layer is emerging: AI agents that can discover, negotiate with, and transact with other agents on behalf of humans and businesses. Several open protocols aim to make this possible:

- **MCP** — standardized tool and data access for agents
- **A2A** — agent-to-agent coordination, task delegation, and negotiation
- **Agent Cards** — dynamic discovery via `/.well-known/agent.json`
- **Commerce protocols** (UCP, AP2, ACP) — agent-to-agent transactions, pricing, and bundling

Whether and how quickly these protocols achieve adoption is an open question. Aviation has a long history of slow standards adoption (NDC took 15+ years to reach meaningful penetration). At the same time, consumer-facing AI assistants are advancing rapidly, and big tech platforms (Apple, Google, Amazon) are building agent capabilities into their ecosystems.

The travel industry sits at an interesting intersection: high transaction complexity (fare rules, interlining, disruption handling, regulatory requirements), deep incumbency (GDSs control ~60% of global air distribution; IATA governs interline standards), enormous economic value ($900B+ in global airline revenue), and a consumer experience that most travelers find frustrating.

This prompt does **not** assume that the agentic web will arrive as described by protocol advocates. It asks you to explore what happens if it does, what happens if it doesn't, and what happens in the messy middle.

---

### Your Task

Build **4 distinct scenarios** for how AI agents reshape (or fail to reshape) travel distribution and retailing by **2032**. The scenarios must span genuinely different territory — they should disagree with each other about what the world looks like, not just about who wins.

For each scenario, address the following (but adapt the structure to fit the scenario — not every scenario needs the same shape):

1. **Name & Tagline** — A memorable label and one-line framing.

2. **World Logic** — What assumptions about technology adoption speed, regulation, consumer trust, competitive dynamics, and economic incentives make this world plausible? What had to happen between 2026 and 2032 for this world to exist? (4–6 sentences)

3. **The Distribution Stack** — How do travel bookings actually flow in this world? Map the key players and their roles: airlines, GDSs (Amadeus/Sabre/Travelport), OTAs, TMCs, big tech platforms, startups, and any new intermediaries. Which protocols (MCP, A2A, NDC, EDIFACT, proprietary APIs) are alive, dominant, or dead? What share of bookings flow through agent-mediated channels vs. traditional channels? Commit to rough magnitudes.

4. **The Traveler Story** — Pick a specific, non-obvious traveler persona and walk through a concrete journey including planning, booking, an in-trip disruption, and post-trip follow-up. The persona should vary across scenarios — use at least one of: a price-sensitive family booking a package holiday, a corporate road warrior whose company mandates a TMC, a traveler in a market where a single carrier dominates. Show what the traveler controls, what the agent controls, and where friction remains.

5. **Power Map** — Who holds power in this world, and why? Consider these dimensions:
   - **Traveler identity & payment** — Who holds the passport, loyalty profile, and payment credentials?
   - **Inventory & pricing** — Does airline revenue management still work? Do fare classes survive?
   - **Relationship ownership** — Who "owns" the traveler relationship — the airline, the platform, the agent, or no one?
   - **Data asymmetry** — Who knows the most, and how do they use it?

6. **Implications Across Carrier Types** — How does this world affect *different kinds of airlines* differently? Consider at least: a European legacy carrier (e.g., Lufthansa Group), a pure LCC (e.g., Ryanair), and a Gulf superconnector (e.g., Emirates). They don't all win or lose the same way.

7. **Indirect Retail & Ancillary Distribution** — How does the B2B2C ancillary layer (seat selection, upgrades, bags, extras sold through tour operators, OTAs, and TMCs) evolve? Is this layer growing, shrinking, or transforming? What capabilities would a company operating in this space need to build now?

8. **Intermodal Exposure** — Does this world make mode substitution (rail, bus, ride-share replacing short-haul flights) easier? If so, which routes and carrier types are most exposed?

9. **Critical Uncertainties** — What 2–3 things must be true for this scenario to materialize? At least one should be non-technological (regulatory, behavioral, economic).

10. **Early Signals (2026–2027)** — Name 2–3 specific, observable real-world signals that would indicate this scenario is becoming reality. Be concrete: a company move, a regulatory action, a measurable adoption metric.

---

### Scenario Differentiation

Your four scenarios must be distributed across these axes:

| Axis | Pole A | Pole B |
|---|---|---|
| **Protocol adoption** | Open interoperable protocols (MCP/A2A) achieve meaningful scale in travel | Protocols fragment or fail; proprietary platforms and legacy pipes dominate |
| **Locus of power** | Suppliers (airlines, hotels) own rich agent endpoints and control the interaction | Demand-side agents (consumer AI assistants, platform agents) aggregate and control access to travelers |

This produces four quadrants. **Use all four.** Do not collapse any into a hybrid:

- **Q1:** Open protocols + supplier power
- **Q2:** Open protocols + demand-side power
- **Q3:** Closed/fragmented protocols + supplier power
- **Q4:** Closed/fragmented protocols + demand-side power

One of these quadrants should represent a world that is genuinely bad for airlines. One should represent a world where the agentic vision largely fails to materialize in travel.

---

### Constraints & Quality Bars

- **No pre-baked conclusions.** Do not assume that the agentic web is inevitable or desirable. Stress-test the narrative.
- **Commit to magnitudes.** When you describe adoption, market share, or revenue impact, give rough numbers. "Significant" is not a number.
- **Name the incumbents.** GDSs, IATA, alliance structures, and regulatory bodies (EU, DOT) are real forces. They don't disappear because a protocol is elegant.
- **Respect aviation complexity.** Agents must handle fare basis codes, interline ticketing, EMD issuance, TIMATIC compliance, and irregular operations. If your scenario glosses over this, it's not credible.
- **Vary the traveler personas.** Don't use the same archetype in every scenario. The business traveler is overrepresented in airline strategy — include travelers who book through tour operators, who fly once a year, or who are in markets with limited carrier choice.
- **Show genuine tension.** If all four scenarios lead to the same strategic recommendation, they are not different enough. The point is to surface decisions that depend on which world materializes.
- **Connect to today.** Every scenario should be traceable to trends, company moves, or regulatory signals observable in 2026.

---

### Anti-Patterns to Avoid

- Don't write consultant prose. Be direct and specific, even if it means being blunt about who loses.
- Don't treat "the airline" as a monolith. Lufthansa, Ryanair, and Emirates face different strategic realities.
- Don't ignore the possibility that agentic AI adds complexity and cost without improving outcomes.
- Don't assume travelers want full automation. Trust, control, and anxiety are real.
- Don't forget that most of the world's air travel is not booked by English-speaking tech-savvy frequent flyers.

---

### Output Format

For each scenario, use the numbered sections above as a guide, but **adapt the structure to serve the scenario**. If a scenario's most important insight is the power map, expand that section and compress others. If the traveler story is the best way to convey the world logic, lead with it.

Label each scenario clearly:

```
## Scenario [N]: [Name] — [Quadrant: e.g., Open + Supplier Power]
> "[Tagline]"

[Sections as appropriate]
```

After all four scenarios, add:

```
## Cross-Scenario Synthesis
- What strategic moves are robust across all four worlds?
- What bets are only justified in specific scenarios?
- What is the single most important uncertainty an airline executive should track?
```

---

*Grounded in: [Agentic AI Tech Analysis](https://www.notion.so/lih/Agentic-AI-Tech-Analysis-3267244fed1c80408bb8c383e86d64e2) | [agentic-retailing-research](https://github.com/lh-innovationhub/agentic-retailing-research)*
