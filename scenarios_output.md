# Travel Distribution in the Agentic Era: Four Scenarios for 2032

---

## Scenario 1: The Airline as API — Open Protocols + Supplier Power

> "We don't have a website anymore. We have 40,000 agent endpoints and the best fare engine on Earth."

### World Logic

Between 2026 and 2032, MCP and A2A matured faster than expected — not because airlines wanted them, but because the developer ecosystem outside travel built critical mass first (fintech, healthcare, logistics), and travel eventually got pulled in. IATA, facing irrelevance, pivoted from resisting to co-opting: it published IATA Agent Standards (IAS) in 2029, essentially a travel-specific profile of MCP/A2A that handles fare rules, EMD issuance, and TIMATIC lookups natively. The key unlock was that 3-4 major airlines (Lufthansa Group, Delta, Singapore Airlines) invested heavily in agent-facing infrastructure starting in 2027, proving that airlines publishing rich endpoints could capture higher-yield bookings while cutting GDS fees. Crucially, regulators stayed hands-off on agent-mediated commerce — the EU's AI Act applied to consumer-facing agents but didn't restrict B2B agent transactions.

### The Distribution Stack

- **Dominant protocols:** MCP/A2A for ~25% of global air bookings by 2032. NDC handles another 30%. EDIFACT still carries ~35% (legacy long tail). Proprietary APIs serve the remaining ~10%.
- **GDSs:** Amadeus survived by becoming an "agent orchestration layer" — it runs MCP-compliant middleware that connects airlines' agent endpoints to consumer agents. Sabre shrank. Travelport was acquired by a private equity firm and runs on life support.
- **Airlines:** The top 20 carriers by revenue (covering ~55% of global ASKs) publish Agent Cards with rich capability descriptions. They serve fare shopping, booking, ancillary bundling, disruption handling, and loyalty transactions through agent endpoints. Smaller carriers piggyback on Amadeus's orchestration layer or IATA's shared infrastructure.
- **OTAs:** Booking.com and Expedia still exist but are transitioning from consumer-facing search engines to "meta-agent platforms" — their agents negotiate with airline agents on behalf of travelers. Their share of direct consumer interaction dropped from ~40% to ~25%.
- **TMCs:** Still dominant in corporate travel (~80% of managed corporate bookings) because corporate policy engines require human-auditable approval chains that agent-to-agent protocols don't yet handle well.
- **Big tech:** Apple and Google offer consumer-facing travel agents (Siri Travel, Gemini Trips) but rely on open protocols to access airline inventory. They didn't build walled gardens because the regulatory environment (EU DMA) prevented preferencing their own services.

### The Traveler Story

**Persona: Yuki, 34, Japanese corporate travel manager booking for a team of 12 engineers traveling Tokyo → Munich for a 2-week project.**

Yuki's company uses SAP Concur, which now has an A2A-compliant agent layer. She tells her agent: "Book 12 people, NRT to MUC, arriving March 3, departing March 17. Business class if under ¥400,000 per person, otherwise premium economy. Everyone needs lounge access and 2 checked bags."

The Concur agent fans out A2A requests to Lufthansa, ANA (Star Alliance partner), JAL, and Emirates. Each airline's agent responds with structured offers — not just fares, but bundled packages including lounge passes, baggage, and seat assignments. The Concur agent evaluates these against Yuki's company travel policy (Star Alliance preferred, maximum connection time 4 hours, no codeshare-only legs).

It comes back with a recommendation: ANA NRT-MUC via FRA, business class, ¥385,000/person, with Star Alliance lounge access included. Lufthansa's own agent offered a slightly cheaper option (¥370,000) but with a 5.5-hour layover in Frankfurt that violated policy.

**Disruption:** On day 3, ANA cancels the return leg due to a typhoon. ANA's disruption agent pushes a rebooking offer via A2A to the Concur agent: next available ANA flight (2 days later) or a Lufthansa flight the next day via FRA. The Concur agent knows the project ends March 17 and 8 of the 12 engineers have connecting domestic flights in Japan on March 18. It selects the Lufthansa option for those 8 and the later ANA flight for the 4 who don't have connections. Yuki approves the plan in one tap. The rebooking, ticket reissue, EMD reissuance for baggage, and lounge access transfer all happen agent-to-agent. Yuki never calls a help desk.

**What Yuki still does herself:** Sets policy parameters. Approves the final plan. Handles the one engineer who insists on an aisle seat and won't let the agent pick.

**Where friction remains:** The interline ticket reissue between ANA and Lufthansa took 6 hours because the EMD standards between the two carriers weren't fully aligned. Yuki's agent flagged this but couldn't resolve it faster.

### Power Map

- **Identity & payment:** The corporation holds payment (via virtual card numbers issued per trip). Traveler identity (passport, visa) is held in the corporate travel profile managed by Concur. Airlines see it only at booking time.
- **Inventory & pricing:** Airline revenue management is intact and arguably stronger — airlines can now price dynamically per-agent-request based on richer context (group size, flexibility, policy constraints). Fare classes are being replaced by continuous pricing for agent-mediated channels, but fare classes persist for EDIFACT bookings.
- **Relationship ownership:** Split. The airline owns the in-flight experience and loyalty. The corporate agent owns the booking decision. Neither fully controls the relationship.
- **Data asymmetry:** Airlines know more about their own inventory and operational status. Corporate agents know more about traveler preferences and policy constraints. This is a relatively balanced equilibrium.

### Implications Across Carrier Types

- **Lufthansa Group:** This is their best-case scenario. They invested early, their agent endpoints are among the richest in the industry, and their Star Alliance network gives them interline capabilities that smaller carriers can't match. Revenue per booking is up because they can bundle ancillaries intelligently. GDS fees are down 40%.
- **Ryanair:** Mixed. Ryanair's direct-only distribution model means they never paid GDS fees anyway. But their agent endpoint is thin — they publish fares and basic ancillaries but refuse interline, disruption handling, or loyalty interoperability. For pure point-to-point price shopping, they're still competitive. But agent-mediated corporate and complex itinerary bookings flow to carriers with richer endpoints. Ryanair's share of agent-mediated bookings is ~5% vs. their ~15% share of European passengers.
- **Emirates:** Thriving. Their agent endpoint offers the full suite including chauffeur drive, lounge access, and seamless connections through Dubai. Gulf superconnectors benefit disproportionately because agents can easily build complex multi-leg itineraries through their hubs — something that was previously hard for consumers to discover and book on their own.

### Indirect Retail & Ancillary Distribution

The B2B2C ancillary layer is transformed but alive. Tour operators and OTAs now access ancillary inventory through MCP endpoints rather than screen-scraping or fragile API integrations. This makes ancillary attach rates significantly higher (~45% vs. ~25% in 2026) because the agent can bundle seat selection, bags, and meals into the initial offer rather than selling them in a separate post-booking flow. A company in this space needs to build: (a) MCP-compliant integration with airline ancillary endpoints, (b) smart bundling logic that understands traveler context, and (c) the ability to handle ancillary modifications (changes, cancellations, upgrades) agent-to-agent post-booking.

### Intermodal Exposure

Moderate. Agents can technically compare air vs. rail, and Deutsche Bahn publishes MCP endpoints. But intermodal comparison requires harmonized data (carbon footprint, total travel time including transfers, luggage handling) that isn't standardized yet. On routes like FRA-MUC or CDG-LYS, agents do recommend rail ~30% of the time. Short-haul European LCCs lose ~8-12% of volume on routes under 500km where high-speed rail exists.

### Critical Uncertainties

1. **IATA's willingness to standardize agent protocols** — if IATA stalls or fragments (as it did with NDC for years), airline agent endpoints remain incompatible and the ecosystem doesn't reach critical mass.
2. **EU AI Act enforcement scope** — if regulators decide that agent-to-agent commercial transactions require the same consumer protection disclosures as human-facing transactions, compliance costs could kill the economics.
3. **Airline IT investment appetite** — building rich agent endpoints costs $50-150M for a major carrier. If the ROI isn't visible within 3 years, CFOs will cut the budget.

### Early Signals (2026–2027)

1. IATA announces a working group on "Agent Interoperability Standards" with participation from at least 3 of the top 10 global carriers.
2. Amadeus or Travelport launches an MCP-compliant middleware product and signs 2+ airline customers.
3. A major corporate TMC (BCD, CWT, or Amex GBT) deploys an A2A-compliant booking agent in production, even in limited scope.

---

## Scenario 2: The Agent is the New OTA — Open Protocols + Demand-Side Power

> "The airline has the best API in the industry. The traveler's agent doesn't care."

### World Logic

Open protocols succeeded — MCP and A2A are widely adopted across industries by 2030. But the travel industry discovered a painful irony: the same open protocols that were supposed to liberate airlines from GDS dependency also liberated consumer agents from airline loyalty programs. Apple, Google, and a new wave of startups (the "agent-native OTAs") built consumer-facing travel agents that use open protocols to access every airline's endpoint, compare everything instantly, and optimize ruthlessly for the traveler's stated preferences. The consumer agent — not the airline — now controls the shopping experience, the recommendation, and increasingly the post-booking relationship. Airlines publish beautiful agent endpoints that serve rich content, but they've become interchangeable suppliers behind an agent layer they don't control. The parallel to what Amazon did to consumer brands is uncomfortably exact.

### The Traveler Story — Leading with This Because It's the Core Insight

**Persona: Maria, 52, retired teacher from Porto, booking her first trip to visit her daughter in Toronto. She flies once every 2-3 years and has no airline loyalty. She speaks Portuguese and limited English.**

Maria opens her phone and tells her Google Assistant (in Portuguese): "I want to visit Ana in Toronto. I arrive around April 20 and stay for three weeks. I want a good price but I need a direct flight or one easy connection. I have a bad knee so I need an aisle seat with extra legroom."

Google's travel agent — internally called "Concierge" — immediately fans out MCP requests to TAP Air Portugal, Air Canada, Azores Airlines, Lufthansa, British Airways, Air France, KLM, United, and 14 other carriers serving the OPO-YYZ corridor. Every airline responds with rich, structured offers including seat maps, meal options, baggage, and disruption policies (because they all publish open endpoints — they have to, or they're invisible to agents).

Concierge evaluates 47 offers across 23 carriers in 800ms. It knows Maria's bad knee (from her health profile, which she opted in to share), her budget sensitivity (from spending pattern analysis), and that she's anxious about connections (from past trip data where she missed a connection in Lisbon and called her daughter crying).

It recommends: TAP direct OPO-YYZ, April 21, economy with extra-legroom aisle seat 14C, 2 checked bags, €680 round-trip. It also shows: "Air Canada via Montreal, €620, but 2-hour connection in YUL. I don't recommend this for you because of the tight connection and your preference for simplicity."

Maria books the TAP flight. She never visits tap.pt. She never sees TAP's branding beyond the carrier name in Concierge's recommendation. TAP earned the booking, but Google earned the relationship.

**Disruption:** Two days before departure, TAP's operations agent pushes an A2A notification: the outbound flight is retimed by 3 hours (now departing at 06:15 instead of 09:15). Concierge evaluates this against Maria's profile — she lives 90 minutes from the airport by bus, so a 06:15 departure means a 03:00 wake-up. Concierge autonomously checks alternatives, finds an Azores Airlines flight via Ponta Delgada departing at 10:00 (arriving Toronto 4 hours later than the original TAP flight), and an Air Canada flight via Lisbon at 11:30.

Concierge messages Maria: "TAP moved your flight to 6:15am. I found two alternatives. Want me to switch? The Azores Airlines option costs €40 more but keeps your morning reasonable." Maria says "yes, switch." Concierge cancels the TAP booking, rebooks on Azores Airlines, and re-secures an extra-legroom aisle seat — all via agent-to-agent transactions. Maria never speaks to a call center. TAP lost a booking because their agent couldn't offer a schedule change that worked for the traveler.

**What Maria never does:** Compare fares. Read baggage policies. Decode seat maps. Call anyone. She doesn't even know what MCP or A2A are. She just talks to her phone.

**Where friction remains:** Maria's checked bags from her original TAP booking need to be refunded before Azores Airlines can issue new baggage EMDs. This takes 48 hours because TAP's refund agent processes asynchronously. Concierge warns Maria that the refund is pending and monitors it.

### The Distribution Stack

- **Dominant protocols:** MCP/A2A handle ~35% of leisure bookings globally. NDC another 25%. EDIFACT declining to ~25%. Proprietary 15%.
- **Key shift:** The "search" layer is gone. There are no comparison websites. Consumer agents do real-time multi-carrier shopping via protocol and present a *recommendation*, not a list. The agent is simultaneously the search engine, the OTA, the travel advisor, and the customer service rep.
- **GDSs:** Amadeus pivoted to infrastructure — it provides the agent-facing middleware that mid-tier airlines use because they can't afford to build their own MCP endpoints. Amadeus makes less revenue per booking but processes more volume. It's a utility.
- **OTAs:** Booking.com and Expedia are in serious trouble. Their consumer-facing traffic dropped 60% since 2027. Booking.com survived by pivoting to accommodation (where the supply side is more fragmented and harder for consumer agents to aggregate directly). Expedia merged with a TMC.
- **Big tech:** Google and Apple are the dominant consumer travel agents. Together they handle ~50% of all agent-mediated leisure travel bookings globally. They don't charge airlines per booking — they monetize through the traveler relationship (cross-selling insurance, car rental, experiences, and premium agent features).

### Power Map

- **Identity & payment:** Google/Apple hold everything. Passport data, loyalty numbers (across all airlines), payment credentials, health information, preference history. The traveler opted in because the agent is genuinely useful.
- **Inventory & pricing:** Airline revenue management still works technically — but it's under extreme pressure. Consumer agents can detect and exploit pricing patterns. When an airline tries to price up a route, agents instantly route travelers to alternatives. Yield premiums on popular routes have compressed by 15-20%. Airlines that rely on pricing opacity (like ancillary unbundling to make the base fare look cheap) are hurt the most.
- **Relationship ownership:** Google/Apple own it. Airlines are suppliers. The traveler feels loyalty to her agent, not to TAP. TAP's loyalty program enrollment dropped 35% since 2028 because travelers don't need points when their agent always finds the best option.
- **Data asymmetry:** Massively favors demand-side agents. Google knows what every traveler wants, when, and why. Airlines only know what they sold and to whom.

### Implications Across Carrier Types

- **Lufthansa Group:** Invested heavily in agent endpoints — and it paid off in corporate (where Concur agents pick Lufthansa for its rich interline and disruption handling). But in leisure, Lufthansa is being commoditized. Its brand premium is eroding because the consumer agent surfaces competitors instantly. Lufthansa's ancillary revenue per passenger dropped 12% because agents optimize for total cost, not unbundled base fare tricks.
- **Ryanair:** Paradoxically, this is better for Ryanair than Scenario 1. In a world where agents optimize on price, Ryanair's cost advantage is surfaced to every traveler by default. Agent-mediated bookings grew Ryanair's market share by ~3 points in Europe. But Ryanair had to open up its inventory to agents (publishing MCP endpoints), which it resisted until 2029 when its direct traffic started falling. Ryanair's ancillary revenue took a hit because agents advise travelers to decline overpriced add-ons.
- **Emirates:** Struggling more than expected. The consumer agent doesn't value the Emirates brand experience the way a human browsing emirates.com does. When an agent evaluates DXB connections on price and total travel time, Turkish Airlines through IST often wins. Emirates' premium positioning is hard to convey through structured data — "the shower in first class" isn't a field in an MCP response.

### Indirect Retail & Ancillary Distribution

The B2B2C ancillary layer is being squeezed from both sides. Airlines publish ancillaries directly through agent endpoints (cutting out the middleman). Consumer agents advise travelers on which ancillaries to buy and which to skip (cutting margins). Tour operators still bundle ancillaries into packages, but the packages are increasingly assembled by agents rather than humans. A company in this space survives only if it provides intelligence that agents can't replicate: deep knowledge of specific ancillary pricing patterns, negotiated bulk rates with airlines, or specialized handling for complex ancillary products (e.g., sporting equipment, pet transport, unaccompanied minors). Commodity ancillary reselling (seats, bags) is being automated away.

### Intermodal Exposure

High. Consumer agents actively recommend rail over air when it's faster, cheaper, or lower-carbon — and the traveler's stated preferences determine the weighting. On European routes under 600km, rail share grew from ~35% to ~50% by 2032. The agent doesn't have brand loyalty to airlines. If Maria asks to go from Porto to Madrid, Concierge recommends the overnight train by default. Short-haul carriers lose volume. Vueling, EasyJet, and TAP Express are the most exposed.

### Critical Uncertainties

1. **Consumer willingness to delegate high-stakes purchases to an AI agent.** Travel is emotional and expensive. If even 30% of travelers insist on browsing and choosing themselves, the demand-side power concentration doesn't reach tipping point.
2. **EU DMA enforcement on travel.** If the EU forces Google/Apple to unbundle their travel agents or share agent-collected data with airlines, the power dynamics shift dramatically.
3. **Airline collective action.** If major airline alliances (Star, oneworld, SkyTeam) jointly build a shared agent-facing platform (a "carrier-owned agent aggregator"), they could counterbalance big tech — but this requires unprecedented cooperation.

### Early Signals (2026–2027)

1. Google announces a "Travel Agent" feature inside Google Assistant that can complete end-to-end flight bookings without leaving the assistant.
2. A top-10 OTA's quarterly revenue declines for the first time due to agent-mediated booking displacement.
3. An airline CEO publicly complains that consumer AI agents are "destroying brand differentiation" — the first crack in the industry's AI optimism.

---

## Scenario 3: The Fortress Carriers — Closed/Fragmented Protocols + Supplier Power

> "We tried the open web. Now we're building walls, and travelers are fine with it."

### The Distribution Stack — Leading Because This Scenario Is About Plumbing

By 2032, the agentic protocol dream fragmented. MCP and A2A exist but never reached critical mass in travel. Here's what happened:

Between 2026 and 2028, airlines experimented with open agent endpoints. The results were mixed: rich-content agents drove some incremental bookings, but also introduced new attack surfaces (fare scraping bots posing as agents, competitor intelligence harvesting via A2A, and a notable 2028 incident where a rogue agent mass-booked and cancelled 14,000 tickets on American Airlines to manipulate pricing, costing the airline $23M in ghost inventory). Airlines pulled back.

By 2029, the industry split into **three distribution blocs:**

1. **The Fortress Carriers** (Delta, Lufthansa Group, Singapore Airlines, Emirates, and a few others) built proprietary agent ecosystems. Delta's "SkyAgent" platform lets approved partners (corporate TMCs, select OTAs, the Delta app) access rich AI-powered booking, disruption handling, and ancillary bundling — but only through Delta's proprietary SDK. No MCP. No A2A. The agents are good, but they're captive.

2. **The GDS Modernizers** — Amadeus launched "Amadeus Agent Connect" in 2029, a proprietary agent-to-agent protocol that competes with MCP/A2A. It's not open, but it's multi-carrier: ~150 airlines plug into it. Amadeus charges a per-transaction fee (lower than the old GDS model but still meaningful). Travelport and Sabre followed with their own incompatible versions. The GDS wars of the 2010s replayed as the agent-protocol wars of the 2030s.

3. **The Long Tail** — hundreds of smaller carriers that still run on EDIFACT and NDC, with no agent capabilities. They're accessed by agents only through GDS middleware.

**Protocol landscape by 2032:**
- MCP/A2A: ~5% of air bookings (mostly non-travel adjacencies like hotel+activity bundling)
- Proprietary airline agent platforms: ~15% (concentrated in top 10 carriers)
- GDS agent protocols (Amadeus/Sabre/Travelport, incompatible): ~25%
- NDC: ~30%
- EDIFACT: ~25%

### World Logic

Consumer AI assistants (Siri, Gemini, Alexa) exist and are popular for general tasks, but they hit a wall in travel. The complexity of fare rules, interlining, and disruption handling meant that general-purpose agents produced errors at unacceptable rates for high-stakes purchases. A 2028 US DOT investigation found that AI-agent-booked itineraries had a 3.2x higher rate of involuntary rebooking failures than human-booked ones. Consumer trust in agent-booked travel plateaued at ~18% for flights (vs. ~40% for restaurant reservations and ~55% for grocery delivery). Airlines that built proprietary agent systems with deep domain knowledge (their own fare rules, their own operations data) produced better outcomes — giving them a reason to keep those systems closed.

Regulation helped suppliers. The EU's 2029 "Digital Travel Consumer Protection Directive" required that any AI agent booking flights on behalf of a consumer must (a) be certified by the carrier or an IATA-recognized aggregator, (b) carry liability for booking errors, and (c) disclose its commercial relationships. This killed the open-agent-books-anything model and entrenched carrier-controlled agent ecosystems.

### The Traveler Story

**Persona: Priya, 29, software engineer in Bangalore, booking a Diwali trip home to Jaipur for her family of 5 (herself, husband, 2 kids under 6, mother-in-law with a wheelchair).**

Priya's market is dominated by IndiGo (~60% domestic India market share). IndiGo launched "6E Agent" in 2030 — a proprietary AI assistant inside the IndiGo app that handles booking, ancillaries, and disruptions. It's good. It knows IndiGo's network, pricing, and operational quirks intimately. But it only books IndiGo flights.

Priya tells 6E Agent: "Book 5 of us, BLR to JAI, October 25, return November 2. Two kids under 6, one wheelchair. We need extra legroom for my mother-in-law and bassinets if available."

6E Agent returns three options — all IndiGo, because that's all it knows. Priya picks the morning flight. 6E Agent handles the wheelchair request (WCHC SSR), books extra-legroom seats, adds kids' meals, and issues boarding passes — all in one flow.

**What Priya misses and doesn't know she misses:** Air India has a direct BLR-JAI flight that's ₹800 cheaper per person with better wheelchair handling (Air India has a dedicated PRM agent). But Priya doesn't have Air India's app and Air India's agent isn't interoperable with IndiGo's. She'd have to download a separate app, create an account, and start over. She doesn't bother.

**Disruption:** On October 25, fog delays the BLR departure by 4 hours. 6E Agent rebooks the family to an afternoon flight and automatically requests meal vouchers. But Priya's mother-in-law's wheelchair assistance at JAI airport was arranged for the original arrival time. 6E Agent can't coordinate with JAI airport ground handling (different system, no interoperability). Priya calls the IndiGo help desk. She waits 40 minutes.

**Where friction remains:** Everything outside the IndiGo bubble. Airport services, ground transport, connecting with other carriers, loyalty programs from other airlines — none of it talks to 6E Agent.

### Power Map

- **Identity & payment:** Airlines hold traveler data within their own walled gardens. Priya has separate profiles on IndiGo, Air India, and MakeMyTrip. No portability.
- **Inventory & pricing:** Airline revenue management is stronger than ever. With limited cross-carrier comparison (agents can't easily shop across carriers), pricing opacity is restored. Airlines raise prices on captive routes without immediate competitive pressure from agent-mediated comparison shopping.
- **Relationship ownership:** The airline that captured you first owns you. IndiGo owns Priya — not because IndiGo is better, but because switching costs are high. This looks like the mobile carrier market of the 2010s.
- **Data asymmetry:** Airlines know a lot about their own customers. They know nothing about customers they don't have. There's no shared intelligence layer.

### Implications Across Carrier Types

- **Lufthansa Group:** Strong position. Their proprietary "LH Agent Suite" is one of the most capable in the industry. They use it to lock in corporate accounts (Concur integrates with LH Agent Suite but not with open protocols, because there's nothing to integrate with). Lufthansa's GDS cost savings are real but limited — they still need Amadeus for the long tail of travel agencies.
- **Ryanair:** This is Ryanair's best-case world. They never wanted open protocols. Their app is already the dominant booking channel. "Ryanair Agent" (launched 2030) handles everything within the Ryanair ecosystem. They don't interline, they don't share data, and their cost advantage means travelers come to them directly. Market share in Europe: up 2 points.
- **Emirates:** Mixed. Their proprietary agent is excellent for the premium segment. But in a fragmented world, the complex multi-leg itineraries through Dubai that agents could have assembled in Scenario 1 are now harder to book. Emirates' connecting traffic growth slowed because it requires travelers to actively seek out Emirates rather than being discovered by an interoperable agent.

### Indirect Retail & Ancillary Distribution

This is a strong world for B2B2C ancillary businesses — *if* they can integrate with each airline's proprietary agent platform. The opportunity is being the "ancillary middleware" that connects tour operators to airline-specific agent systems. Think of it as translation: the tour operator has one API, and the middleware translates ancillary requests into IndiGo's format, Lufthansa's format, Ryanair's format, etc. This is unglamorous infrastructure work, but it's high-margin and defensible because each integration is bespoke. The risk: airlines may build their own direct integrations with the biggest tour operators, cutting out the middleware.

### Intermodal Exposure

Low. In a fragmented agent world, cross-modal comparison is hard. The traveler has to actively choose to check rail options — agents don't do it for them because there's no interoperable layer. Rail and air remain in separate silos. Short-haul airlines are safer than in Scenarios 1 or 2.

### Critical Uncertainties

1. **The 2028 "ghost booking" incident (or equivalent) actually happens.** Airline trust in open protocols requires a credible threat to justify the retreat to proprietary systems.
2. **EU Digital Travel Consumer Protection Directive (or equivalent) passes.** Without regulatory scaffolding for proprietary agent certification, open protocols might win by default.
3. **Consumer satisfaction with walled-garden agents remains high enough.** If travelers start loudly demanding cross-carrier comparison, political pressure could force interoperability (as happened with mobile number portability and open banking).

### Early Signals (2026–2027)

1. A major airline publicly pauses or scales back its MCP/A2A pilot, citing security or quality concerns.
2. Amadeus announces a proprietary agent protocol that competes with (rather than implements) MCP/A2A.
3. A regulator (EU, US DOT, or India's DGCA) opens a consultation on AI agent liability for travel bookings.

---

## Scenario 4: The Algorithmic Bazaar — Closed/Fragmented Protocols + Demand-Side Power

> "The airline is a row in a spreadsheet that the traveler's AI reads once and never thinks about again."

### World Logic

This is the scenario airlines fear most and discuss least. Open protocols failed to gain traction in travel — the industry was too slow, too fragmented, and too protective. But consumer AI agents got powerful anyway. They didn't need MCP or A2A. They used brute force: screen scraping at scale, reverse-engineered APIs, cached fare data, behavioral prediction, and partnerships with data brokers who aggregated airline pricing feeds. By 2029, Apple's "Travel Intelligence" and Google's "Gemini Trips" could compare, book, and manage flights across 200+ carriers without any airline's cooperation — the same way Google Flights worked in 2020, but with AI-native booking completion, post-booking management, and disruption handling.

Airlines tried to block them. Ryanair sued Google in 2028 (as it sued Kiwi.com and screen scrapers before). The EU ruled in 2029 that AI agents accessing publicly available fare data fell under the same "data portability" principles as the Data Act — airlines couldn't prevent it. In the US, a federal court ruled similarly, citing the First Amendment protections on automated data access established in hiQ v. LinkedIn.

The result: airlines lost control of distribution without gaining any of the benefits that open protocols would have provided. There are no clean agent-to-agent transactions, no structured disruption handling, no rich ancillary bundling through agent endpoints. Instead, there's a chaotic, high-friction, adversarial system where consumer agents fight airline defenses to extract information and complete transactions.

### The Distribution Stack

- **Protocols:** There is no dominant agent protocol. MCP/A2A exist in spec but have <3% adoption in travel. NDC is the closest thing to a standard (~35% of bookings), but consumer agents access NDC through unauthorized means as often as through authorized ones.
- **How bookings actually flow:** Consumer agents use a patchwork of methods — authorized NDC connections (where airlines allow them), GDS feeds (Amadeus still sells data to anyone who pays), screen scraping (airline websites and OTAs), cached pricing databases, and bulk-negotiated rates from consolidators. It's ugly. Error rates are higher than in any other scenario (~4% of agent-booked itineraries have some issue at check-in).
- **GDSs:** Ironically the biggest winners. Amadeus and Sabre became the "data layer" — they sell fare/availability feeds to consumer agent platforms for a per-query fee. This is lower margin than the old per-booking model, but volume is 10x higher. GDSs process ~70% of all agent-mediated fare searches.
- **OTAs:** Dead for consumer-facing search. Booking.com and Expedia pivoted to being "authorized booking completion endpoints" — when a consumer agent finds a fare, it needs a booking path, and many airlines still require transactions through an authorized intermediary. OTAs became the plumbing, invisible to travelers.
- **Airlines' own channels:** Direct website/app bookings dropped to ~20% of total for most carriers (down from ~35% in 2026). The airline website is a fallback for complex itineraries that agents can't complete, and for the ~30% of travelers (skewing older, less tech-savvy, or in markets with low smartphone penetration) who still book manually.

### The Traveler Story

**Persona: Kevin, 41, electrician from Manchester, booking a two-week package holiday to Antalya, Turkey for his family of 4. He booked through TUI last year and was happy. His budget is £3,500 all-in.**

Kevin doesn't think about flights. He tells Siri: "Book us a holiday like last year. Antalya, 2 weeks, mid-August, around £3,500. Same kind of hotel, all-inclusive, near the beach."

Apple's Travel Intelligence agent goes to work. It doesn't have clean API access to TUI, Jet2, EasyJet Holidays, or the charter carriers. Instead, it scrapes TUI's website, queries EasyJet Holidays' semi-public API, pulls Jet2 pricing from a cached database updated every 4 hours, and checks 6 OTA feeds.

It finds: Jet2 MAN-AYT, August 10-24, 4-star all-inclusive hotel 200m from beach, £3,200 for 4. Also: TUI package with Turkish Airlines MAN-IST-AYT, similar hotel, £3,450 but with TUI Kids Club included (relevant because Kevin has a 4-year-old). And a DIY option: EasyJet flight + independently booked hotel for £2,900, but no package protection.

Travel Intelligence recommends the TUI option: "This matches what you booked last year and includes kids' activities. £250 more than Jet2 but better for your family."

Kevin says "book it." Travel Intelligence completes the booking on tui.co.uk via automated browser interaction. Kevin gets a booking confirmation from TUI. He thinks he booked through TUI. He actually booked through Apple.

**Disruption:** Kevin's outbound Turkish Airlines flight (part of the TUI package) is cancelled due to ATC strikes across southern Europe. TUI's customer service is overwhelmed. Travel Intelligence detects the cancellation before Kevin does (it monitors flight status via FlightAware). It can't rebook through TUI's system (no agent-to-agent protocol). Instead, it finds a Jet2 direct MAN-AYT flight the next day for £380/person and messages Kevin: "Your TUI flight is cancelled. I found a Jet2 alternative for tomorrow. It costs £1,520 extra for 4 people, but TUI owes you a refund for the flight portion. Want me to book the Jet2 flight and file for a TUI refund?"

Kevin books. Travel Intelligence handles the Jet2 booking (automated browser on jet2.com) and files the TUI refund claim (automated email using the template from Kevin's booking T&Cs). The refund takes 6 weeks. Kevin is out of pocket £1,520 in the meantime.

**What's worse than other scenarios:** The disruption handling is clunky, slow, and incomplete. There's no agent-to-agent rebooking. No automatic ticket transfer. Kevin pays out of pocket and waits for a refund. The error rate is visible and frustrating.

**Where friction remains:** Everywhere. The system works well enough for the initial booking but breaks down under stress. Package holidays are particularly problematic because the agent has to coordinate across tour operator, airline, hotel, and transfer — all without clean data interfaces.

### Power Map

- **Identity & payment:** Apple/Google hold the traveler relationship and payment credentials. But airlines and tour operators hold the booking record, and the two sides don't share cleanly. There are frequent mismatches between what the agent thinks was booked and what the airline has on record.
- **Inventory & pricing:** Airline revenue management still functions but is constantly gamed. Consumer agents exploit the 4-hour cache lag in pricing data — booking during dips before airlines can adjust. Airlines respond with more volatile pricing and shorter booking windows. The result is an adversarial pricing arms race that makes fares less predictable for everyone.
- **Relationship ownership:** Nobody owns it cleanly. Apple controls the discovery and recommendation. The tour operator or airline holds the booking and is liable for the service. The traveler is caught between systems that don't talk to each other.
- **Data asymmetry:** Consumer agents aggregate data from all carriers but it's noisy, delayed, and sometimes wrong. Airlines have accurate real-time data about their own operations but can't see the demand picture. Both sides are making decisions on incomplete information.

### Implications Across Carrier Types

- **Lufthansa Group:** This is their nightmare. They spent hundreds of millions on digital transformation and agent endpoints, and the market didn't reward it. Consumer agents access their inventory through unauthorized channels anyway. The investment in proprietary tech didn't create a moat — it created an expense. Revenue management is under constant pressure from agent gaming. Lufthansa's only defense: corporate contracts (where authorized TMC integrations still dominate) and the premium long-haul segment (where booking complexity still favors direct channels).
- **Ryanair:** Thrives commercially but is in a legal war with big tech. Ryanair's low-cost structure means it wins whenever agents surface the cheapest option. But Ryanair is suing Google and Apple in multiple jurisdictions for unauthorized access, while simultaneously benefiting from the bookings those agents generate. Michael O'Leary calls it "the greatest theft in aviation history" while shareholders note that revenue is up 8%.
- **Emirates:** Badly hurt. Emirates' competitive advantage is brand experience, which is invisible to scraping agents. Agent-mediated bookings route price-sensitive connecting traffic through Turkish Airlines or Qatar Airways instead. Emirates' premium direct traffic is steady (high-net-worth travelers still book directly or through premium TMCs), but the middle-market connecting traffic that fills the 777 belly is eroding. Load factors on key connecting routes are down 6 points.

### Indirect Retail & Ancillary Distribution

Chaotic. Consumer agents can detect that a seat upgrade is available but can't reliably complete the purchase through scraping (airlines deliberately make ancillary UX flows harder to automate). Ancillary attach rates through agent-mediated bookings are only ~15% vs. ~35% through direct channels. This creates an opening for B2B2C ancillary companies that have authorized API access to airlines — they become the "clean pipe" that consumer agents route ancillary purchases through. The business model: charge the consumer agent a transaction fee for completing ancillary purchases through authorized channels. It's an ugly niche, but it's defensible because airlines won't give agents direct ancillary access in this adversarial environment.

### Intermodal Exposure

Very high — and chaotic. Consumer agents surface rail, bus, and car rental options aggressively because these modes have *less* booking friction (Trainline, FlixBus, and rental car companies all have open APIs that agents use freely). When the air booking path is hard (scraping, error-prone, uncertain), agents bias toward modes that are easy. On MAN-London, agents recommend Avanti West Coast rail over domestic flights ~60% of the time — partly because it's faster, but also because the booking is more reliable. Airlines lose short-haul volume not because agents think rail is better, but because agents can book rail *more easily*.

### Critical Uncertainties

1. **Legal resolution of the screen-scraping wars.** If courts side with airlines and restrict automated access, this scenario collapses back toward Scenario 3 (Fortress Carriers). If courts side with agents (as they did in this scenario), airlines lose distribution control permanently.
2. **Consumer tolerance for agent errors.** If the ~4% error rate on agent-booked itineraries causes high-profile failures (families stranded, corporate travelers missing meetings), trust collapses and travelers revert to direct booking or human travel agents. The threshold is unclear.
3. **Apple and Google's willingness to enter travel aggressively.** Both companies have historically been cautious about liability-heavy service industries. If they decide the regulatory and reputational risk isn't worth it, demand-side agent power stays fragmented among smaller startups — and this scenario loses its teeth.

### Early Signals (2026–2027)

1. A major lawsuit between an airline and a big tech platform over AI agent access to fare data (analogous to the Ryanair v. Kiwi.com disputes, but bigger).
2. Consumer AI assistants (Siri, Gemini, Alexa) begin completing end-to-end flight bookings via automated browser interaction, not authorized APIs.
3. An airline reports a measurable increase in booking completion errors or "ghost bookings" traced to automated agent activity.

---

## Cross-Scenario Synthesis

### Strategic moves robust across all four worlds

1. **Invest in real-time operations data infrastructure.** In every scenario, the airline that knows its own operational state (delays, rebooking options, gate changes) fastest and can act on it has an advantage — whether it's serving that data through MCP endpoints (Scenarios 1-2), proprietary agents (Scenario 3), or simply handling disruptions better than agents can guess at (Scenario 4).

2. **Protect and modernize the loyalty program — but decouple it from distribution.** In Scenarios 1 and 3, loyalty is a retention moat. In Scenario 2, it's under attack but still valuable if it offers benefits agents can't replicate (lounge access, upgrade priority, recognition). In Scenario 4, it's one of the few reasons a traveler interacts with the airline directly. In all cases, loyalty data (preferences, history, status) is strategically valuable and should be held tightly, not shared freely with agent platforms.

3. **Build deep ancillary and disruption-handling capabilities regardless of the distribution model.** Ancillary attach rates and disruption recovery are revenue and differentiation levers in every scenario. The carrier that can bundle, modify, and refund ancillaries cleanly — through whatever channel — wins.

4. **Maintain authorized, high-quality integration paths for the top 10 distribution partners** (whether they're TMCs, OTAs, or consumer agent platforms). In every scenario, having clean, reliable, authorized transaction channels is better than the alternative.

### Bets only justified in specific scenarios

| Bet | Justified in | Risky in |
|---|---|---|
| Heavy investment in MCP/A2A agent endpoints | Scenario 1 | Scenarios 3 & 4 (wasted if protocols don't win) |
| Building a proprietary agent ecosystem | Scenario 3 | Scenario 2 (demand-side agents bypass it anyway) |
| Aggressively blocking consumer agent access | Scenarios 3 & 4 | Scenarios 1 & 2 (if open protocols win, blocking is futile) |
| Partnering with Apple/Google on co-branded travel agents | Scenario 2 | Scenario 1 (gives away relationship for no reason) |
| Acquiring a GDS or GDS capability | Scenario 4 | Scenario 1 (GDS model is declining) |
| Investing in intermodal partnerships (rail + air) | Scenarios 2 & 4 | Scenario 3 (low urgency; siloed world) |

### The single most important uncertainty an airline executive should track

**Who controls the traveler's first interaction when they start planning a trip — and can the airline influence that moment?**

In 2026, the answer is still split: ~35% direct (airline app/website), ~40% OTA/metasearch, ~15% TMC, ~10% other. By 2032, the critical question is whether that first moment shifts to a consumer AI agent. If it does (Scenarios 2 and 4), the airline's brand, loyalty program, and content richness matter less — the agent decides. If it doesn't (Scenarios 1 and 3), the airline's investment in agent-facing infrastructure and direct channels pays off.

The leading indicator: **what percentage of travel searches begin inside a general-purpose AI assistant (Siri, Gemini, Alexa, ChatGPT) rather than a travel-specific app or website?** If this number crosses 20% for flight searches by end of 2027, Scenarios 2 or 4 are becoming reality. If it stays below 10%, Scenarios 1 or 3 are more likely.

Track this number. It's the fork in the road.

---

*Grounded in: [Agentic AI Tech Analysis](https://www.notion.so/lih/Agentic-AI-Tech-Analysis-3267244fed1c80408bb8c383e86d64e2) | [agentic-retailing-research](https://github.com/lh-innovationhub/agentic-retailing-research)*
