<!-- Fictional example persona for Jobbee (jobbee.io). Not a real person; numbers invented. CC-BY-4.0, see repo LICENSE. -->

# Stealth venture A: the company

- Company: Stealth venture A
- Dates: Feb 2024 – Sep 2026

My two and a half years as a founder, across both of my roles there. The platform and the shutdown have their own files. This one is for "tell me about your startup" and "why did it close?".

My co-founder and I agreed to keep the company's name private, so here it is Stealth venture A. In my Base Resume I add what it did: cold-chain monitoring for food distributors.

## What it was

Small and mid-size food distributors move chilled and frozen food in refrigerated trucks. If a load gets too warm, it can be thrown away, and the distributor has to prove to auditors and customers that loads stayed in range. Most of the distributors we met did this with paper logs and the truck's own display. The big monitoring vendors sold to fleets of hundreds of trucks; our customers had 8 to 40.

We put off-the-shelf temperature sensors in the trucks and cold rooms, a cellular gateway in each truck, and gave the distributor two things: an alert by text or phone call when a load drifted out of range, and the temperature records an audit asks for.

## Who did what

- My co-founder had been a sales director at a food distributor for nine years. She knew the buyers, ran sales and the first fundraise, and was CEO until June 2025.
- I was Founder & CTO until June 2025: the platform, the hardware choices, installs, and hiring and managing the engineers.
- In June 2025 she stepped back from day-to-day work for family reasons and stayed on the board. From July 2025 I was Founder & CEO: sales, the board, the seed fundraise, and in the end the shutdown. I kept owning the platform's architecture; our senior engineer led day-to-day development.
- At the peak we were five: the two of us, 2 engineers (hired in August 2024 and January 2025), and a field technician (hired in October 2024). From July 2025 four of us were at work: me, the 2 engineers and the technician. A contract firm did the gateway firmware changes, and a contractor built the driver app.

## How it went, in order

- **Feb – Apr 2024.** Founded. Twenty-two interviews with distributors' operations and food-safety people. We raised $1.15M in pre-seed money in April from 9 angels and one small fund.
- **May – Sep 2024.** I wrote the first version of the platform, alone until our first engineer joined in August. I picked off-the-shelf LoRaWAN sensors over building our own: we could not afford a hardware team, and the distributors didn't care whose sensor it was.
- **Oct 2024 – Jul 2025.** Four pilots, each free for its first 90 days. I installed about half of the first 120 sensors myself, in loading docks at 5 a.m.
- **January 2025.** A gateway firmware bug lost 11 hours of readings on 6 trucks. One pilot customer lost a load of dairy, an $8,400 claim, while we weren't recording. The fix and what it cost us are in `Projects/Cold Chain Monitoring Platform.md`.
- **April 2025.** First paying customer, $1,450 a month.
- **June – July 2025.** My co-founder stepped back and I became CEO.
- **August 2025.** Second paying customer, $2,300 a month. $3,750 a month together, our peak. The other two pilots didn't convert: one chose a large vendor that also did its fuel cards, and one decided paper logs were good enough. From then on we had two customers.
- **Jan – Apr 2026.** The seed raise. 38 first meetings, 3 second meetings, no lead investor. The reasons we were given, most often first: each customer was small, hardware made our margins thin, and a pilot took a median of 5 months to become a contract.
- **May 2026.** With about 5 months of money left, I recommended we wind down. The board agreed.
- **May – Sep 2026.** The wind-down: `Projects/Company Shutdown.md`.

## What I'd say in an interview about why it closed

The honest version, in my own words. Our customers were too small for the price we needed, and the sales cycle was too long for the money we had. Every distributor that paid us paid for the audit records, not the alerts, and we learned that in the second pilot. I moved the pricing to audit records six months later than I should have. A faster change would not have saved the company on its own, but it would have given us better numbers to raise on.

## What I learned

- Find out what the buyer pays for before you build what the user asks for. Drivers wanted alerts. The person who signed wanted to pass audits.
- Write down, at the start, what result means stop. We never did, so every month the question was open again.
- Hardware in the field fails in ways a bench test never shows. Test on a real route first.
- Being CEO of a few people is mostly selling, hiring and deciding. I'm good at the deciding. I'm now sure I want to go back to building, which is why I'm looking for engineering roles.

## Numbers, in one place

- $1.15M raised; $96K returned to investors at the end.
- 4 pilots; 2 paying customers; $3,750 a month at the peak.
- 340 sensors in 46 trucks and 9 cold rooms at the peak.
- 5 people at the peak.
- 38 seed meetings, 3 second meetings, no lead.
