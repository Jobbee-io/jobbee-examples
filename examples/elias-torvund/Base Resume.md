<!-- Fictional example persona for Jobbee (jobbee.io). Not a real person; numbers invented. CC-BY-4.0, see repo LICENSE. -->

# Base Resume — Elias Torvund

elias.torvund@example.com · (555) 019-2287
github.com/example/eliastorvund · linkedin.com/in/example-eliastorvund
Minneapolis, MN

*The long version of my resume: every role, the numbers behind each line, the startup and how it ended, and the mistakes. My one-page resume is cut from this file. The long stories live in `Projects/`, and each bullet below points to its file.*

*My co-founder and I agreed to keep the startup's name private. It is "Stealth venture A" here and in every project file. The brackets say what it did.*

---

## Summary

Software engineer, about 12 years, most of them on software that runs in trucks and warehouses. I started on dispatch tools at a freight company, then spent nearly six years at a fleet telematics company, the last three as Staff Engineer leading the telemetry ingest. In 2024 I co-founded a cold-chain monitoring startup for food distributors: Founder & CTO for 17 months, then Founder & CEO when my co-founder stepped back. We had 4 pilots and 2 paying customers, and didn't raise a seed round. I wound the company down in 2026 so everyone was paid and both customers had their data and a new vendor. I'm looking for a Staff Engineer or Engineering Manager role at a logistics, supply chain or IoT company.

---

## Experience

### Stealth venture A (cold-chain monitoring for food distributors) — Founder & CEO (Jul 2025 – Sep 2026)

Became CEO when my co-founder stepped back from day-to-day work for family reasons; she stayed on the board. Four of us at work while I was CEO: me, 2 engineers and a field technician. The company as a whole: `Projects/Stealth Venture A Company Overview.md`.

- Ran sales: renewals, pricing and the pipeline. Converted the second paying customer in August 2025; the last two pilots ended without converting.
- Led the seed fundraise (Jan – Apr 2026): 38 first meetings, 3 second meetings, no lead investor.
- **Cold-chain monitoring platform.** Kept owning its architecture as CEO. Full notes: `Projects/Cold Chain Monitoring Platform.md`.
- **Company shutdown** (May – Sep 2026): recommended the wind-down with about 5 months of money left. Paid all 3 employees through August plus 4 weeks of severance; both customers got their full temperature history and moved to another vendor with my help; customer data deleted after each customer confirmed the export; $96K returned to investors. Full notes: `Projects/Company Shutdown.md`.

### Stealth venture A (cold-chain monitoring for food distributors) — Founder & CTO (Feb 2024 – Jun 2025)

Co-founded with a former sales director from a food distributor. $1.15M pre-seed (Apr 2024) from 9 angels and one small fund.

- **Cold-chain monitoring platform.** Designed and built it: off-the-shelf LoRaWAN temperature sensors, a cellular gateway in each truck, ingest on AWS IoT Core, Go services, Postgres with TimescaleDB, and alerts by text and phone call. At the peak: 340 sensors in 46 trucks and 9 cold rooms. Full notes: `Projects/Cold Chain Monitoring Platform.md`.
- Ran 4 pilots with food distributors, from October 2024. Installed about half of the first 120 sensors myself.
- Hired and managed 2 engineers and a field technician. A contract firm wrote the gateway firmware changes; a contractor built the driver app.
- A gateway firmware bug lost 11 hours of readings on 6 trucks in January 2025. One pilot customer lost a load of dairy (an $8,400 claim) during that gap. Store-and-forward on the gateways closed it.

### Tarnbrook Systems — Staff Engineer, Platform (Mar 2021 – Jan 2024)

Fleet telematics SaaS, Minneapolis. About 420 employees; about 38,000 connected vehicles by 2023.

- **Telemetry ingest rewrite** (Mar 2021 – Apr 2022). Led it: from one Java service writing to MySQL to Kafka and Go consumers writing to TimescaleDB. Tech lead of a team of 4 engineers, me included. Ingest delay at p99 from about 4 minutes to 9 seconds at peak; pages for the ingest from about 30 a month to 5. Full notes: `Projects/Fleet Telemetry Ingest Rewrite.md`.
- Wrote the team's design-review template and ran design reviews for the platform group (3 teams) in 2022–2023.
- Mentored 3 engineers; 2 were promoted to Senior.

### Tarnbrook Systems — Senior Software Engineer (Jun 2018 – Feb 2021)

- Built the driver-hours (electronic logging) export for fleet compliance audits, used by about 1,100 fleets by 2020.
- Moved the device-command service from polling to MQTT: command delivery from about 90 seconds to under 5 at the median.
- On-call for the ingest and device services from 2019.

### Corvane Freight — Software Engineer (Jul 2014 – May 2018)

Trucking and freight brokerage company in the Twin Cities, about 1,100 employees.

- Built the dispatch board the planners used to assign about 600 trucks a day (Java, Postgres).
- Wrote the EDI integration for load tenders from the 12 largest shippers; manual entry of tenders went from about 3 hours a day to 20 minutes.

---

## Education

BS Computer Engineering, Carrow State University, 2010–2014.

---

## Skills, with honest depth

- Deep: Go; Kafka from the producer and consumer side; telemetry ingest and time-series storage (TimescaleDB, Postgres); devices in the field (LoRaWAN, cellular gateways, store-and-forward, over-the-air updates); AWS IoT Core.
- Working: Python, Java, AWS (ECS, RDS, S3, IAM), Terraform, MQTT.
- Founder skills: pricing, a sales pipeline, a fundraise, payroll and benefits through a provider, board meetings, a wind-down.
- Shallow: Kubernetes at scale, mobile apps, machine learning.

---

## Numbers I can defend

- Tarnbrook ingest: about 24,000 vehicles at the start, 38,000 by 2023; peak about 2,700 messages a second; p99 ingest delay about 4 minutes → 9 seconds; ingest pages about 30 → 5 a month.
- Startup: $1.15M pre-seed; 4 pilots; 2 paying customers at $3,750 a month together at the peak; 340 sensors, 46 trucks, 9 cold rooms; 38 seed meetings, 3 second meetings.
- Shutdown: about 5 months of money left when we decided; 3 employees paid through August plus 4 weeks of severance; both customers' data exported, then deleted; $96K returned to investors.

## Failures, indexed honestly

- Startup: the January 2025 gateway bug lost 11 hours of readings on 6 trucks, and a pilot customer lost an $8,400 load in that gap. I had tested the gateways only on the bench, never on a route with dead zones.
- Startup: we sold alerts first, but our buyers paid for the audit records. I saw it in the second pilot and changed the pricing six months later than I should have.
- Startup: I started the seed raise with 9 months of money left. It took 4 months to learn the answer was no.
- Tarnbrook: the first cutover wave of the ingest rewrite doubled some odometer readings for 2 days, because I hadn't written down how the old service rounded them.
