# Holdline — Phone Ownership Verification API

Tell a business whether a phone number really belongs to the person who claims it.

## Context

Banks, fintechs and marketplaces ask customers for a phone number during sign-up, account recovery and high-value transactions. Fraudsters register numbers they control under a victim's identity, or take over a recycled number that once belonged to the victim. Holdline answers one question for these clients: "does this person hold this phone number?" It builds that answer from ownership events sent by data sources (carriers and partners), which arrive late, out of order, duplicated and sometimes contradicting each other. Numbers get recycled, so who held a number *when* matters as much as who holds it now. And because the data is personal, the service must answer only about the pair it was asked, without ever letting a client discover who owns a number or which numbers a person has.

## Scale

- **Clients**: 200 client organizations, each with its own credentials and daily quota.
- **People and numbers**: 300 million person identifiers, 500 million phone numbers, about 2 billion ownership events of history. Total data around 400 GB, growing about 8 GB per month.
- **Verifications**: 2,000 per second on average, 8,000 per second at peak (weekday business hours and month-end).
- **Ownership events from sources**: about 20 million per day (≈ 230/s on average), delivered in bursts of up to 5,000/s for up to 30 minutes.
- **Read/write mix**: about 10 verifications per ownership event.
- **Retention**: ownership history is kept for 5 years after a holding ends. Verification audit records are kept for 2 years.

## Benchmark tiers

The Scale section describes production. The non-functional requirements and acceptance scenarios can be run at three tiers, so the system can be benchmarked at smaller numbers before it is run at full scale. Every tier uses the same targets: the latency limits, freshness, durability, privacy, access and retention rules don't change. Only the load, the dataset and how failures are injected change. A tier is passed when every NFR and scenario holds at that tier's numbers. A reported result names the tier it ran at.

| | Tier 1 — Dev | Tier 2 — Bench | Tier 3 — Full scale |
| --- | --- | --- | --- |
| **Verification load** | 500/s | 3,000/s | 8,000/s |
| **Ingestion burst**, with background verifications | 300 events/s for 5 minutes, with 200 verifications/s | 1,500 events/s for 30 minutes, with 1,000 verifications/s | 5,000 events/s for 30 minutes, with 2,000 verifications/s |
| **Load run** | 5 minutes; kill at minute 2 | 15 minutes; kill at minute 7 | 15 minutes; kill at minute 7 |
| **Power cuts during the ingestion burst** | 3 | 5 | 20 |
| **Dataset loaded** | 300,000 person identifiers, 500,000 phone numbers, 2 million ownership events (under 1 GB) | 30 million person identifiers, 50 million phone numbers, 200 million ownership events (≈ 40 GB) | The Scale numbers (≈ 400 GB) |
| **Power cut** | Kill every process of the system at once | Hard reset of the virtual machine(s) the system runs in, without a clean shutdown | Cut the power to every machine the system runs on |

Tier 1 checks behavior, not durability: killing processes leaves the operating system's buffers intact, so NFR5 is only proven at Tier 2 or 3.

## Functional requirements

**FR1 — Verify a pair.** A client submits a person identifier and a phone number and gets one verdict:
- `CONFIRMED`: the person is the current holder. The answer also includes the tenure in whole days (how long the person has held the number continuously) and the date of the most recent event supporting it.
- `FORMER_HOLDER`: the person held the number in the past but doesn't now.
- `NOT_HOLDER`: the number is currently held, and not by this person, and this person never held it.
- `INCONCLUSIVE`: sources disagree (see FR4).
- `UNKNOWN`: there is no ownership data for the number.

Person identifiers are 11-digit Brazilian CPF numbers whose last two digits are check digits; identifiers with wrong check digits, wrong length or all digits equal are rejected as invalid. Phone numbers are Brazilian mobile or landline numbers, accepted with or without the `+55` country code and with or without spaces, dashes, dots and parentheses; two inputs that denote the same number are the same number. An invalid identifier or number is rejected with a reason that says which field is wrong.

**FR2 — Verify at a point in time.** A client submits a person identifier, a phone number and a date, and learns whether the person held the number on that date (`HELD`, `NOT_HELD`, `INCONCLUSIVE` or `UNKNOWN`). The date may be at most 5 years in the past; future dates and older dates are rejected.

**FR3 — Ingest ownership events.** A registered data source submits ownership events, each with an event identifier, a phone number, a person identifier and the time it happened:
- `ASSIGNED`: the number was assigned to the person.
- `RELEASED`: the person stopped holding the number.
- `PORTED`: the number moved to another carrier and the holder stayed the same. Porting does not reset tenure.

Events can arrive up to 30 days after they happened, in any order, and the same event (same source and event identifier) can arrive more than once. The verdicts after all events have arrived are the same no matter in which order or how many times they arrived. An event older than 30 days, or dated in the future, is rejected with a reason.

**FR4 — Conflicting sources.** When two or more sources disagree about who currently holds a number (or held it on a requested date), the verdict is `INCONCLUSIVE`. It states how many sources support the asked person and how many contradict it, never the identity of anyone else.

**FR5 — Retract an event.** A source can retract one of its own events by its event identifier. After a retraction, verdicts are the same as if the event had never been received. Retracting an unknown event, or another source's event, is rejected.

**FR6 — Batch verification.** A client can submit up to 1,000 pairs (FR1) in one request and gets one result per pair, in the same order. An invalid pair gets its own error and does not fail the others. A batch with more than 1,000 pairs is rejected as a whole.

**FR7 — Client accounts and quotas.** An operator creates client organizations, issues and revokes their credentials, and sets each client's daily quota of verifications. Every valid verification (single, point-in-time or inside a batch) counts as one; invalid pairs don't count. Once the quota is used up, further verifications are rejected as over quota until the next 00:00 UTC. A client can see its own usage for the current day and the previous 90 days.

**FR8 — Audit and subject access.** Every verdict returned is recorded with the client, the pair (and date, for FR2), the time and the verdict. An operator can, for a given person identifier, list every client that verified it in the last 2 years with the time and verdict of each check. A client can list its own verifications for any day in the last 90 days.

## Non-functional requirements

**NFR1 — Latency.** At the tier's verification load sustained for the tier's load run (see Benchmark tiers; Tier 3 is 8,000 verifications/s for 15 minutes), measured at a client in the same region: single verification (FR1, FR2) p50 ≤ 10 ms and p99 ≤ 50 ms; batch of 1,000 pairs (FR6) p99 ≤ 2 s.

**NFR2 — Ingestion throughput.** The system accepts the tier's ingestion burst while serving its background verifications (Tier 3: 5,000 ownership events/s for 30 minutes while serving 2,000 verifications/s), and verification latency stays within NFR1 during that burst.

**NFR3 — Freshness.** An event (FR3) or retraction (FR5) acknowledged to a source is reflected in verdicts within 60 seconds at p99, and within 5 minutes at worst, including during the NFR2 burst.

**NFR4 — Availability and failure.** At least 99.95% of verification requests per month succeed. Killing any single process makes no verification fail for more than 10 seconds. When ingestion is down entirely, verifications keep working with the data as of the outage, and ingestion catches up (NFR3) within 30 minutes of coming back.

**NFR5 — Durability.** An event acknowledged to a source is never lost, even if power is cut immediately after the acknowledgment. A verdict is never returned to a client unless its audit record (FR8) survives a crash. Over the tier's number of power cuts during the NFR2 load, each injected the way the tier specifies (20 hard power cuts at Tier 3), zero acknowledged events and zero audit records of returned verdicts are lost.

**NFR6 — Privacy and anti-enumeration.** No response ever contains another person's identifier, or any phone number other than the one asked. A client that checks more than 20 distinct person identifiers against the same phone number, or more than 20 distinct phone numbers against the same person identifier, within a rolling 24 hours, has further such checks rejected for the rest of that window, and the episode appears in an operator-visible abuse report within 5 minutes. Other clients are not affected.

**NFR7 — Access control.** Requests without valid credentials are rejected. A client can never read another client's usage or audit records. A revoked credential stops working within 30 seconds of revocation.

**NFR8 — Retention.** Point-in-time questions (FR2) are answered correctly for any date up to 5 years back. Audit records are no longer retrievable by anyone more than 2 years and 7 days after they were created.

## Out of scope

- Connecting to real carriers or partners: a synthetic data source that sends events through FR3 is enough. Generating a realistic dataset at the chosen tier's numbers is part of the work.
- Proving the person is who they claim (KYC, document checks) or that they have the phone in hand (SMS codes, calls).
- Phone numbers from countries other than Brazil.
- Any user interface, billing or invoicing.
- Data subject erasure of ownership history (it belongs to the sources).

## Acceptance scenarios

**S1 — Recycled number.**
Setup: a source sends `ASSIGNED` number N to person A on 2022-01-10, `RELEASED` N from A on 2024-03-01, `ASSIGNED` N to person B on 2024-06-01, and `PORTED` N on 2025-02-01.
Action: verify (A, N), (B, N), (A, N on 2023-05-05) and (B, N on 2023-05-05).
Outcome: (A, N) is `FORMER_HOLDER`; (B, N) is `CONFIRMED` with tenure equal to the days since 2024-06-01 (the port did not reset it); A on 2023-05-05 is `HELD`; B on 2023-05-05 is `NOT_HELD`. No response mentions B's identifier when asking about A, or the reverse.

**S2 — Out of order and duplicated.**
Setup: the four events of S1 for a fresh number M, sent in reverse order, each one sent three times.
Action: wait 60 seconds, then run the four verifications of S1 against M.
Outcome: the verdicts are identical to S1's.

**S3 — Conflict and retraction.**
Setup: source S1 sends `ASSIGNED` N to A; source S2 sends `ASSIGNED` N to C, both currently active.
Action: verify (A, N). Then S2 retracts its event, wait 60 seconds, and verify (A, N) again.
Outcome: the first verdict is `INCONCLUSIVE` with 1 source supporting and 1 contradicting, and no mention of C. The second verdict is `CONFIRMED`. S1 trying to retract S2's event is rejected.

**S4 — Load with a crash.**
Setup: the tier's dataset loaded (see Benchmark tiers).
Action: run the tier's verification load for the tier's load run while a source sends the tier's ingestion burst; at the tier's kill time, kill one process; afterward, cut the power to the whole system once, the way the tier specifies, and restart it.
Outcome: outside a window of at most 10 seconds after the kill, no verification fails, and p99 latency is ≤ 50 ms over the run excluding that window. After the restart, every event that was acknowledged is reflected in verdicts, and every verdict a client received has its audit record.

**S5 — Enumeration attempt.**
Setup: client K, with plenty of quota left.
Action: within one hour, K verifies phone number N against 25 different valid person identifiers. Meanwhile client L verifies N against one identifier.
Outcome: K's first 20 checks get verdicts; checks 21 to 25 are rejected. Within 5 minutes, the abuse report shows K and N. L's check gets a normal verdict.

**S6 — Batch and quota.**
Setup: client Q with a daily quota of 1,000 and nothing used today.
Action: Q sends a batch of 1,000 pairs, 3 of them with invalid CPF check digits. Then Q sends 4 single verifications. After 00:00 UTC, Q sends one more.
Outcome: the batch returns 997 verdicts and 3 per-pair errors, in request order. Of the 4 single verifications, the first 3 succeed and the 4th is rejected as over quota. Q's usage for the day shows 1,000. The verification after 00:00 UTC succeeds.
