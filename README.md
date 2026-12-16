# Jobbee Workspace Examples

Example Jobbee workspaces — real-looking, entirely fictional people, showing exactly what to put in the three files that do the work:

- **Applicant Profile** (`Applicant Profile.md`) — how Jobbee reads your situation when it searches for jobs
- **Base Resume** (`Base Resume.md`) — your resume's bigger sibling: everything that didn't fit on the page
- **Project files** (`Projects/*.md`) — at least one file per project, each starting with where and when the work happened; capture each and every detail you know. A project is any substantial piece of work, in your job or outside it ([what counts](#what-counts-as-a-project)). Length follows the work: a few weeks of work can fit in half a page, while a multi-year program can need an overview plus companion files, each naming the same project at the top (see [`maya-chen` · Ledger Core Rewrite](examples/maya-chen/Projects/Ledger%20Core%20Rewrite.md)). A file can also cover several projects ([`grace-liu` · Three Enterprise West Projects](examples/grace-liu/Projects/Three%20Enterprise%20West%20Projects.md)), one whole role ([Senior Solutions Engineer Role](examples/grace-liu/Projects/Senior%20Solutions%20Engineer%20Role.md)), or the company as a whole ([Cairnwatch Company Overview](examples/grace-liu/Projects/Cairnwatch%20Company%20Overview.md)); two examples of each are in the [what counts table](#what-counts-as-a-project)

> [Jobbee](https://jobbee.io) finds your jobs and writes your resumes. These example workspaces show the input side of that: the workspace files you own, written the way Jobbee reads them. The [demos](#demos-real-resumes-for-real-jobs) show the output side: resumes Jobbee wrote from these workspaces for real job postings.

## What's here

Each folder under `examples/` is one complete example workspace. Pick the persona closest to your situation — profession *and* the use-case column. The roles span business, legal, healthcare, design and people work as well as engineering: fields where hiring runs through resume screens, people apply to many jobs, and the pay makes the hours spent tailoring each application worth saving.

### Business, legal, healthcare, design and people roles

| Persona | Profession | Level | Use case demonstrated |
|---|---|---|---|
| [`priya-anand`](examples/priya-anand/) | Principal Product Manager (API platform / payments) | Principal | **Full-data** — the most complete workspace: ranked locations, per-geo comp, visa facts, clarification history. Also **cross-country** (US/UK/remote-EU) and **picky** (won't-list stated plainly) |
| [`marcus-webb`](examples/marcus-webb/) | Investment Banking Director (TMT / fintech) | Director, 15 YOE | **Picky** — 8 explicit filters with reasons, comp *structure* floor; proof `Projects/` isn't only for engineers (deals as projects) |
| [`elena-vargas`](examples/elena-vargas/) | Enterprise Account Executive (infra / data platforms) | Principal AE, 13 YOE | **Quota-carrying comp constraints** — OTE floor, base/variable split, uncapped accelerators, territory quality, per-year attainment history incl. an honest 94% year |
| [`dana-whitfield`](examples/dana-whitfield/) | Principal Product Marketing Manager (developer / technical products) | Principal PMM, 14 YOE | **Brand-evangelist work in a comp-real title** — title precision note, messaging tested in dev communities, positioning failure postmortem, win/loss as strategy; an event, a campaign and a one-creator partnership as projects Also a **several-projects file**: four projects in the same twenty months. |
| [`rebecca-thornbury`](examples/rebecca-thornbury/) | Senior FP&A Analyst → Strategic Finance | Senior IC, 9 YOE | **Finance moving up** — consumer-goods FP&A aiming at tech strategic finance, what transfers and what doesn't yet, a forecast miss owned, "Manager" titles only with no reports |
| [`harriet-cole`](examples/harriet-cole/) | Strategy Consultant → In-house Strategy (London) | Senior Consultant, 7 YOE | **Consulting exit** — anonymized clients, "I" vs "we" vs client staff, outcomes split into identified / approved / implemented / realised, and a pricing recommendation that was wrong Also a **company-wide file**: her time at the firm, across three roles. |
| [`daniel-osei`](examples/daniel-osei/) | Technology Transactions Associate → Product / Commercial Counsel | 7th-year associate → Senior Counsel (IC) | **Confidential work as projects** — written anonymization rules (bands, industry one level up, no names), deals and client programs as project files, conflicts as a search filter, and an intended pay cut clarified |
| [`joelle-ashworth`](examples/joelle-ashworth/) | Cardiology Clinical Pharmacist → Medical Science Liaison | Clinical specialist, PharmD + 8 yrs | **Clinical → industry switch** — what she's done that an MSL does and what she hasn't, aggregates only with no patient details, and a per-diem conflict-of-interest clarification Also a **role-level file**: scope, standing duties and how her projects fit. |
| [`isaac-fenwick`](examples/isaac-fenwick/) | Product Designer | Senior → Staff/Principal, 8 YOE | **Portfolio and resume** — project files carry each case study in words (problem, research, decision, measured outcome), plus a rollback and a research practice that aren't in the portfolio; NDA-cleared numbers clarified |
| [`marisol-salcido`](examples/marisol-salcido/) | Strategic Sourcing / Supply Chain (power electronics) | Senior Sourcing Lead, 10 YOE | **Operations wins with money attached** — negotiated savings vs cost avoidance vs realized savings, each with its baseline; a $1.9M overbuy as its own failure file |
| [`megan-albright`](examples/megan-albright/) | Compensation / Total Rewards Partner | Partner, 9 YOE | **People-team work as projects** — merit cycle, leveling, pay equity and a benefits change in aggregates only (no group under 10); compensation-only vs benefits-only clarified |
| [`jonah-pruett`](examples/jonah-pruett/) | Growth Marketing Manager (product-led SaaS) | Senior IC, 8 YOE | **Experiments as projects** — hypothesis, metric, design and readout for wins, flat tests and a retracted false win; CAC and payback defined with finance |

### Engineering, data and technical roles

| Persona | Profession | Level | Use case demonstrated |
|---|---|---|---|
| [`maya-chen`](examples/maya-chen/) | Senior Backend Engineer | Staff-track senior | **Picky** — hard filters (on-call maturity, industries) + a non-visa clarification answered |
| [`diego-ramirez`](examples/diego-ramirez/) | New Graduate (SWE) | Entry | **Immigrant** — F-1/OPT/STEM timeline, sponsorship need, visa clarification, answer saved to his file |
| [`sam-oaks`](examples/sam-oaks/) | Staff+ / Lead | Leadership without losing hands-on | Core senior-IC shape: scope without title inflation |
| [`ravi-kulkarni`](examples/ravi-kulkarni/) | Data Scientist (experimentation / causal inference) | Senior DS, 6 YOE | **Immigrant** — H-1B mechanics, PERM in progress, the transfer-vs-restart trade-off written out; real-life location constraint (direct flights to spouse's city) |
| [`kenji-sato`](examples/kenji-sato/) | Staff Developer Advocate (engineer-origin DevRel) | Staff / lead-track, 11 YOE | **OSS record as proof-of-work** — 4.1K-star maintainer project documented as searchable facts, measured talk outcomes, green-card visa facts, travel constraint stated plainly |
| [`aisha-okafor`](examples/aisha-okafor/) | Application Security Engineer (SOC → AppSec) | Security Engineer II → Senior, 9 YOE | **Career switcher** — help desk and SOC nights into AppSec: how to read the SOC years, certifications with what each one tested, and a homelab, CTF team and bug bounty as projects |
| [`lena-hoffmann`](examples/lena-hoffmann/) | Machine Learning Engineer (applied LLM: retrieval, evaluation, inference) | Senior → Staff, 8 YOE | **Real depth in a hype field** — every metric defined (recall, deflection, wrong-answer rate, cost per conversation), a "what I have not done" list, and the one fine-tune that lost |
| [`nadia-saliba`](examples/nadia-saliba/) | Senior Data Engineer (lakehouse / streaming) | Senior → Staff, 10 YOE | **Back after a layoff** — the gap written month by month, the handover she ran, a project built during the gap, tool depth stated honestly |
| [`rohan-ghaisas`](examples/rohan-ghaisas/) | Senior Site Reliability Engineer (Pune, India) | Senior → Staff, 9 YOE | **Global remote player** — overlap per time zone, employer-of-record vs contractor floors in USD, and a follow-the-sun rotation built from the India side |
| [`paul-brennan`](examples/paul-brennan/) | Senior Frontend Engineer (design systems / accessibility / performance) | Senior → Staff, 22 YOE | **Long career** — recent years in full detail, 2004–2012 summarized on purpose, and a clarification on which years-of-experience number to lead with |
| [`ana-kowalska`](examples/ana-kowalska/) | Senior Android Engineer (Warsaw) | Senior → Staff, 8 YOE | **App-store metrics as outcomes** — crash-free users, ANR rate, cold start and store rating with sources and windows; EU pay floors by contract type (employment vs B2B) and a 3-month Polish notice |
| [`grace-liu`](examples/grace-liu/) | Senior Solutions Engineer (observability) | Senior → Principal SE, 10 YOE | **Engineer → presales** — the move written as a project, SE pay read as expected cash (OTE, split, payout pool) not AE pay, a presales record with definitions and one technical loss Also **company, role and several-projects files at one employer**. |
| [`elias-torvund`](examples/elias-torvund/) | Founder → Staff Engineer or Engineering Manager (logistics IoT) | Staff / Engineering Manager, 12 YOE | **Founder going back to a job** — a startup whose name he keeps private, written as *Stealth venture A* in every file (its Base Resume adds what it did in brackets); two founder roles as two Base Resume entries; the shutdown written up like any other project |

> The folders are fictional personas, assembled for these examples. Names, employers, numbers, and projects are invented; any resemblance to real people or companies is coincidental. Don't copy the specifics — copy the shape: what kind of fact goes in which file.

## Demos: real resumes for real jobs

Each folder under `demos/` is one real Jobbee run: a persona's workspace, a real job posting, and the resume Jobbee wrote for it. The people are fictional; the jobs were real when captured. No resume was sent to any employer, and Jobbee isn't affiliated with them.

| Demo | Posting level | Job |
|---|---|---|
| [`diego-ramirez` → Affirm](demos/diego-ramirez--affirm-software-engineer-early-career/) | Entry | Software Engineer, Early Career (SF) |
| [`marisol-salcido` → Lucid Motors](demos/marisol-salcido--lucid-motors-staff-supply-chain-manager/) | Staff | Staff Supply Chain Manager, Thermal |
| [`maya-chen` → Affirm](demos/maya-chen--affirm-staff-software-engineer-ledger/) | Staff | Staff Software Engineer, Backend (Ledger Engineering) |
| [`priya-anand` → Twilio](demos/priya-anand--twilio-principal-product-manager/) | Principal | Principal Product Manager |

Each demo has four files:

- `README.md`: the job's links and what to compare between the workspace, the posting and the resume
- `tailored-resume.pdf`: the resume Jobbee delivered
- `tailored-resume.md`: the text of that PDF, for reading and search
- `job-posting.html`: a saved copy of the posting, for when the link stops working (the demo's README links to it as a web page)

## What counts as a project

A project is any substantial piece of work: at your job, at school, or on your own time. It can be a whole initiative or one situation you handled. If it took real work and ended up as one bullet on your resume, or didn't make it onto your resume at all, it deserves its own project file. `dana-whitfield` shows both: her Ledgerline campaign is one bullet on her resume, her creator partnership is only one line in her Base Resume and isn't on her one-page resume at all, and each has a full file. `maya-chen`'s payouts reconciliation is the engineering version: a nine-week feature that became one line.

Your job is usually where most of your projects are. Find the closest kind of work below and open its example:

| The work | Example project file |
|---|---|
| A feature you built at work, from requirements to production, that became one resume bullet | [maya-chen · Payouts Reconciliation](examples/maya-chen/Projects/Payouts%20Reconciliation.md) |
| A big project split into an overview and companion files | [maya-chen · Ledger Core Rewrite](examples/maya-chen/Projects/Ledger%20Core%20Rewrite.md) · [marcus-webb · Tmt Merger 2.4b](examples/marcus-webb/Projects/Tmt%20Merger%202.4b.md) |
| Work across several projects in the same period (common in program, product and delivery roles) | [grace-liu · Three Enterprise West Projects](examples/grace-liu/Projects/Three%20Enterprise%20West%20Projects.md) · [dana-whitfield · Four Verity Cloud Projects](examples/dana-whitfield/Projects/Four%20Verity%20Cloud%20Projects.md) |
| One whole role: its scope, team and standing work | [grace-liu · Senior Solutions Engineer Role](examples/grace-liu/Projects/Senior%20Solutions%20Engineer%20Role.md) · [joelle-ashworth · Clinical Pharmacist Specialist Role](examples/joelle-ashworth/Projects/Clinical%20Pharmacist%20Specialist%20Role.md) |
| Your time at a company as a whole, across roles | [grace-liu · Cairnwatch Company Overview](examples/grace-liu/Projects/Cairnwatch%20Company%20Overview.md) · [harriet-cole · Corriemoor Partners Company Overview](examples/harriet-cole/Projects/Corriemoor%20Partners%20Company%20Overview.md) |
| An incident, and the rebuild you led after it | [maya-chen · Payments Idempotency](examples/maya-chen/Projects/Payments%20Idempotency.md) |
| An evaluation or decision you drove, even one that ended in "no" | [maya-chen · Multi Region Postgres](examples/maya-chen/Projects/Multi%20Region%20Postgres.md) |
| A migration | [maya-chen · Kafka To Redpanda Migration](examples/maya-chen/Projects/Kafka%20To%20Redpanda%20Migration.md) · [ravi-kulkarni · Experimentation Platform Migration](examples/ravi-kulkarni/Projects/Experimentation%20Platform%20Migration.md) |
| A product launch | [dana-whitfield · Tier 1 Launch Api Platform](examples/dana-whitfield/Projects/Tier%201%20Launch%20Api%20Platform.md) |
| A marketing campaign | [dana-whitfield · Ledgerline Launch Campaign](examples/dana-whitfield/Projects/Ledgerline%20Launch%20Campaign.md) |
| An event you ran | [dana-whitfield · Flowramp Build Day Event](examples/dana-whitfield/Projects/Flowramp%20Build%20Day%20Event.md) |
| Working with one influencer or creator | [dana-whitfield · Creator Partnership](examples/dana-whitfield/Projects/Creator%20Partnership.md) |
| Closing a tough customer | [elena-vargas · Procurement Security Win](examples/elena-vargas/Projects/Procurement%20Security%20Win.md) |
| A deal | [elena-vargas · The 1.5m Three Year Deal](examples/elena-vargas/Projects/The%201.5m%20Three%20Year%20Deal.md) · [marcus-webb · Tmt Merger 2.4b](examples/marcus-webb/Projects/Tmt%20Merger%202.4b.md) |
| A program or process you built | [dana-whitfield · Win Loss Program](examples/dana-whitfield/Projects/Win%20Loss%20Program.md) · [sam-oaks · Incident Postmortem Program](examples/sam-oaks/Projects/Incident%20Postmortem%20Program.md) |
| A failure, and what it taught you | [dana-whitfield · Positioning Failure Postmortem](examples/dana-whitfield/Projects/Positioning%20Failure%20Postmortem.md) · [ravi-kulkarni · Churn Model Postmortem](examples/ravi-kulkarni/Projects/Churn%20Model%20Postmortem.md) |
| A talk | [kenji-sato · Conference Talk That Mattered](examples/kenji-sato/Projects/Conference%20Talk%20That%20Mattered.md) |
| Open-source work | [kenji-sato · Oss Maintainer Journey](examples/kenji-sato/Projects/Oss%20Maintainer%20Journey.md) |
| A security bug you found and reported to another company, including a mistake you owned | [aisha-okafor · Bug Bounty Idor](examples/aisha-okafor/Projects/Bug%20Bounty%20Idor.md) |
| A metric you recovered, with its source and window | [ana-kowalska · Crash And Anr Recovery](examples/ana-kowalska/Projects/Crash%20And%20Anr%20Recovery.md) |
| A competitive proof of concept you ran for a customer | [grace-liu · Halverd Competitive Poc](examples/grace-liu/Projects/Halverd%20Competitive%20Poc.md) |
| A career move or internal transfer, written up as a project | [grace-liu · Engineering To Presales Move](examples/grace-liu/Projects/Engineering%20To%20Presales%20Move.md) · [lena-hoffmann · Backend To Ml Transfer](examples/lena-hoffmann/Projects/Backend%20To%20Ml%20Transfer.md) |
| Building the evaluation system that gates a model or feature | [lena-hoffmann · Evaluation Harness](examples/lena-hoffmann/Projects/Evaluation%20Harness.md) |
| Cleanup work that everything else depends on | [rohan-ghaisas · Terraform Drift Cleanup](examples/rohan-ghaisas/Projects/Terraform%20Drift%20Cleanup.md) |
| Old work that still shows how you work today | [paul-brennan · Flash To Html5 Rebuild](examples/paul-brennan/Projects/Flash%20To%20Html5%20Rebuild.md) |
| A startup you founded, as a whole — including one you'd rather not name | [elias-torvund · Stealth Venture A Company Overview](examples/elias-torvund/Projects/Stealth%20Venture%20A%20Company%20Overview.md) |
| Shutting down a company you founded | [elias-torvund · Company Shutdown](examples/elias-torvund/Projects/Company%20Shutdown.md) |
| Handing over your work when you leave, including after a layoff | [nadia-saliba · Three Week Handover](examples/nadia-saliba/Projects/Three%20Week%20Handover.md) |
| A project you built during a career gap | [nadia-saliba · Open Transit Feed Pipeline](examples/nadia-saliba/Projects/Open%20Transit%20Feed%20Pipeline.md) |
| A cycle you run every year, like a budget, an annual plan or a merit cycle | [rebecca-thornbury · Annual Operating Plan Cycle](examples/rebecca-thornbury/Projects/Annual%20Operating%20Plan%20Cycle.md) · [megan-albright · Annual Merit Cycle](examples/megan-albright/Projects/Annual%20Merit%20Cycle.md) |
| An analysis run under legal privilege, described in aggregates | [megan-albright · Pay Equity Audit](examples/megan-albright/Projects/Pay%20Equity%20Audit.md) |
| Confidential client work, anonymized (no names, sizes as bands) | [daniel-osei · Acquisition Due Diligence](examples/daniel-osei/Projects/Acquisition%20Due%20Diligence.md) · [harriet-cole · Grocery Cost Transformation](examples/harriet-cole/Projects/Grocery%20Cost%20Transformation.md) |
| A supplier negotiation, with savings measured against a baseline | [marisol-salcido · Magnetics Should Cost Model](examples/marisol-salcido/Projects/Magnetics%20Should%20Cost%20Model.md) |
| A design project that became a portfolio case study | [isaac-fenwick · Studio Onboarding Redesign](examples/isaac-fenwick/Projects/Studio%20Onboarding%20Redesign.md) |
| A single experiment, from hypothesis to readout | [jonah-pruett · Trial Length Experiment](examples/jonah-pruett/Projects/Trial%20Length%20Experiment.md) |
| A result you announced and had to retract | [jonah-pruett · Template Onboarding False Win](examples/jonah-pruett/Projects/Template%20Onboarding%20False%20Win.md) |
| A service you set up and kept funded | [joelle-ashworth · Anticoagulation Transitions Clinic](examples/joelle-ashworth/Projects/Anticoagulation%20Transitions%20Clinic.md) |
| A study you published, weaknesses included | [joelle-ashworth · Heart Failure Discharge Study](examples/joelle-ashworth/Projects/Heart%20Failure%20Discharge%20Study.md) |
| Academic work or an internship | [diego-ramirez · Capstone Distributed Kv](examples/diego-ramirez/Projects/Capstone%20Distributed%20Kv.md) · [diego-ramirez · Internship Checkout](examples/diego-ramirez/Projects/Internship%20Checkout.md) |
| A personal project, outside work and school | [diego-ramirez · Family Business Scheduler](examples/diego-ramirez/Projects/Family%20Business%20Scheduler.md) |

## Clarifications

There's no schema to satisfy: plain notes work. When a file is **ambiguous or missing a fact that matters**, Jobbee asks you a clarification question by email and saves your answer into your workspace files, so the same question doesn't come up twice. See it in [`diego-ramirez`](examples/diego-ramirez/Applicant%20Profile.md) (he was asked about his visa, and his answer became his visa section) and [`priya-anand`](examples/priya-anand/Applicant%20Profile.md) (two questions, both answered). Contrast on purpose: [`maya-chen`](examples/maya-chen/Applicant%20Profile.md) states her citizenship in her file, so she was never asked about it — her one question was about comp vs remote.

## Using an example

1. Pick the persona closest to your level.
2. Read `Applicant Profile.md` first — it's the file Jobbee reads when searching for your jobs.
3. Open `Base Resume.md` — the longer, fuller record your tailored resumes are cut from.
4. Skim `Projects/` — depth is the point. The bar for "enough": the file should hold the answer to any relevant interview question about that project.

Then write yours. Plain, honest notes beat polished prose — Jobbee reads for facts, not grammar.

## Repository layout

Files appear here with the same names you see in the Jobbee editor (the workspace file tree), not the internal storage paths.

```
examples/<persona>/
  Applicant Profile.md    # Applicant Profile — read when searching for your jobs
  Base Resume.md          # Base Resume — what your tailored resumes are cut from
  Projects/*.md           # Project files — at least one per project, no limit

demos/<persona>--<job>/
  README.md               # The job's links, and what to compare
  tailored-resume.pdf     # The resume Jobbee wrote for that job
  tailored-resume.md      # The text of that PDF
  job-posting.html        # Saved copy of the job posting
```

## License

Contents of this repository are licensed under [CC-BY-4.0](LICENSE). You are free to copy and adapt the example files into your own Jobbee workspace (or anywhere else) with attribution.

One exception: the saved job postings (`demos/*/job-posting.html`). Their text belongs to the employers, and this license doesn't cover it.

## More

- [Jobbee](https://jobbee.io) — the product these examples are for
- [Guide: the workspace files that do the work](https://jobbee.io/guide) — the concepts, explained

## Contributing

Found a fact that doesn't hold up, or want to add a persona (career-changer, design, product…)? Issues and PRs are welcome. New personas must be fictional end-to-end — the scrub gate in CI enforces it.
