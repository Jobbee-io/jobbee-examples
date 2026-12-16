<!-- Fictional example persona for Jobbee (jobbee.io). Not a real person; numbers invented. CC-BY-4.0, see repo LICENSE. -->

# Cold-chain monitoring platform

- Company: Stealth venture A
- Role: Founder & CTO
- Role: Founder & CEO
- Project: Cold-chain monitoring platform
- Dates: May 2024 – Sep 2026

The product my startup sold: temperature sensors in refrigerated trucks and cold rooms, alerts when a load drifted out of range, and the temperature records food-safety audits ask for. I designed it and wrote most of it as Founder & CTO, and kept owning its architecture after I became Founder & CEO in July 2025. It ran until we shut the company down in September 2026.

## The full story

In May 2024, with the pre-seed money in, I started building alone. The first decision was hardware. I picked off-the-shelf LoRaWAN temperature sensors and an off-the-shelf cellular gateway for each truck, instead of designing our own. We had no hardware team and couldn't afford one, and in 22 interviews no distributor cared whose sensor it was. They cared that it worked and that the records held up in an audit.

By September 2024 the first version was running in my own car's cooler box and on a bench of 30 sensors in a rented storage unit. In October the first pilot started, and I installed sensors with our new field technician in loading docks at 5 a.m. Our first engineer joined in August 2024 and took over the alert service; the second joined in January 2025.

In January 2025 one of the gateways' firmware had a bug. When a truck lost cellular signal for more than about 20 minutes, the gateway dropped the readings it couldn't send instead of keeping them. On one route with long dead zones, 6 trucks lost 11 hours of readings over three days. During that gap a pilot customer's dairy load went out of range, nobody was alerted, and the load was thrown away: an $8,400 claim. We had promised alerts, and we had a blind spot I had never tested for. I had tested the gateways only on the bench.

I called the customer the same day, and we paid the claim, which they hadn't asked for. Then I had the contract firm change the gateway firmware to store readings when there was no signal and send them, oldest first, when it came back (store-and-forward), with room for 72 hours. I added an alert of a different kind: "this truck has sent nothing for 15 minutes", so a silent truck was itself a warning. We drove the worst route with test gateways for a week before rolling it out. That customer stayed in the pilot, and they were our first paying customer in April 2025.

The second pilot taught us something bigger. Their drivers liked the alerts, but the person who signed the contract asked first about the audit reports: one PDF per load with its temperature history, and a monthly report for their food-safety audit. I designed the reports, and our second engineer built the report generator in March 2025. Every paying customer after that bought them first. We kept pricing per sensor for alerts until October 2025, which was a mistake I describe in `Projects/Stealth Venture A Company Overview.md`.

After I became CEO in July 2025 I stopped writing most of the code. Our senior engineer led day-to-day work, and I kept the architecture and the decisions that touched cost: data retention, the hardware supplier, and what the gateways sent. The platform ran without a customer-visible outage from February 2025 until the shutdown.

## Role & ownership

- I designed the architecture and wrote the first version (May – Sep 2024): ingest, storage, alert service, the dispatcher web app. I wrote alone until our first engineer joined in August and took over the alert service.
- I chose the sensors and gateways and negotiated with the supplier.
- I hired both engineers and the field technician and managed them until July 2025.
- Our first engineer built most of the alert service after September 2024 and the phone-call alerts. Our second engineer built the audit report generator from my design. A contractor built the driver app; a contract firm changed the gateway firmware.
- As CEO (Jul 2025 – Sep 2026) I still owned the architecture and the cost decisions, and reviewed every design.

## Decisions & the why (alternatives rejected)

- **Off-the-shelf sensors over our own hardware.** No hardware team, no money for one, and buyers didn't care. The cost was margin: we resold sensors at about 15% over cost.
- **LoRaWAN sensors to a gateway in the truck, over cellular sensors.** One cellular plan per truck instead of one per sensor. A truck had 4 to 9 sensors.
- **AWS IoT Core for ingest over running our own MQTT brokers.** Two engineers can't run brokers at night. IoT Core cost us under $200 a month at our size.
- **Postgres with TimescaleDB over a separate time-series database.** One database to run and back up; the audit records needed joins with loads, trucks and customers anyway.
- **Store-and-forward on the gateway over trying to fix cellular coverage.** Coverage on rural routes was never going to be fixed by us. Keeping readings until the signal came back was.
- **Keep raw readings for 2 years, then only hourly rollups.** Audits asked about the last 12 months at most; 2 years gave margin. It kept storage under 300 GB.

## Scale

- At the peak (Aug 2025 – Apr 2026): 340 sensors in 46 trucks and 9 cold rooms, at our 2 paying customers.
- About 1 reading a minute from each sensor; about 490,000 readings a day.
- About 14,000 load reports and 30 monthly audit reports over the platform's life.

## Outcomes & impact

- Readings delivered within 5 minutes: 96.8% before store-and-forward (Oct – Dec 2024), 99.4% after (Feb 2025 – Apr 2026). Readings lost entirely: 0 after February 2025.
- Median time from a load going out of range to the alert: about 3 minutes.
- Our first paying customer told us their monthly audit preparation went from about 2 days of collecting paper logs to under an hour.
- It didn't save the company. Revenue peaked at $3,750 a month.

## Challenges & how they resolved

- **The January 2025 data gap.** Covered above: store-and-forward, the "truck went silent" alert, and testing on real routes.
- **Clock drift.** Gateways that were offline for hours came back with clocks up to 4 minutes off, so readings arrived out of order. The ingest service corrected each reading's time from the gateway's own sequence numbers.
- **Cold rooms with metal walls.** Sensors in two walk-in freezers couldn't reach the gateway. We added a fixed gateway inside each cold room instead of a stronger sensor.

## Tools

Go; AWS IoT Core, ECS, RDS (Postgres with TimescaleDB), S3; Terraform; LoRaWAN sensors and cellular gateways (bought off the shelf); a React web app for dispatchers; Twilio for text and phone alerts.

## Retrospective

- I would have driven a real route with the gateways before the first pilot. The January gap was a test I skipped.
- I would have built the audit reports first. The buyer told us what they paid for in the second pilot, and I took six months to change the pricing.
