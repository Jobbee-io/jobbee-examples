<!-- Fictional example persona for Jobbee (jobbee.io). Not a real person; numbers invented. CC-BY-4.0, see repo LICENSE. -->

# Fleet telemetry ingest rewrite

- Company: Tarnbrook Systems
- Role: Staff Engineer, Platform
- Project: Telemetry ingest rewrite
- Dates: Mar 2021 – Apr 2022

My biggest project before the startup, and the reason I knew how to build one. At Tarnbrook Systems, a fleet telematics company, I led the rewrite of the service that takes in every vehicle's location and engine data. It's one bullet on my resume.

## The full story

In early 2021 Tarnbrook had about 24,000 connected vehicles. Every device sent a message every 10 seconds while the engine ran: location, speed, odometer, fuel, engine faults. One Java service received them and wrote them to MySQL. At morning peak, when most fleets start their trucks within an hour, it fell behind. Dispatchers saw trucks where they had been 3 or 4 minutes earlier, and the ingest paged on-call about 30 times a month.

I had been promoted to Staff Engineer in March 2021, and the platform director asked me to fix it. I spent the first three weeks measuring, not designing. The service did all of its work on every message in one place: parsing, checking, enrichment with the vehicle's fleet, and the database write. The database write was the slow part, and one slow fleet's backlog held up every other fleet.

I wrote the design in April 2021: devices' messages go to Kafka first, partitioned by vehicle, so each vehicle's messages stay in order; small Go consumers do the parsing and enrichment; time-series data goes to TimescaleDB instead of MySQL. The design review (3 teams) asked two things I hadn't covered: how to replay a day of data after a bug, and what happens to the 40 reports that read MySQL directly. I added both.

We built it from May to October 2021: 4 engineers, with me as tech lead and writing the consumers. Another engineer built the Kafka side and the replay tool, a third moved the 40 reports, and the fourth built the comparison job.

We ran old and new side by side for 6 weeks, comparing every vehicle's daily distance and fuel between the two. Then we cut over fleet by fleet in four waves from November 2021 to April 2022.

Wave 1 had a bug I own. The old service rounded odometer readings in a way nobody had written down, and the new one didn't. For 2 days some customers' mileage reports showed doubled distances for some trucks. A fleet manager caught it before we did. We fixed it, replayed the 2 days from Kafka, and I added odometer and fuel totals to the comparison job before the next wave.

## Role & ownership

- Tech lead: wrote the design, ran the design review, planned the waves, made the cutover calls.
- Wrote the Go consumers and the enrichment logic.
- Others: the Kafka setup and replay tool (one engineer), moving the 40 reports (another), the comparison job (the fourth). I reviewed all of it.

## Decisions & the why (alternatives rejected)

- **Kafka in front, partitioned by vehicle, over a bigger Java service.** A bigger service would still have let one slow fleet hold up the rest. Partitioning by vehicle kept each vehicle's messages in order without a global order.
- **TimescaleDB over keeping MySQL.** Our queries were almost all "this vehicle, this time range". TimescaleDB's time partitions fit that, and it was still Postgres, which the team knew.
- **Fleet-by-fleet cutover over a single switch.** We could stop at any wave and move a fleet back in minutes.
- **Replay from Kafka with 7 days kept.** It turned the odometer bug into a 2-day fix instead of lost data.

## Scale

- About 24,000 vehicles at the start, about 38,000 by 2023.
- Peak about 2,700 messages a second (2023), at morning start-up.
- About 2.5 billion messages a month (2023).

## Outcomes & impact

- Ingest delay at p99 during morning peak: about 4 minutes before, 9 seconds after (measured in May 2022).
- Pages for the ingest: about 30 a month in 2021, about 5 a month in the second half of 2022.
- Database storage for telemetry fell by about 60% after compression.
- It handled the growth to 38,000 vehicles without another redesign.

## Challenges & how they resolved

- **The odometer rounding bug.** Covered above. The lesson: before replacing a system, write down what it does to the data, not just what it's supposed to do.
- **The 40 reports reading MySQL directly.** Raised in the design review. We moved them in batches, slowest first, and kept MySQL read-only for 3 months as a fallback.

## Tools

Go, Java (the old service), Kafka, TimescaleDB, MySQL, AWS, Terraform, Grafana for the comparison dashboards.

## Retrospective

- I'd run the comparison job on odometer and fuel totals from the first day of the side-by-side run, not after wave 1.
- I'd have asked the report owners in week one, not waited for the design review to raise them.
