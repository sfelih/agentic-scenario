# Travel Distribution in the Agentic Era: Four Scenarios for 2032 (v2)

*Cross-checked against [Agentic AI Tech Analysis](https://www.notion.so/3267244fed1c80408bb8c383e86d64e2)*

---

## Scenario 1: The Airline as API — Open Protocols + Supplier Power

> "We don't have a website anymore. We have 40,000 agent endpoints, a context pipeline that nobody else can replicate, and the best fare engine on Earth."

### World Logic

Between 2026 and 2032, MCP and A2A matured faster than expected — not because airlines wanted them, but because the developer ecosystem outside travel built critical mass first (fintech, healthcare, logistics), and travel eventually got pulled in. IATA, facing irrelevance, pivoted from resisting to co-opting: it published IATA Agent Standards (IAS) in 2029, essentially a travel-specific profile of MCP/A2A that handles fare rules, EMD issuance, and TIMATIC lookups natively. The key unlock was that 3–4 major airlines (Lufthansa Group, Delta, Singapore Airlines) invested heavily in both Layer 1 (cleaning up legacy APIs to eliminate the cognitive tax) and Layer 2 (vector DBs, MCP servers, model routing, LLM firewalls, context pipelines) starting in 2027. Airlines that completed this dual-layer buildout proved that rich agent endpoints could capture higher-yield bookings while cutting GDS fees. Crucially, regulators stayed hands-off on agent-mediated commerce — the EU's AI Act applied to consumer-facing agents but didn't restrict B2B agent transactions. Agent Skills (`SKILL.md`) became the reusable building blocks: an airline publishes a "rebooking skill" once, and any compliant agent platform — from Concur to Google Assistant — can invoke it.

### The Distribution Stack

**Dominant protocols:**
- MCP/A2A: ~25% of global air bookings by 2032
- NDC: ~30%
- EDIFACT: ~35% (legacy long tail)
- Proprietary APIs: ~10%

**Commerce layer:** UCP dominates (Google+Shopify coalition was too large to challenge). Airlines publish negotiation capabilities at `/.well-known/ucp`; buyer agents discover and invoke them programmatically. AP2 secures payments via Intent Mandates and Cart Mandates. ACP (OpenAI+Stripe) is alive but secondary — used mainly by ChatGPT-native booking flows.

**Agent Skills:** Airlines publish skill packages for common workflows — rebooking, ancillary bundling, loyalty redemption. These are version-controlled, portable across 30+ agent platforms, and reduce integration cost for partners from weeks to hours.

**GDSs:** Amadeus survived by becoming an "agent orchestration layer" — it runs MCP-compliant middleware connecting airline agent endpoints to consumer agents. Amadeus also emerged as a major **context provider**, structuring real-time schedule, IROPS, and ATC data into agent-readable feeds (MCP servers by implementation, but the value is in curation). Sabre shrank. Travelport was acquired by PE and runs on life support.

**Airlines:** The top 20 carriers by revenue (covering ~55% of global ASKs) publish Agent Cards with rich capability descriptions. They invested $50–150M each in the Layer 2 stack: vector databases for context retrieval, dynamic model routing (90% of interactions handled by small specialist models at ~$0.10/M tokens, frontier models reserved for complex IROPS and multi-carrier negotiations), LLM firewalls, and observability pipelines. Cost per agent interaction: ~$0.01–0.05 for routine queries, $0.50–2.00 for complex disruption handling. Smaller carriers piggyback on Amadeus's orchestration layer or IATA's shared infrastructure.

**OTAs:** Booking.com and Expedia still exist but are transitioning from consumer-facing search engines to "meta-agent platforms" — their agents negotiate with airline agents on behalf of travelers. Their share of direct consumer interaction dropped from ~40% to ~25%.

**TMCs:** Still dominant in corporate travel (~80% of managed corporate bookings) because corporate policy engines require human-auditable approval chains that agent-to-agent protocols don't yet handle fully autonomously.

**Maturity distribution:** Top 5 airlines operate at Supervised/Autonomous phases. The next 15 are at Assist/Supervised. The long tail (~200 carriers) is at Shadow or hasn't started.

### The Traveler Story

**Persona: Yuki, 34, Japanese corporate travel manager booking for a team of 12 engineers traveling Tokyo → Munich for a 2-week project.**

Yuki's company uses SAP Concur, which now has an A2A-compliant agent layer. She tells her agent: "Book 12 people, NRT to MUC, arriving March 3, departing March 17. Business class if under ¥400,000 per person, otherwise premium economy. Everyone needs lounge access and 2 checked bags."

The Concur agent fans out A2A requests to Lufthansa, ANA (Star Alliance partner), JAL, and Emirates. Each airline's agent responds with structured offers — not just fares, but bundled packages including lounge passes, baggage, and seat assignments. Lufthansa's agent uses its rebooking Skill and ancillary-bundling Skill natively; ANA's agent invokes the same Skills through IATA's shared MCP infrastructure. The Concur agent evaluates these against Yuki's company travel policy (Star Alliance preferred, maximum connection time 4 hours, no codeshare-only legs).

It comes back with a recommendation: ANA NRT-MUC via FRA, business class, ¥385,000/person, with Star Alliance lounge access included. Lufthansa's own agent offered a slightly cheaper option (¥370,000) but with a 5.5-hour layover in Frankfurt that violated policy.

Behind the scenes, the Concur agent's evaluation ran on a small specialist model (cost: ~$0.03 for the full comparison across 4 carriers). Only the policy-exception analysis (the Lufthansa option that was close to policy limits) was routed to a frontier model for nuanced judgment (~$0.40). Total AI cost for this 12-person booking: ~$0.80.

**Disruption:** On day 3, ANA cancels the return leg due to a typhoon. ANA's disruption agent pushes a rebooking offer via A2A to the Concur agent: next available ANA flight (2 days later) or a Lufthansa flight the next day via FRA. The Concur agent knows the project ends March 17 and 8 of the 12 engineers have connecting domestic flights in Japan on March 18. It drafts a rebooking plan: Lufthansa for the 8 with connections, later ANA for the 4 without.

**Human escalation (per airline governance rules):** The Concur agent flags this plan for human review because it involves: (a) 12 passengers, (b) cross-carrier rebooking with interline ticket reissue, and (c) total rebooking cost exceeding the ¥500,000 auto-approval threshold. Yuki's TMC coordinator, Kenji, reviews the plan in 8 minutes, approves it with one modification (moving one engineer who has a visa appointment on March 18 to the Lufthansa group). The rebooking, ticket reissue, EMD reissuance for baggage, and lounge access transfer execute agent-to-agent after Kenji's approval.

**What Yuki still does herself:** Sets policy parameters. Reviews the agent's final recommendation (but increasingly trusts it). Handles the one engineer who insists on an aisle seat and won't let the agent pick.

**Where friction remains:** The interline ticket reissue between ANA and Lufthansa took 6 hours because the EMD standards between the two carriers weren't fully aligned — a Layer 1 problem that no amount of Layer 2 sophistication can mask. The human escalation added 8 minutes but caught the visa-appointment edge case the agent missed.

### Power Map

- **Traveler identity & payment:** The corporation holds payment (via virtual card numbers issued per trip). Traveler identity (passport, visa) is held in the corporate travel profile managed by Concur. Airlines see it only at booking time via AP2's Cart Mandate mechanism — the mandate proves authorization without exposing raw credentials.
- **Inventory & pricing:** Airline revenue management is intact and arguably stronger — airlines can now price dynamically per-agent-request based on richer context (group size, flexibility, policy constraints). Fare classes are being replaced by continuous pricing for agent-mediated channels, but fare classes persist for EDIFACT bookings. UCP's negotiation capabilities let airline agents propose counter-offers ("¥375,000 if you accept a 4.5-hour layover") rather than returning binary accept/reject.
- **Relationship ownership:** Split. The airline owns the in-flight experience, loyalty, and domain context (live operational state, pricing rules, crew constraints — data no external platform has). The corporate agent owns the booking decision and customer context. Neither fully controls the relationship.
- **Data asymmetry:** Relatively balanced. Airlines know their own operations in real time (the defensible context advantage). Corporate agents know traveler preferences and policy constraints. **Context providers** (Amadeus, new startups) bridge the gap by structuring operational data into agent-readable feeds.

### Implications Across Carrier Types

- **Lufthansa Group:** Best-case scenario. They invested early in both layers — cleaned up legacy APIs (eliminating the cognitive tax, bringing interaction cost from ~$3 to ~$0.03 for routine queries) and built a full Layer 2 stack. Their agent endpoints are among the richest in the industry, and their Star Alliance network gives them interline capabilities that smaller carriers can't match. Revenue per booking is up because they can bundle ancillaries intelligently via UCP negotiation. GDS fees are down 40%.
- **Ryanair:** Mixed. Ryanair's direct-only distribution model means they never paid GDS fees anyway. But their agent endpoint is thin — they publish fares and basic ancillaries but refuse interline, disruption handling, or loyalty interoperability. They invested in Layer 1 (their APIs were already clean — simple product, simple data) but skipped most of Layer 2. For pure point-to-point price shopping, they're competitive. But agent-mediated corporate and complex itinerary bookings flow to carriers with richer endpoints. Ryanair's share of agent-mediated bookings is ~5% vs. their ~15% share of European passengers.
- **Emirates:** Thriving. Their agent endpoint offers the full suite including chauffeur drive, lounge access, and seamless connections through Dubai. Their Layer 2 investment was massive ($120M+), funded by sovereign wealth patience. Gulf superconnectors benefit disproportionately because agents can easily build complex multi-leg itineraries through their hubs — something that was previously hard for consumers to discover and book on their own.

### Indirect Retail & Ancillary Distribution

The B2B2C ancillary layer is transformed but alive. Tour operators and OTAs access ancillary inventory through MCP endpoints and invoke airline-published Agent Skills for bundling logic. Ancillary attach rates are significantly higher (~45% vs. ~25% in 2026) because the agent can bundle seat selection, bags, and meals into the initial offer rather than selling them in a separate post-booking flow.

**Context providers** add a new layer: startups that specialize in structuring ancillary pricing data, competitor benchmarks, and traveler propensity scores into agent-readable feeds. These feeds help buyer agents make smarter ancillary recommendations — and they help seller agents price ancillaries dynamically.

A company operating in this space needs to build: (a) MCP-compliant integration with airline ancillary endpoints, (b) Agent Skills for common ancillary workflows (bundle creation, post-booking modification, cancellation), (c) the ability to handle ancillary modifications agent-to-agent post-booking, and (d) context provider capabilities — structuring ancillary intelligence for agents, not just transacting.

### Intermodal Exposure

Moderate. Agents can technically compare air vs. rail, and Deutsche Bahn publishes MCP endpoints. But intermodal comparison requires harmonized data (carbon footprint, total travel time including transfers, luggage handling) that isn't standardized yet. On routes like FRA-MUC or CDG-LYS, agents recommend rail ~30% of the time. Short-haul European LCCs lose ~8–12% of volume on routes under 500km where high-speed rail exists.

### Critical Uncertainties

1. **IATA's willingness to standardize agent protocols** — if IATA stalls or fragments (as it did with NDC for years), airline agent endpoints remain incompatible and the ecosystem doesn't reach critical mass.
2. **Airlines' ability to execute the Layer 2 buildout** — building the full agentic stack costs $50–150M for a major carrier. If the ROI isn't visible within 3 years, CFOs cut the budget. The cognitive tax on legacy APIs makes every delay more expensive.
3. **EU AI Act enforcement scope** — if regulators decide that agent-to-agent commercial transactions require the same consumer protection disclosures as human-facing transactions, compliance costs could undermine the economics.

### Early Signals (2026–2027)

1. IATA announces a working group on "Agent Interoperability Standards" with participation from at least 3 of the top 10 global carriers.
2. Amadeus or Travelport launches an MCP-compliant middleware product (or rebrands as a "context provider") and signs 2+ airline customers.
3. A major corporate TMC (BCD, CWT, or Amex GBT) deploys an A2A-compliant booking agent in production, even in limited scope — using airline-published Agent Skills.

---

## Scenario 2: The Agent is the New OTA — Open Protocols + Demand-Side Power

> "The airline has the best API in the industry. The traveler's agent doesn't care."

### World Logic

Open protocols succeeded — MCP and A2A are widely adopted across industries by 2030. But the travel industry discovered a painful irony: the same open protocols that were supposed to liberate airlines from GDS dependency also liberated consumer agents from airline loyalty programs. Apple, Google, and a wave of startups built consumer-facing travel agents that use open protocols to access every airline's endpoint, compare everything instantly, and optimize ruthlessly for the traveler's stated preferences — expressed as AP2 Intent Mandates ("find the best-value flight under €500 with an aisle seat and easy connection").

Airlines invested heavily in both Layer 1 and Layer 2. The infrastructure works. Their MCP servers are clean, their Agent Cards are rich, their model routing is efficient. But all of that investment made them *better suppliers* — not more powerful ones. The consumer agent — not the airline — now controls the shopping experience, the recommendation, and increasingly the post-booking relationship. Airlines publish beautiful agent endpoints that serve rich content, but they've become interchangeable suppliers behind an agent layer they don't control.

Google and Apple leveraged their structural advantage in customer context (they know users across every service) and combined it with open-protocol access to airline domain context. The combination is lethal: the consumer agent knows the traveler *and* the airline's real-time operational state. The airline's "defensible context advantage" turned out to be accessible — not through ownership, but through protocol-mandated transparency.

Agent Skills accelerated the demand-side power shift. Airlines published Skills for rebooking, ancillary bundling, and loyalty redemption — intending them to be used by partner agents. Instead, consumer agents absorbed these Skills, learned airline-specific workflows, and now handle complex transactions (cancellations, rebookings, fare negotiations) without airline human involvement.

### The Distribution Stack

**Dominant protocols:**
- MCP/A2A: ~35% of leisure bookings globally
- NDC: ~25%
- EDIFACT: declining to ~25%
- Proprietary: ~15%

**Commerce layer:** All three commerce protocols coexist. UCP dominates airline-to-agent discovery and negotiation. AP2 handles payment authorization (Intent Mandates → Cart Mandates). ACP orchestrates checkout in OpenAI/ChatGPT-native flows. Consumer agents abstract the differences — the traveler doesn't know or care which commerce protocol her agent used.

**Agent-to-User interface:** Google uses A2UI (its own protocol) to render booking results inside Gemini. Apple uses a proprietary UI layer inside Siri. Both reduce the airline's brand presence to a carrier name and logo in a standardized card. AG-UI (CopilotKit) is used by third-party agent platforms. None of these UI layers let airlines control how their offer is presented.

**Key shift:** The "search" layer is gone. There are no comparison websites. Consumer agents do real-time multi-carrier shopping via protocol and present a *recommendation*, not a list. The agent is simultaneously the search engine, the OTA, the travel advisor, and the customer service rep.

**GDSs:** Amadeus pivoted to infrastructure — it provides agent-facing middleware for mid-tier airlines and operates as a context provider (structuring operational data feeds for consumer agents). It makes less revenue per booking but processes more volume. It's a utility.

**OTAs:** Booking.com and Expedia are in serious trouble. Their consumer-facing traffic dropped 60% since 2027. Booking.com survived by pivoting to accommodation (where supply is more fragmented and harder for consumer agents to aggregate directly). Expedia merged with a TMC.

**Big tech:** Google and Apple are the dominant consumer travel agents. Together they handle ~50% of all agent-mediated leisure travel bookings globally. They don't charge airlines per booking — they monetize through the traveler relationship (cross-selling insurance, car rental, experiences, and premium agent features).

**Cost structure:** Consumer agents run on efficient model routing — small models handle fare comparison and simple bookings ($0.005–0.02), frontier models handle disruption recovery and complex itineraries ($0.50–3.00). Google and Apple subsidize the cost through their broader business models. Airlines bear the cost of serving agent requests through their MCP endpoints (~$0.01–0.05 per interaction), but volume is high and GDS fees are eliminated.

**Maturity distribution:** Top 20 airlines are at Supervised/Autonomous. But it doesn't matter as much — the consumer agent is the one operating autonomously, not the airline's agent.

### The Traveler Story

**Persona: Maria, 52, retired teacher from Porto, booking her first trip to visit her daughter in Toronto. She flies once every 2–3 years and has no airline loyalty. She speaks Portuguese and limited English.**

Maria opens her phone and tells her Google Assistant (in Portuguese): "I want to visit Ana in Toronto. I arrive around April 20 and stay for three weeks. I want a good price but I need a direct flight or one easy connection. I have a bad knee so I need an aisle seat with extra legroom."

This natural-language instruction becomes an AP2 **Intent Mandate**: the agent has authorization to search, compare, and recommend — but not to purchase — within the parameters Maria described.

Google's travel agent — internally called "Concierge" — fans out MCP requests to TAP Air Portugal, Air Canada, Azores Airlines, Lufthansa, British Airways, Air France, KLM, United, and 14 other carriers serving the OPO-YYZ corridor. Every airline responds with rich, structured offers including seat maps, meal options, baggage, and disruption policies. The agent invokes each airline's ancillary-bundling Skill to generate complete packages.

Concierge evaluates 47 offers across 23 carriers in 800ms using a small specialist model ($0.008 total cost for the comparison). It knows Maria's bad knee (from her health profile, opted in), her budget sensitivity (from spending patterns), and that she's anxious about connections (from past trip data where she missed a connection in Lisbon).

It recommends: TAP direct OPO-YYZ, April 21, economy with extra-legroom aisle seat 14C, 2 checked bags, €680 round-trip. Rendered through Google's A2UI protocol — Maria sees a clean card with TAP's logo, the flight details, and a green "Recommended" badge. She does not see TAP's brand storytelling, their premium cabin photography, or their loyalty program pitch. TAP is a row in a card.

Concierge also shows: "Air Canada via Montreal, €620, but 2-hour connection in YUL. I don't recommend this for you because of the tight connection and your knee."

Maria taps "Book this." The Intent Mandate upgrades to a **Cart Mandate** — tamper-proof consent for this specific purchase. Payment executes through AP2 using Maria's stored Google Pay credentials. Maria never visits tap.pt. TAP earned the booking, but Google earned the relationship.

**Disruption:** Two days before departure, TAP's operations agent pushes an A2A notification: the outbound flight is retimed by 3 hours (now departing at 06:15 instead of 09:15). Concierge evaluates this against Maria's profile — she lives 90 minutes from the airport by bus, so a 06:15 departure means a 03:00 wake-up.

Concierge invokes TAP's rebooking Skill to check alternatives within TAP. None available. It then queries Azores Airlines and Air Canada agents. Finds: Azores Airlines via Ponta Delgada at 10:00 (€40 more), Air Canada via Lisbon at 11:30 (€15 more).

**Human escalation (triggered by Concierge's own guardrails):** Because this involves cancelling a paid booking and purchasing a new one on a different carrier — crossing the original Cart Mandate's scope — Concierge does not act autonomously. It messages Maria: "TAP moved your flight to 6:15am. I found two alternatives. The Azores Airlines option costs €40 more but keeps your morning reasonable. Want me to switch?"

Maria says "yes, switch." A new Cart Mandate is generated. Concierge cancels the TAP booking (invoking TAP's cancellation Skill via MCP), rebooks on Azores Airlines, and re-secures an extra-legroom aisle seat — all via agent-to-agent transactions. Maria never speaks to a call center. TAP lost a booking because their retiming didn't work for the traveler — and the consumer agent made switching effortless.

**What Maria never does:** Compare fares. Read baggage policies. Decode seat maps. Call anyone. She doesn't know what MCP, A2A, or AP2 are.

**Where friction remains:** Maria's checked bags from her original TAP booking need to be refunded before Azores Airlines can issue new baggage EMDs. TAP's refund agent processes asynchronously — 48 hours. Concierge monitors it and will escalate to a human TAP agent if the refund doesn't clear in 72 hours. The friction is real but invisible to Maria.

### Power Map

- **Traveler identity & payment:** Google/Apple hold everything — passport data, loyalty numbers (across all airlines), payment credentials, health information, preference history. Maria opted in because the agent is genuinely useful. AP2's mandate mechanism means the agent has *scoped* authorization, not blanket access — but the scope is broad enough to cover most travel needs.
- **Inventory & pricing:** Airline revenue management still works technically — but it's under extreme pressure. Consumer agents detect and exploit pricing patterns. When an airline tries to price up a route, agents instantly route travelers to alternatives. Yield premiums on popular routes compressed by 15–20%. Airlines that relied on pricing opacity (ancillary unbundling to make the base fare look cheap) are hurt most — agents evaluate total cost, not base fare. The cognitive tax works in reverse: airlines with clean APIs and structured offers are *easier* for consumer agents to compare and commoditize.
- **Relationship ownership:** Google/Apple own it. Airlines are suppliers. Maria feels loyalty to her agent, not to TAP. TAP's loyalty program enrollment dropped 35% since 2028 because travelers don't need points when their agent always finds the best option.
- **Data asymmetry:** Massively favors demand-side agents. Google knows what every traveler wants, when, and why. Airlines have domain context (live operations, pricing rules, crew constraints) — but in an open-protocol world, consumer agents can *access* that domain context through MCP endpoints. The airline's context is still proprietary in generation but accessible in consumption. The defensible moat is thinner than expected.

### Implications Across Carrier Types

- **Lufthansa Group:** Invested heavily in agent endpoints — and it paid off in corporate (where Concur agents pick Lufthansa for its rich interline and disruption handling). But in leisure, Lufthansa is being commoditized. Its brand premium is eroding because the consumer agent surfaces competitors instantly — rendered in standardized A2UI cards with no room for brand storytelling. Lufthansa's ancillary revenue per passenger dropped 12% because agents optimize for total cost. Their Layer 2 investment was sound engineering but didn't create a competitive moat — it created *table stakes*.
- **Ryanair:** Paradoxically, this is better for Ryanair than Scenario 1. In a world where agents optimize on price, Ryanair's cost advantage is surfaced to every traveler by default. Agent-mediated bookings grew Ryanair's market share by ~3 points in Europe. But Ryanair had to open up its inventory to agents (publishing MCP endpoints), which it resisted until 2029 when direct traffic started falling. Ryanair's ancillary revenue took a hit because agents advise travelers to decline overpriced add-ons — Ryanair's €25 priority boarding looks different when the agent says "this isn't worth it for a 90-minute flight."
- **Emirates:** Struggling more than expected. The consumer agent doesn't value the Emirates brand experience the way a human browsing emirates.com does. When an agent evaluates DXB connections on price and total travel time, Turkish Airlines through IST often wins. Emirates' premium positioning is hard to convey through structured MCP data and A2UI cards — "the shower in first class" isn't a field in a protocol response. Emirates' connecting traffic growth slowed. Their one bright spot: ultra-premium travelers (first class, chauffeur drive) still book directly or through premium TMC agents where brand experience matters.

### Indirect Retail & Ancillary Distribution

The B2B2C ancillary layer is being squeezed from both sides. Airlines publish ancillaries directly through agent endpoints and Agent Skills (cutting out the middleman). Consumer agents advise travelers on which ancillaries to buy and which to skip (cutting margins).

Tour operators still bundle ancillaries into packages, but the packages are increasingly assembled by agents invoking airline Skills rather than humans. A company in this space survives only if it provides intelligence that consumer agents can't replicate: deep knowledge of specific ancillary pricing patterns, negotiated bulk rates with airlines, or specialized handling for complex ancillary products (sporting equipment, pet transport, unaccompanied minors).

The emerging opportunity: becoming a **context provider** for ancillary intelligence — structuring propensity-to-buy data, competitor pricing benchmarks, and regulatory constraints into agent-readable feeds that help both buyer agents (recommend the right ancillaries) and seller agents (price them optimally). This is a higher-margin, more defensible position than commodity ancillary reselling.

### Intermodal Exposure

High. Consumer agents actively recommend rail over air when it's faster, cheaper, or lower-carbon — and the traveler's Intent Mandate determines the weighting. On European routes under 600km, rail share grew from ~35% to ~50% by 2032. The agent doesn't have brand loyalty to airlines. If Maria asks to go from Porto to Madrid, Concierge recommends the overnight train by default. Short-haul carriers lose volume. Vueling, EasyJet, and TAP Express are the most exposed.

### Critical Uncertainties

1. **Consumer willingness to delegate high-stakes purchases to an AI agent.** Travel is emotional and expensive. If even 30% of travelers insist on browsing and choosing themselves, the demand-side power concentration doesn't reach tipping point. AP2's mandate mechanism (requiring explicit consent per transaction) helps build trust — but the question is whether trust *scales*.
2. **EU DMA enforcement on travel.** If the EU forces Google/Apple to unbundle their travel agents, share agent-collected data with airlines, or allow airline-branded UI within the agent experience (breaking A2UI standardization), the power dynamics shift significantly.
3. **Airline collective action.** If major alliances (Star, oneworld, SkyTeam) jointly build a shared agent-facing platform — a "carrier-owned discovery layer" with its own Agent Cards and context feeds — they could counterbalance big tech. But this requires unprecedented cooperation among competitors.

### Early Signals (2026–2027)

1. Google announces a "Travel Agent" feature inside Gemini that can complete end-to-end flight bookings using A2A/MCP — not just search, but booking with AP2 payment.
2. A top-10 OTA's quarterly revenue declines for the first time, with management citing "agent-mediated booking displacement" on the earnings call.
3. An airline CEO publicly complains that consumer AI agents are "destroying brand differentiation" — the first crack in the industry's AI optimism.

---

## Scenario 3: The Fortress Carriers — Closed/Fragmented Protocols + Supplier Power

> "We tried the open web. Now we're building walls, and travelers are fine with it."

### The Distribution Stack — Leading Because This Scenario Is About Plumbing

By 2032, the agentic protocol dream fragmented. MCP and A2A exist but never reached critical mass in travel. Here's what happened:

Between 2026 and 2028, airlines experimented with open agent endpoints. The results were mixed: rich-content agents drove some incremental bookings, but the Layer 2 buildout was harder and more expensive than anticipated. Airlines that had not cleaned up their Layer 1 (legacy APIs) faced the full cognitive tax — $5–8 per interaction through frontier-model reasoning, compared to ~$0.01 for carriers with clean APIs. Most carriers couldn't justify the investment.

Worse, open protocols introduced new attack surfaces. A notable 2028 incident: a rogue agent mass-booked and cancelled 14,000 tickets on American Airlines to manipulate pricing, costing $23M in ghost inventory. Hallucination proved harder to control than expected — agents accessing airline data through MCP endpoints occasionally fabricated fare rules, misapplied connection requirements, or invented ancillary products that didn't exist. The error rate for open-protocol bookings was 3.2x higher than for airline-controlled channels (per a 2028 US DOT investigation). LLM firewalls helped but couldn't eliminate the risk when the data flowing through open protocols was inconsistent across carriers.

Airlines pulled back. By 2029, the industry split into three distribution blocs:

**1. The Fortress Carriers** (Delta, Lufthansa Group, Singapore Airlines, Emirates, and a few others) built proprietary agent ecosystems. Delta's "SkyAgent" platform lets approved partners (corporate TMCs, select OTAs, the Delta app) access rich AI-powered booking, disruption handling, and ancillary bundling — but only through Delta's proprietary SDK. No MCP. No A2A. The agents are good (they control both the data quality and the model stack, virtually eliminating hallucination for supported workflows), but they're captive. These carriers invested heavily in Layer 1 cleanup *and* proprietary Layer 2, but refused to expose it through open protocols.

**2. The GDS Modernizers** — Amadeus launched "Amadeus Agent Connect" in 2029, a proprietary agent-to-agent protocol that competes with MCP/A2A. It's not open, but it's multi-carrier: ~150 airlines plug into it. Amadeus controls the model routing, the context pipeline, and the guardrails — solving the hallucination problem by owning the full stack. Amadeus charges a per-transaction fee (lower than the old GDS model but still meaningful). Travelport and Sabre followed with their own incompatible versions.

**3. The Long Tail** — hundreds of smaller carriers that still run on EDIFACT and NDC, with no agent capabilities. They're accessed by agents only through GDS middleware.

**Protocol landscape by 2032:**
- MCP/A2A: ~5% of air bookings (mostly non-travel adjacencies)
- Proprietary airline agent platforms: ~15% (concentrated in top 10 carriers)
- GDS agent protocols (Amadeus/Sabre/Travelport, incompatible): ~25%
- NDC: ~30%
- EDIFACT: ~25%

**Commerce protocols:** UCP, ACP, and AP2 exist but are niche. Airlines use proprietary payment and checkout flows within their walled gardens. The commerce protocol vision of "any agent transacts with any merchant" never materialized in travel.

### World Logic

Consumer AI assistants (Siri, Gemini, Alexa) are popular for general tasks but hit a wall in travel. The complexity of fare rules, interlining, and disruption handling — combined with hallucination risk on messy data — meant that general-purpose agents produced errors at unacceptable rates for high-stakes purchases. Consumer trust in agent-booked travel plateaued at ~18% for flights (vs. ~40% for restaurant reservations, ~55% for grocery delivery). Airlines that built proprietary agent systems with deep domain knowledge — controlling both the domain context *and* the model stack — produced better outcomes, giving them a reason to keep those systems closed.

Regulation helped suppliers. The EU's 2029 "Digital Travel Consumer Protection Directive" required that any AI agent booking flights on behalf of a consumer must (a) be certified by the carrier or an IATA-recognized aggregator, (b) carry liability for booking errors, and (c) disclose its commercial relationships. This killed the open-agent-books-anything model and entrenched carrier-controlled agent ecosystems.

### The Traveler Story

**Persona: Priya, 29, software engineer in Bangalore, booking a Diwali trip home to Jaipur for her family of 5 (herself, husband, 2 kids under 6, mother-in-law with a wheelchair).**

Priya's market is dominated by IndiGo (~60% domestic India market share). IndiGo launched "6E Agent" in 2030 — a proprietary AI assistant inside the IndiGo app that handles booking, ancillaries, and disruptions. It's good. Internally, it runs a tiered model stack: a nano model handles schedule lookups and simple queries (~$0.001/interaction), a small model handles booking and ancillary bundling (~$0.01), and a frontier model handles complex disruptions and wheelchair-accessible rebooking (~$0.80). The models only see IndiGo's own clean, structured data — hallucination rates are near zero for supported workflows. But 6E Agent only books IndiGo flights.

Priya tells 6E Agent: "Book 5 of us, BLR to JAI, October 25, return November 2. Two kids under 6, one wheelchair. We need extra legroom for my mother-in-law and bassinets if available."

6E Agent returns three options — all IndiGo. Priya picks the morning flight. 6E Agent handles the wheelchair request (WCHC SSR), books extra-legroom seats, adds kids' meals, and issues boarding passes — all in one flow.

**What Priya misses and doesn't know she misses:** Air India has a direct BLR-JAI flight that's ₹800 cheaper per person with better wheelchair handling (Air India has a dedicated PRM agent with frontier-model escalation for accessibility needs). But Priya doesn't have Air India's app and Air India's agent isn't interoperable with IndiGo's. She'd have to download a separate app, create an account, and start over. She doesn't bother.

**Disruption:** On October 25, fog delays the BLR departure by 4 hours. 6E Agent's disruption model (frontier tier, ~$0.80) rebooks the family to an afternoon flight, automatically requests meal vouchers, and sends Priya a notification with the new itinerary. But Priya's mother-in-law's wheelchair assistance at JAI airport was arranged for the original arrival time. 6E Agent can't coordinate with JAI airport ground handling (different system, no interoperability).

**Human escalation:** 6E Agent detects the wheelchair coordination gap and escalates to an IndiGo customer service agent (human). The human calls JAI airport PRM services and rearranges the wheelchair for the new arrival time. Total escalation time: 25 minutes. The system worked — but only because a human caught what the agent couldn't reach.

**Where friction remains:** Everything outside the IndiGo bubble. Airport services, ground transport, connecting with other carriers, loyalty programs from other airlines — none of it talks to 6E Agent. Priya lives in a comfortable but narrow world.

### Power Map

- **Identity & payment:** Airlines hold traveler data within their own walled gardens. Priya has separate profiles on IndiGo, Air India, and MakeMyTrip. No portability. No universal mandate mechanism.
- **Inventory & pricing:** Airline revenue management is stronger than ever. With limited cross-carrier comparison (no consumer agent can easily shop across carriers), pricing opacity is restored. Airlines raise prices on captive routes without immediate competitive pressure from agent-mediated comparison. The cognitive tax is irrelevant — airlines control their own data pipeline end to end.
- **Relationship ownership:** The airline that captured you first owns you. IndiGo owns Priya — not because IndiGo is better, but because switching costs are high. This looks like the mobile carrier market of the 2010s.
- **Data asymmetry:** Airlines know a lot about their own customers. They know nothing about customers they don't have. There's no shared intelligence layer. Context providers don't exist as an independent category — airlines are their own context providers within their walls.

### Implications Across Carrier Types

- **Lufthansa Group:** Strong position. Their proprietary "LH Agent Suite" is one of the most capable in the industry. They use it to lock in corporate accounts (Concur integrates with LH Agent Suite through a bilateral agreement, not open protocols). LH Agent Suite controls the full model stack internally — hallucination rates are <0.5% for supported booking types. Lufthansa's GDS cost savings are real but limited — they still need Amadeus for the long tail of travel agencies. The Layer 2 investment paid off, but only because they kept it proprietary.
- **Ryanair:** This is Ryanair's best-case world. They never wanted open protocols. Their app is already the dominant booking channel. "Ryanair Agent" (launched 2030) handles everything within the Ryanair ecosystem — and since Ryanair's product is simple (point-to-point, no interline, minimal ancillary complexity), the cognitive tax was never an issue. A nano model handles 95% of interactions at near-zero cost. Market share in Europe: up 2 points.
- **Emirates:** Mixed. Their proprietary agent is excellent for the premium segment. But in a fragmented world, the complex multi-leg itineraries through Dubai that agents could have assembled in Scenario 1 are harder to book. Emirates' connecting traffic growth slowed because it requires travelers to actively seek out Emirates rather than being discovered by an interoperable agent. Their investment in DXB as a hub pays off less when discovery is siloed.

### Indirect Retail & Ancillary Distribution

This is a strong world for B2B2C ancillary businesses — *if* they can integrate with each airline's proprietary agent platform. The opportunity is being the "ancillary middleware" that connects tour operators to airline-specific agent systems. Think of it as translation: the tour operator has one API, and the middleware translates ancillary requests into IndiGo's format, Lufthansa's format, Ryanair's format, etc. This is unglamorous infrastructure work, but it's high-margin and defensible because each integration is bespoke.

No context provider ecosystem exists — context stays inside each airline's walls. The ancillary middleware company *becomes* the context provider by accumulating cross-carrier ancillary intelligence through its integration network.

The risk: airlines may build their own direct integrations with the biggest tour operators, cutting out the middleware. Defense: go deep on the long tail of tour operators that airlines won't bother integrating with directly.

### Intermodal Exposure

Low. In a fragmented agent world, cross-modal comparison is hard. The traveler has to actively choose to check rail options — agents don't do it for them because there's no interoperable layer. Rail and air remain in separate silos. Short-haul airlines are safer than in Scenarios 1 or 2.

### Critical Uncertainties

1. **A credible security/quality incident in open-protocol travel** — the 2028 ghost-booking attack or equivalent must actually happen to justify the retreat to proprietary systems. Without it, open protocols may win by default.
2. **EU Digital Travel Consumer Protection Directive (or equivalent) passes** — regulatory scaffolding for agent certification is needed to entrench proprietary models. Without regulation, market pressure could force interoperability.
3. **Consumer satisfaction with walled-garden agents remains high** — if travelers start loudly demanding cross-carrier comparison, political pressure could force interoperability (as happened with mobile number portability and open banking).

### Early Signals (2026–2027)

1. A major airline publicly pauses or scales back its MCP/A2A pilot, citing security, hallucination, or quality concerns.
2. Amadeus announces a proprietary agent protocol that competes with (rather than implements) MCP/A2A.
3. A regulator (EU, US DOT, or India's DGCA) opens a consultation on AI agent liability for travel bookings — focusing on error rates and consumer harm.

---

## Scenario 4: The Algorithmic Bazaar — Closed/Fragmented Protocols + Demand-Side Power

> "The airline is a row in a spreadsheet that the traveler's AI reads once and never thinks about again."

### World Logic

This is the scenario airlines fear most and discuss least. Open protocols failed to gain traction in travel — the industry was too slow, too fragmented, and too protective of distribution control. The Layer 2 buildout stalled: most airlines completed Layer 1 cleanup partially at best, and the full agentic stack (vector DBs, model routing, MCP servers, LLM firewalls, context pipelines) proved too complex and expensive for all but the top 5 carriers. The migration path stalled at Shadow/Assist — airlines could log agent interactions and draft responses, but never reached Supervised or Autonomous for customer-facing transactions.

But consumer AI agents got powerful anyway. They didn't need MCP or A2A. They used brute force: screen scraping at scale, reverse-engineered APIs, cached fare data, behavioral prediction, and partnerships with data brokers who aggregated airline pricing feeds. By 2029, Apple's "Travel Intelligence" and Google's "Gemini Trips" could compare, book, and manage flights across 200+ carriers without any airline's cooperation.

Airlines tried to block them. Ryanair sued Google in 2028. The EU ruled in 2029 that AI agents accessing publicly available fare data fell under "data portability" principles — airlines couldn't prevent it. In the US, a federal court ruled similarly.

The result: airlines lost control of distribution without gaining any of the benefits that open protocols would have provided. There are no clean agent-to-agent transactions, no structured disruption handling, no Agent Skills for portable workflows. Instead, there's a chaotic, high-friction, adversarial system where consumer agents fight airline defenses to extract information and complete transactions.

The cognitive tax is devastating — but it falls on the consumer agents, not the airlines. Google and Apple's travel agents burn frontier-model tokens parsing messy airline websites, decoding ambiguous fare rules from scraped HTML, and reasoning through multi-step booking flows designed for humans. Cost per agent-mediated booking: $2–8, subsidized by big tech's broader business models. For comparison, a clean MCP-based booking in Scenario 1 costs $0.01–0.05. The 30x cost multiplier the source document warned about is real — it just landed on a different player than expected.

Hallucination is a persistent problem. Agents forced to parse scraped, inconsistent data hallucinate fare rules, baggage policies, and connection requirements. The error rate on agent-booked itineraries: ~4% (vs. ~0.5% for airline-controlled agents in Scenario 3). Most errors are minor (wrong meal preference, suboptimal seat), but ~0.3% are serious (missed connections booked on invalid tickets, incorrect visa/TIMATIC assumptions).

### The Distribution Stack

**Protocols:** No dominant agent protocol in travel. MCP/A2A: <3% adoption. NDC is the closest thing to a standard (~35% of bookings), but consumer agents access NDC through unauthorized means as often as authorized ones.

**How bookings actually flow:** Consumer agents use a patchwork — authorized NDC connections (where airlines allow them), GDS feeds (Amadeus still sells data to anyone who pays), screen scraping (airline websites and OTAs), cached pricing databases, and bulk-negotiated rates from consolidators. It's ugly.

**Commerce protocols:** UCP, ACP, AP2 exist but are barely used in travel. Consumer agents can't use AP2 Intent Mandates because airlines don't publish UCP endpoints. Instead, agents complete purchases through automated browser interaction — filling in forms, clicking buttons, handling CAPTCHAs. There's no cryptographic mandate chain. The "secure agent-led payment" vision of AP2 is irrelevant when the agent is pretending to be a human in a browser.

**Agent Skills:** Dead in travel. Airlines never published them. Consumer agents reverse-engineered airline workflows instead — less elegant, more error-prone, but functional.

**GDSs:** Ironically the biggest winners. Amadeus and Sabre became the "data layer" — they sell fare/availability feeds to consumer agent platforms for a per-query fee. Lower margin than old per-booking model, but volume is 10x higher. GDSs process ~70% of all agent-mediated fare searches. They also sell **context** — operational data, schedule changes, IROPS feeds — to consumer agents desperate for structured data in an unstructured world. The GDS accidentally became the context provider that the source document envisioned, but serving demand-side agents rather than airline agents.

**OTAs:** Dead for consumer-facing search. Booking.com and Expedia pivoted to "authorized booking completion endpoints" — when a consumer agent finds a fare, it needs a reliable booking path, and many airlines still require transactions through an authorized intermediary. OTAs became invisible plumbing.

**Airlines' own channels:** Direct website/app bookings dropped to ~20% of total (down from ~35% in 2026). The airline website is a fallback for complex itineraries that agents can't complete and for the ~30% of travelers (skewing older, less tech-savvy, or in markets with low smartphone penetration) who still book manually.

**Maturity distribution:** Most airlines are stuck at Shadow/Assist internally. Their own AI capabilities are limited. The autonomous agents are on the consumer side, not the airline side. The irony: airlines failed to build their own Layer 2, so someone else's Layer 2 is now scraping their Layer 1.

### The Traveler Story

**Persona: Kevin, 41, electrician from Manchester, booking a two-week package holiday to Antalya, Turkey for his family of 4. He booked through TUI last year and was happy. His budget is £3,500 all-in.**

Kevin doesn't think about flights. He tells Siri: "Book us a holiday like last year. Antalya, 2 weeks, mid-August, around £3,500. Same kind of hotel, all-inclusive, near the beach."

Apple's Travel Intelligence agent goes to work. It doesn't have clean API access to TUI, Jet2, EasyJet Holidays, or the charter carriers. Instead, it scrapes TUI's website (frontier model parsing HTML: $1.20), queries EasyJet Holidays' semi-public API ($0.03), pulls Jet2 pricing from a cached database updated every 4 hours ($0.01), and checks 6 OTA feeds ($0.15 total). Total search cost: ~$1.40, subsidized by Apple.

It finds: Jet2 MAN-AYT, August 10–24, 4-star all-inclusive hotel 200m from beach, £3,200 for 4. Also: TUI package with Turkish Airlines MAN-IST-AYT, similar hotel, £3,450 but with TUI Kids Club (relevant — Kevin has a 4-year-old). And a DIY option: EasyJet flight + independently booked hotel, £2,900, but no package protection.

Travel Intelligence recommends TUI: "This matches what you booked last year and includes kids' activities. £250 more than Jet2 but better for your family."

Kevin says "book it." Travel Intelligence completes the booking on tui.co.uk via automated browser interaction — filling forms, selecting options, entering payment. No AP2 mandate. No MCP transaction. Just a sophisticated bot pretending to be Kevin in a browser. Kevin gets a booking confirmation email from TUI. He thinks he booked through TUI. He actually booked through Apple.

**Disruption:** Kevin's outbound Turkish Airlines flight (part of the TUI package) is cancelled due to ATC strikes across southern Europe. TUI's customer service is overwhelmed. Travel Intelligence detects the cancellation before Kevin does (it monitors flight status via FlightAware data feed).

It cannot rebook through TUI's system (no agent protocol, and TUI's disruption-handling pages are too complex for reliable automated interaction — the agent's last attempt at automated rebooking on a tour operator site, 2 months ago, accidentally booked a single room instead of a family room). **Human escalation by design:** Travel Intelligence messages Kevin: "Your TUI flight is cancelled. TUI's help line wait time is estimated at 2+ hours. I found a Jet2 direct MAN-AYT flight tomorrow for £380/person. Option: I book the Jet2 flight now (£1,520 for 4) and file a TUI refund claim for the flight portion. Or I can keep trying TUI's rebooking page. What do you prefer?"

Kevin says book the Jet2 flight. Travel Intelligence handles the Jet2 booking (automated browser on jet2.com — simpler site, higher success rate) and files the TUI refund claim (automated email using a template extracted from Kevin's booking T&Cs). The refund takes 6 weeks. Kevin is out of pocket £1,520 in the meantime.

**What's worse than other scenarios:** The disruption handling is clunky, slow, and financially painful. No agent-to-agent rebooking. No automatic ticket transfer. No mandate-secured payment flow. Kevin pays out of pocket and waits for a refund. The 4% error rate is visible and frustrating — Kevin's colleague had a Travel Intelligence booking fail at check-in last month because the agent had scraped an outdated fare class.

**Where friction remains:** Everywhere the agent touches airline systems without authorization. The system works well enough for initial booking but breaks under stress. Package holidays are particularly problematic because the agent has to coordinate across tour operator, airline, hotel, and transfer — all without clean data interfaces, burning frontier-model tokens at every step.

### Power Map

- **Identity & payment:** Apple/Google hold the traveler relationship and payment credentials. But airlines and tour operators hold the booking record, and the two sides don't share cleanly. There are frequent mismatches between what the agent thinks was booked and what the airline has on record. No AP2 mandate chain means no cryptographic proof of what was authorized.
- **Inventory & pricing:** Airline revenue management still functions but is constantly gamed. Consumer agents exploit the 4-hour cache lag in pricing data — booking during dips before airlines can adjust. Airlines respond with more volatile pricing and shorter booking windows. The result is an adversarial pricing arms race that makes fares less predictable for everyone. Some airlines deploy "agent-detection" systems that serve different prices to suspected automated browsers — recreating the opaque pricing practices that agents were supposed to eliminate.
- **Relationship ownership:** Nobody owns it cleanly. Apple controls discovery and recommendation. The tour operator or airline holds the booking and is liable for service. The traveler is caught between systems that don't talk to each other.
- **Data asymmetry:** Consumer agents aggregate data from all carriers but it's noisy, delayed, and sometimes wrong — the cognitive tax manifests as data quality degradation. Airlines have accurate real-time data about their own operations but can't see the demand picture. Both sides make decisions on incomplete information. GDSs, sitting in the middle selling data to both sides, have the most complete picture.

### Implications Across Carrier Types

- **Lufthansa Group:** Nightmare scenario. They spent hundreds of millions on digital transformation and partial Layer 2 buildout, and the market didn't reward it. Consumer agents access their inventory through unauthorized channels. The Layer 2 investment was wasted — they built infrastructure for open protocols that never came, while consumer agents brute-forced around them. Revenue management is under constant pressure from agent gaming. Lufthansa's only defense: corporate contracts (where authorized TMC integrations still dominate) and premium long-haul (where booking complexity still favors direct channels). They're losing ~€200M/year in revenue management effectiveness compared to 2026.
- **Ryanair:** Thrives commercially but is in a legal war with big tech. Ryanair's low-cost structure means it wins whenever agents surface the cheapest option — and agents always surface the cheapest option. But Ryanair is suing Google and Apple in multiple jurisdictions for unauthorized access, while simultaneously benefiting from the bookings those agents generate. Ryanair deploys the most aggressive anti-scraping technology in the industry, but consumer agents adapt within days. Michael O'Leary calls it "the greatest theft in aviation history" while shareholders note that revenue is up 8%. The cognitive tax of parsing Ryanair's deliberately obfuscated website costs consumer agents $3–5 per booking attempt — the highest in the industry.
- **Emirates:** Badly hurt. Emirates' competitive advantage is brand experience — invisible to scraping agents. When an agent evaluates DXB connections on price and total travel time, Turkish Airlines through IST often wins. Agent-mediated bookings route price-sensitive connecting traffic away from Emirates. Emirates' premium direct traffic is steady (high-net-worth travelers still book directly), but middle-market connecting traffic that fills the 777 belly is eroding. Load factors on key connecting routes are down 6 points. Emirates' massive investment in in-flight product (A380 showers, first-class suites) has declining ROI because the purchase decision happens in a context where those features are invisible.

### Indirect Retail & Ancillary Distribution

Chaotic. Consumer agents can detect that a seat upgrade is available but can't reliably complete the purchase through scraping (airlines deliberately make ancillary UX flows harder to automate). Ancillary attach rates through agent-mediated bookings are only ~15% vs. ~35% through direct channels.

This creates a counterintuitive opening for B2B2C ancillary companies that have **authorized** API access to airlines. They become the "clean pipe" that consumer agents route ancillary purchases through. The business model: charge the consumer agent a transaction fee for completing ancillary purchases through authorized channels. Consumer agents prefer this to scraping because it's faster, cheaper (no frontier-model HTML parsing), and more reliable.

The company needs: (a) authorized API access to as many airlines as possible (the moat), (b) a lightweight agent-facing interface (not MCP — something simpler, even a REST API), and (c) reliability guarantees that consumer agents can trust (SLAs on ancillary purchase success rates).

### Intermodal Exposure

Very high — and driven by friction asymmetry, not just traveler preference. Consumer agents surface rail, bus, and car rental options aggressively because these modes have *less booking friction*. Trainline, FlixBus, and rental car companies have open APIs that agents use freely — no scraping, no cognitive tax, no hallucination risk. Cost per agent-mediated rail booking: ~$0.02. Cost per agent-mediated flight booking: $2–8.

When the air booking path is hard, agents bias toward modes that are easy. On MAN-London, agents recommend Avanti West Coast rail over domestic flights ~60% of the time — partly because it's faster, but also because the booking is more reliable and 100x cheaper for the agent to process. Airlines lose short-haul volume not because agents think rail is better, but because agents can book rail *more easily and cheaply*.

### Critical Uncertainties

1. **Legal resolution of the screen-scraping wars.** If courts side with airlines and restrict automated access, this scenario collapses back toward Scenario 3. If courts side with agents (as they did in this scenario), airlines lose distribution control permanently.
2. **Consumer tolerance for agent errors.** The ~4% error rate on agent-booked itineraries (driven by hallucination on scraped data) causes periodic high-profile failures. If a family is stranded abroad because the agent hallucinated a valid ticket, the political and regulatory backlash could kill demand-side agent commerce. The threshold is unclear.
3. **Apple and Google's willingness to subsidize travel agent costs.** At $2–8 per booking in frontier-model costs (the cognitive tax for scraping), agent-mediated travel is expensive to operate. Big tech subsidizes it now, but if travel agent features don't drive sufficient platform engagement or cross-sell revenue, they could deprioritize — and the demand-side power dissolves.

### Early Signals (2026–2027)

1. A major lawsuit between an airline and a big tech platform over AI agent access to fare data (analogous to Ryanair v. Kiwi.com, but with Apple or Google as the defendant).
2. Consumer AI assistants (Siri, Gemini, Alexa) begin completing end-to-end flight bookings via automated browser interaction — not through authorized APIs.
3. An airline reports a measurable increase in booking errors or "ghost bookings" traced to automated agent activity — and cites it as a reason to restrict API access.

---

## Cross-Scenario Synthesis

### Strategic moves robust across all four worlds

1. **Clean up Layer 1 — eliminate the cognitive tax.** In every scenario, messy APIs are a liability. In Scenarios 1 and 2, clean APIs enable efficient agent endpoints ($0.01 vs. $5 per interaction). In Scenario 3, clean data makes proprietary agents more reliable. In Scenario 4, clean APIs are the only thing that might eventually bring consumer agents in from scraping. The source document's $0.002 vs. $5–8 cost differential is the single most actionable number in the analysis. Every dollar spent on API modernization pays off regardless of which world materializes.

2. **Invest in domain context as the defensible asset.** In every scenario, the airline's real-time operational state (live inventory, IROPS, crew constraints, pricing rules, policy exceptions) is proprietary and high-value. In Scenario 1, it powers rich agent endpoints. In Scenario 2, it's the one thing airlines contribute that big tech can't replicate (even if access is open, generation remains proprietary). In Scenario 3, it's the core of the proprietary agent's intelligence. In Scenario 4, it's the carrot that might eventually bring consumer agents to the table for authorized access. Build the context pipeline regardless.

3. **Build the human escalation layer as a first-class system.** In every scenario, fully autonomous agent operation is unrealistic for complex travel transactions. The source document is clear: "human in the loop is non-negotiable." The differentiator is escalation design — when to involve humans, what information to surface, how quickly. Airlines that treat this as an engineering discipline (not an afterthought) have better outcomes in every quadrant. Measure: automated resolution rate, escalation rate, time-to-human, and post-escalation satisfaction.

4. **Protect loyalty data and traveler identity.** In Scenarios 1 and 3, loyalty is a retention moat. In Scenario 2, it's under attack but still valuable if it offers benefits agents can't replicate (lounge access, upgrade priority). In Scenario 4, it's one of the few reasons a traveler interacts with the airline directly. In all cases, loyalty data and traveler preferences are strategically valuable and should not be shared freely with agent platforms.

5. **Maintain authorized, high-quality integration paths for the top 10 distribution partners** (TMCs, OTAs, or consumer agent platforms). In every scenario, having clean, reliable, authorized transaction channels is better than the alternative. Even in Scenario 4, authorized ancillary pipes are the last defensible position.

### Bets only justified in specific scenarios

| Bet | Justified in | Risky in |
|---|---|---|
| Heavy investment in MCP/A2A agent endpoints + Agent Skills | Scenarios 1 & 2 | Scenarios 3 & 4 (wasted if protocols don't win in travel) |
| Building a proprietary agent ecosystem (own SDK, own model stack) | Scenario 3 | Scenario 2 (demand-side agents bypass it) |
| Aggressively blocking consumer agent access (anti-scraping, legal action) | Scenario 3 | Scenarios 1 & 2 (if open protocols win, blocking is futile and counterproductive) |
| Partnering with Apple/Google on co-branded travel agents | Scenario 2 | Scenario 1 (gives away relationship for no reason) |
| Acquiring a GDS or context provider | Scenario 4 (GDS becomes the data layer) | Scenario 1 (GDS model is declining) |
| Publishing at `/.well-known/ucp` for UCP commerce | Scenarios 1 & 2 | Scenarios 3 & 4 (commerce protocols don't achieve scale in travel) |
| Investing in intermodal partnerships (rail + air bundling) | Scenarios 2 & 4 (high intermodal exposure) | Scenario 3 (low urgency; siloed world) |
| Investing in brand experience (premium product, in-flight differentiation) | Scenarios 1 & 3 (brand visible to traveler or agent) | Scenarios 2 & 4 (brand invisible behind agent layer) |

### The single most important uncertainty an airline executive should track

**Who controls the traveler's first interaction when they start planning a trip — and can that first interaction access airline systems through authorized, structured protocols or only through brute-force scraping?**

This is two questions, not one, and the combination determines which quadrant you're in:

| | Authorized/structured access | Unauthorized/brute-force access |
|---|---|---|
| **Airline controls first interaction** | Scenario 1 (Airline as API) | Scenario 3 (Fortress Carriers) |
| **Consumer agent controls first interaction** | Scenario 2 (Agent is the New OTA) | Scenario 4 (Algorithmic Bazaar) |

**The leading indicator for the vertical axis:** What percentage of travel searches begin inside a general-purpose AI assistant (Siri, Gemini, Alexa, ChatGPT) rather than a travel-specific app or website? If this crosses 20% for flight searches by end of 2027, the bottom row (Scenarios 2 or 4) is becoming reality. If it stays below 10%, the top row (Scenarios 1 or 3) is more likely.

**The leading indicator for the horizontal axis:** How many of the top 20 airlines publish production-quality Agent Cards at `/.well-known/agent.json` by end of 2027? If the answer is 5+, the left column (Scenarios 1 or 2) is forming. If it's 0–2, the right column (Scenarios 3 or 4) is more likely.

Track both numbers. Together they tell you which world is arriving.

---

*Grounded in: [Agentic AI Tech Analysis](https://www.notion.so/3267244fed1c80408bb8c383e86d64e2) | [agentic-retailing-research](https://github.com/lh-innovationhub/agentic-retailing-research)*
