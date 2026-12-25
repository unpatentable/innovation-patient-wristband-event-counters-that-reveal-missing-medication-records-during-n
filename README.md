# Patient Wristband Event Counters That Reveal Missing Medication Records During Network Outages

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Distributed Systems](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=distributed-systems)

---

### Why We Invented This Technology
Patients in hospitals and clinics with unreliable power or internet suffer when tablets keep working but silently stop sharing: a dose is given twice or missed, or a new allergy or stopped drug never reaches the next nurse. WHO and partners have estimated that close to 1 billion people in poorer countries rely on health facilities with unreliable or no electricity (recalled background figure, not rechecked). That is the population exposed, not the number harmed, and I found no study measuring how often sync conflicts injure patients. Most conflicts are probably minor, but a few, such as repeated insulin, opioid or anticoagulant doses, can kill, and more clinics are exposed as they move from paper to digital records. The need was set out in a Comment in npj Digital Medicine (December 2026, https://www.nature.com/articles/s41746-026-03582-6), which describes outages staff may not notice because the software still appears to work. It argues that software should merge only clear-cut cases and leave clinically risky ones to staff, but it is a framework, not a field-tested fix. The enabling advance is recent work on data that can be edited offline and merged later. 'Towards System-Oriented Formal Verification of Local-First Access Control' (arXiv preprint, April 2026, https://arxiv.org/abs/2604.23560) gives a formal specification and a proven, though simplified, algorithm for deciding who may change what without a central server. A 2026 LACCEI prototype (https://proceedings.laccei.org/index.php/laccei/article/view/7921) reported no duplicates or lost data in tests that included a 1,000-patient load. Reliable offline storage and merging is therefore within reach, while clinically safe merging remains open: standard methods make every device agree, but agreement does not make the resulting medication list safe.

### The Innovation
## Abstract
When a clinic network fails, tablets cannot tell "nothing happened" from "I was not told." This design uses the one thing that meets every bedside caregiver: the patient. A low-cost passive NFC wristband with three hardware one-way counters issues a numbered ticket for each dose, stop or allergy. Any tablet that taps the band can calculate which tickets it lacks, and roughly when they happened, without a network. It warns only if a missing event could change the current decision. After reconnection, tickets separate a true double dose from a duplicated record, stops outrank stale prescriptions, and staff review only decisions that the missing information would have changed. The method is disclosed openly for unrestricted use.

## Background & Prior Work
Wristbands that carry medical data are well known. [Najera et al. (2010)](https://nics.uma.es/pub/papers/Najera2010.pdf) use tag memory as a fallback copy during outages, with PDAs reconciling later against a central server. [US 7,835,927](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7835927) contemplates a wristband holding the administration record. [US20120130946A1](https://patents.google.com/patent/US20120130946A1/en) stores offline RFID events on readers and synchronizes them later. Version vectors and conflict-free replicated data types (CRDTs) order or merge updates, but a disconnected replica still cannot know that unseen updates exist.

The difference here is that the band is a *sequencer*, not mainly a data store. Its counters prove how many events were committed, even after their details have been overwritten. The resulting gaps drive both the bedside warning and the later review.

## Competitive Landscape & Strategic Edge
Hospital record vendors typically handle downtime with read-only snapshots, printed records and later back-entry. Offline-first databases offer eventual convergence, while local mesh networks help only when devices are in range. These approaches concentrate on moving data. The blind spot is that safety also depends on measuring *absence*, which a stale screen cannot do alone. A patient-worn counter needs no battery, server, radio mesh or simultaneous device presence. It can sit beneath existing record systems as a small protocol layer. Its strategic edge is specificity: "one watch-list dose is missing, given before 09:45" is more useful than a permanent "offline" banner that tired staff learn to ignore.

## Core Concept
**Band and counters.** The primary embodiment uses a MIFARE Ultralight EV1 tag (MF0UL21: 128 bytes of user memory, three independent 24-bit one-way counters). C0 counts watch-list doses, such as opioids, insulin, anticoagulants, sedatives and paracetamol. C1 counts restrictors: allergies, stops, holds and dose reductions. C2 counts everything else, including routine doses, new orders and restarts. Every writer increments by exactly one. An event's permanent identity is (tag UID, counter, ticket number). Because each commit raises C0+C1+C2 by one, the sum gives a total order for all events on that band, regardless of tablet clock errors. Memory holds a 16-byte header (pseudonymous patient ID, issue time, formulary version), eight 8-byte C0 slots, five C1 slots and one C2 slot, totalling 128 bytes. Each 64-bit stub contains drug or ingredient code (12 bits), dose (8), minutes since band issue (16), device (8), event type (4) and a truncated AES-CMAC (16) covering the stub, UID, counter and full ticket number. Ticket *n* uses slot (*n*−1) mod 8 for C0, or mod 5 for C1. Old details are overwritten, but the count is not.

**Commit protocol.** The tablet taps immediately before administration and keeps one unbroken NFC activation:
1. Read all counters and slots, then run the safety check below.
2. If staff proceed, save the full intent locally and write the stub for ticket *n* = C+1.
3. Issue INCR_CNT with value 1. This increment is the commit point.
4. Read back C = *n*, then save the full record with all three counter values.

If contact breaks, the tablet restarts at step 1. A counter still at *n*−1 means the event was not committed. A counter at or above *n*, with this device's valid stub in the slot, means it was. If another device's stub is there, the tablet retries with a new ticket. If the slot has since been recycled, the event is marked ambiguous for staff. A stub numbered above the counter is shown as an unfinished attempt. Refused or partial doses are corrected by a linked amendment, never by deletion.

**Known ignorance.** Each tablet holds a set K of tickets whose details it knows, from synchronization or valid band stubs. Its gap set for each counter is G = {1…C} \ K. Every missing ticket *n* also has time bounds. Its latest possible time, U(n), is the earliest time at which any known event or tap shows the counter at or above *n*, plus a clock allowance ε (default 5 minutes). Its earliest possible time is the latest observation of the counter below *n*, minus ε. Tablets whose clock disagrees with a recent band stub by more than ε must be corrected or have their bounds widened. The strip at the top of the screen shows the gaps, for example: "Band: 1 watch-list dose not seen, before 09:45. Off-bed orders: as of 02:10." Before a tap, it says "Not checked against patient."

**Decision-relevant warnings.** For proposed drug *d* at time *t*, let τ be its minimum interval, L its 24-hour limit, *q* the proposed dose, q_max its largest usual single dose, and D the known 24-hour total. The tablet tests every possible content of the gaps using simple bounds:
- **Red:** known facts already violate an allergy, stop, interval or limit.
- **Amber:** a dose gap has U(n) > t−τ; or D + q + m·q_max > L, where *m* is the number of dose gaps with U(n) > t−24 h; or any C1 gap exists, because restrictors do not expire with time.
- **Quiet:** no possible gap content changes the answer.

Watch-list drugs are tested against C0 gaps and routine drugs against C2 gaps. For example, paracetamol 1 g is proposed at 14:00, with τ = 4 h, L = 4 g and D = 2 g. Ticket 18 is unreadable, but ticket 19 was morphine at 09:40, so U(18) = 09:45. That precedes 10:00, and 2+1+1 = 4 g does not exceed the limit, so no alert interrupts. If D were 3 g, amber would appear. Amber names the exact ticket to look for on another tablet or on paper, and shows the stated harm of delaying time-critical treatment. It advises and never locks out care.

**Stops, merging and review.** A stop written away from the patient is "floating" until it reaches the band. The prescriber's tablet keeps a visible tap-to-complete task, and any tablet that already knows the stop writes it at its next tap. Repeated restrictors share a global event ID, so they are harmless aliases. Doses are never relayed this way. After reconnection, records are united by identity. The same ticket entered twice is one dose; different tickets are different doses and are never merged because they look similar. A drug is active only if a restart explicitly cites *every* known stop for it, so an old "active" copy cannot revive it. Each action also carries an *ignorance receipt*: counters, gaps, warning shown and staff response. The server replays each check with the events that preceded it. An item reaches staff only if a non-red decision becomes red, a dose follows an uncited stop, one ticket has conflicting contents, or a dose lacks a ticket. Items still within the drug's monitoring window go to the current clinician; others go to a grouped pharmacist digest. All other merges are logged and searchable. **Optional embodiments** include a ward-station tag that counts floating stops, and higher-memory secure tags.

## Physics & Logical Feasibility
The band is powered by the reader's 13.56 MHz field, needs no battery and works at contact range. At 106 kbit/s, reading 128 bytes takes roughly 11 ms on air; a complete transaction including phone software is estimated below 0.5 s, to be confirmed by testing. NXP documents [the counters](https://www.nxp.com/docs/en/data-sheet/MF0ULX1.pdf) and [handling of interrupted increments](https://www.nxp.com/docs/en/application-note/AN11340.pdf).

The design does not evade distributed-systems limits. Bedside events are ordered because the patient is a physical meeting point; events that never touch the band remain unordered and uncounted. Critical assumptions are one active band per patient, a tap for every bedside event, and a current formulary table. Malicious extra increments create false gaps, not hidden ones. A replacement band starts a new UID namespace and stays amber until the old band's last known counters are reconciled.

## Implementation Readiness & Key Constraints
The required tags and NFC tablets already exist. An estimated 30-month, $3.2 million program would comprise protocol and formal model checking ($0.5M), application and record-system integration ($1.1M), usability and simulation studies ($0.6M), safety and regulatory work ($0.6M), and a supervised multi-clinic pilot ($0.4M).

The first milestone is a tear-and-race test: interrupt tags at every protocol step and confirm that no committed event disappears from the count. The second is simulated outages comparing this design with a stale-snapshot interface. Bands must be used during normal operation, not only in outages, so that counters and habits stay current. Key dependencies are tablet NFC compatibility, pharmacist-maintained drug rules, secure key provisioning, band durability under washing and disinfectant, and integration through interfaces such as HL7 FHIR.

## Utility & Purpose
The system addresses three linked dangers: repeating a dose another nurse gave, continuing a drug someone stopped, and trusting an allergy list that is silently incomplete. Nurses gain a quick check at the point of care. Prescribers can see whether a stop has reached the patient. Pharmacists receive a short list of consequential events rather than every field-level conflict. Patients moving between rooms or temporary care areas carry the evidence with them. Immediate uses include rural inpatient clinics, maternity units, emergency departments, field hospitals and facilities recovering from cyberattacks. It is equally useful for brief Wi-Fi dead zones, where a single tablet may be stale without staff noticing.

## Potential Applications & Impact
The same pattern applies wherever a physical object meets several disconnected workers. Examples include blood units, vaccine carriers, shared infusion pumps, aircraft parts and machinery under lockout maintenance. In each case, a small attached counter can prove that a worker's local history is incomplete, while domain rules decide whether that matters.

For distributed systems, the wider contribution is to treat ignorance as a measurable, time-bounded quantity. For augmented decision making, it replaces generic uncertainty messages with a test of whether hidden facts could alter an action. Ignorance receipts could also support fairer incident investigation, by distinguishing "the warning was shown" from "nobody could have known." Over time, record standards could adopt ticket identities and gap declarations, allowing products from different vendors to expose incomplete histories consistently.

## Market/Adoption Feasibility (If Applicable)
Estimated volume cost is $0.50–$1.50 per finished band, with NFC-capable tablets or phones as the main equipment expense. No ward server is required for the bedside check, which suits low-resource clinics. Adoption can begin with one ward and a short watch-list, then expand. Existing barcode identification can remain printed on the same band. Barriers include integration contracts, staff training, tablets without NFC and reluctance to add a tap. Replacing the existing identity scan with that tap, rather than adding a step, is therefore essential. An open reference library, test vectors and band layout would let public health agencies, local suppliers and record vendors build interoperable versions.

## Risk & Counterarguments
The largest weakness is an untapped dose: the band cannot count what never reached it. Emergency doses must be entered as "unticketed," shown prominently and reviewed later. False reassurance is possible, so quiet screens must never say "safe" or "complete." Amber warnings may delay needed treatment, which is why they never block it. Bands can be lost, swapped, cloned or emulated; 16-bit authentication deters casual tampering, not a determined attacker. Read passwords and coded contents reduce privacy exposure but do not eliminate it. Tags need assessment before MRI. The software may be regulated as a medical device, requiring risk management, clinical validation and clear responsibility for drug rules. Receipts should not become staff-surveillance tools.

## Open Questions & Future Research Directions
Key questions are how often staff miss taps under pressure, how many amber warnings remain useful, and whether eight watch-list slots suffice for very sick patients. Researchers should compare fixed slots with eviction based on each drug's risk window. Formal verification should cover interrupted writes, band replacement and simultaneous floating stops. Human-factors studies should test whether time bounds improve decisions or add mental load. Other work includes neonatal band formats, infusions modelled as start and stop events, weight-based limits, stronger low-cost tag authentication, and safe treatment of as-needed medicines. Trials should measure both prevented duplicates and wrongly delayed or omitted doses.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis of ticketing hardware, distributed ordering and decision support. The closest prior art found is [Najera et al.](https://nics.uma.es/pub/papers/Najera2010.pdf), which already discloses patient-tag fallback data and later reconciliation; those features are not claimed as new. NXP already discloses the counters. New relative to these sources is the combination of: a patient-worn counter as the commit point for disconnected clinical events; calculation of time-bounded missing tickets; suppression of warnings that no missing event could justify; and replay of ignorance receipts to select post-outage reviews. Three searches found no disclosure of this mechanism, but only search excerpts were examined, so this is not a freedom-to-operate or exhaustive patentability opinion.

## References & Prior Art Checks
- Najera et al. (2010), [healthcare RFID paper](https://nics.uma.es/pub/papers/Najera2010.pdf)
- [US 7,835,927](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7835927), Medication management system
- [US20120130946A1](https://patents.google.com/patent/US20120130946A1/en), Offline mobile RFID event persistency and synchronization
- NXP [MF0ULX1 datasheet](https://www.nxp.com/docs/en/data-sheet/MF0ULX1.pdf) and [AN11340](https://www.nxp.com/docs/en/application-note/AN11340.pdf)
- From recall: Lamport (1978), logical clocks; Imieliński and Lipski (1984), incomplete databases; Levin et al. (2009), TrInc trusted counters; Shapiro et al. (2011), CRDTs

**Prior art searched:**
1. Query: "patient wristband NFC RFID tag stores update counter or version number so offline mobile device detects missing medication administration records network outage patent". Top results used: US 7,835,927; [US20090248437A1](https://patents.google.com/patent/US20090248437), an NFC portable medical record.
2. Query: "passive NFC tag hardware one-way monotonic counter as sequencer to order events across disconnected devices, detect missing updates, offline replication (MIFARE Ultralight EV1 INCR_CNT)". Top results used: NXP MF0ULX1; NXP AN11340.
3. Query: "RFID tag carries version vector or sequence number of object's event history, mobile readers disconnected from network detect stale or missing local records and reconcile, "data on tag" synchronization offline maintenance or healthcare patent paper". Top results used: Najera et al.; US20120130946A1.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/patient-wristband-event-counters-that-reveal-missing-medication-records-during-network-outages)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-patient-wristband-event-counters-that-reveal-missing-medication-records-during-network-outages)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-patient-wristband-event-counters-that-reveal-missing-medication-records-during-network-outages)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Patient-Wristband-Event-Counters-That-Reveal-Missing-Medication-Records-During-Network-Outages.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Patient-Wristband-Event-Counters-That-Reveal-Missing-Medication-Record.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Patient-Wristband-Event-Counters-That-Reveal-Missing-Medication-Reco.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ry8p47CCOQLjq8-GJcwQGS7q_CiPs9OXr1aim9T0tY4)
- [View Implementation Guide on Arweave](https://arweave.net/dCkVjDgW1QwbjcOgJXYLADAELbrwJaddN5SvgHEC4JE)

**Suggested Citation:**
> Unpatentable.org (2026). *Patient Wristband Event Counters That Reveal Missing Medication Records During Network Outages.* Defensive Publication Series.
> https://unpatentable.org/innovation/patient-wristband-event-counters-that-reveal-missing-medication-records-during-network-outages

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Distributed Systems",
  "published": "2026-12-25",
  "arweave_main_tx": "ry8p47CCOQLjq8-GJcwQGS7q_CiPs9OXr1aim9T0tY4",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "dCkVjDgW1QwbjcOgJXYLADAELbrwJaddN5SvgHEC4JE",
  "value_unlocked": "$0.7B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
