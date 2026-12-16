<!-- Fictional example persona for Jobbee (jobbee.io). Not a real person; numbers invented. CC-BY-4.0, see repo LICENSE. -->

# Cairnwatch: my whole time at the company

- Company: Cairnwatch
- Dates: May 2019 – present

Cairnwatch is an observability platform, and I have worked there since May 2019 in three seats: Backend Engineer and then Senior Backend Engineer on the ingest pipeline, Solutions Engineer, and Senior Solutions Engineer, both in Enterprise West. This file is the company as a whole. Each seat and project has its own file.

## Before I joined

In 2018, at Saltpine Health, I ran the company's observability vendor evaluation from the buyer side: 3 vendors, 4-week trials, and a scorecard I wrote. Cairnwatch won.

## The three seats

- **Backend Engineer, then Senior Backend Engineer, Ingest Pipeline (May 2019 – Sep 2021).** I was promoted to Senior in January 2021. I built the OTLP ingest endpoint in 2020, so customers could send OpenTelemetry data without our proprietary agent. By September 2021 it carried 38% of all trace volume. I led the per-tenant backpressure redesign after a March 2020 incident, where one tenant's burst delayed ingest for others by up to 9 minutes. Cross-tenant ingest delay has stayed under 20 seconds at p99 since, and the ingest tier peaked around 2.3M spans per second. I took the customer escalation rotation 1 week in 6, and joined 14 prospect calls as the ingest expert when SEs asked. That is where the move to presales started.
- **Solutions Engineer, Enterprise West (Oct 2021 – Feb 2024).** I moved from the ingest engineering team to presales in October 2021, on a written ramp plan with a 6-month return path I didn't use (`Engineering To Presales Move.md`). My first solo technical win was in March 2022. In 2023 I rebuilt the SE org's demo environment: 22 services and 9 scripted failure scenarios, one copy per SE, and demos logged with an environment problem fell from 14% to 2% (`Demo Environment Rebuild.md`). In 2023 I won 16 of 29 decided deals.
- **Senior Solutions Engineer, Enterprise West (Mar 2024 – present).** The role has its own file (`Senior Solutions Engineer Role.md`). Its projects are the RFP and technical questionnaire program, Sandvane Telematics and Halverd Payments.

## The record since I moved to presales

Since 2022 I have been attached to 138 decided deals and won 78 (57%), against about 45% for the region, with the selection caveat that AEs bring their best deals to the SE they trust most. Of 20 decided formal POCs, 13 closed-won. The record includes one large technical loss, Sandvane Telematics, and what I changed because of it.
