# 10C AI Weekly

**Issue #24 · Thursday, 3 December 2026**

*This issue covers the EU AI Act obligations that apply from 2 December 2026, a reported delay to high-risk duties for financial firms, new agent tooling from AWS and PTC, and two research findings on why AI access does not automatically produce value.*

---

## TL;DR

A plain summary of what happened this week. Each point is explained in full further down.

1. EU AI Act obligations and higher penalty ceilings apply from 2 December 2026, with maximum fines of €35 million or 7% of total worldwide annual turnover for Article 5 infringements. The source is a consultancy blog and needs a primary check. See *Headline of the week*.
2. Financial services clients are being told that the Digital Omnibus delays the high-risk timetable and softens the Article 4 AI literacy duty. This also rests on a secondary source. See *Headline of the week*.
3. AWS announced Amazon Ergo, an open-weights agentic reasoning model, plus a faster inference chip, and PTC launched its Orion AI platform with embedded agents and MCP tools. See *The Briefs*.
4. Deloitte reports a 50% rise in access to sanctioned AI tools without matching value, and Microsoft's chief AI economist argues productivity has to be measured at workflow level. See *The Briefs*.

---

## Headline of the week

Dates and penalties are the two things clients ask about first on the AI Act, and both moved this week. From 2 December 2026 the next set of obligations applies, with maximum administrative fines of €35 million or 7% of total worldwide annual turnover for Article 5 infringements, whichever is higher ([Janus Compliance, 28 November 2026](https://www.januscompliance.co.uk/blog/eu-ai-act-2-december-2026-what-applies)). Separately, financial services clients are being told the high-risk timetable has been pushed back. Both items come from consultancy blogs rather than official texts, so treat them as a prompt to check, not as settled fact.

**[EU AI Act: What Applies From 2 December 2026](https://www.januscompliance.co.uk/blog/eu-ai-act-2-december-2026-what-applies)**
*A dated summary of which obligations and fine levels apply now and which apply later, from Janus Compliance on 28 November 2026. 🚩 Secondary source: confirm the figures against the consolidated regulation text before quoting them in client work.*

10C take: Every client we serve has AI use cases that touch Article 5 prohibitions or Article 50 transparency duties, and 2 December means the answer to "when does this matter" is now. The practical work is an inventory of live use cases mapped to obligations, plus a paper trail a risk committee can actually read. Quote the fine ceilings as indicative until we have checked them against the official text ourselves.

**[EU AI Act for Financial Services: Duties and Dates](https://www.buckinghamcapitalconsulting.com/post/eu-ai-act-financial-services)**
*A briefing arguing that the Digital Omnibus on AI, adopted in 2026 and published in the Official Journal in July 2026, delays high-risk obligations and revises the Article 4 literacy duty, from Buckingham Capital Consulting on 1 December 2026. 🚩 Secondary source: the article carries no link to the Official Journal text and the adoption and publication dates must be confirmed there before we repeat them.*

10C take: If the high-risk dates have genuinely moved, then vendor contracts, model validation plans and internal audit schedules written against August 2026 need re-dating. Financial services clients will ask us first, because their supervisors will ask them. We should confirm the Omnibus text before advising anyone to change a plan.

---

## The Briefs

Short explanations of the other developments worth knowing this week.

**Models and tools**
AWS used re:Invent to announce Amazon Ergo, an open-weights agentic reasoning model aimed at software engineering and agent work. Amazon says it runs at over 400 output tokens per second on Amazon Bedrock on Trainium3 and is available in Kiro, the company's agentic coding tool. The same announcement introduced Trainium3SR, described as a faster inference chip, alongside new Trainium, Graviton and Nitro advances. For agent deployments, throughput and cost per token are now the deciding variables. ([About Amazon, 1 December 2026](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates))
Why it matters to us: this is direct input to build-versus-buy and cloud commitment discussions, especially where clients are sizing agent workloads at plant or portfolio scale.

**Enterprise and industry**
PTC used its PTC NEXT event to introduce the PTC Orion AI platform, two new products, three major 2027 releases and more than 20 new product versions. The release also lists over 10 AI agents and MCP tools, new Windchill extensions, two Integrated Product Engineering connectors and more than 150 enhancements. The significance is the delivery route: agents and MCP tooling sit inside existing PLM and CAD products rather than replacing them. ([PTC, 1 December 2026](https://www.ptc.com/en/news/2026/ptc-next-delivers-new-wave-of-products-and-ai-capabilities))
Why it matters to us: PLM and CAD estates hold manufacturing clients' core engineering data, so this is a concrete path for AI to reach engineering workflows without a rip and replace.

**Proof point**
Deloitte's 2026 State of AI in the Enterprise research found that access to sanctioned AI tools rose 50% in a single year, while some organisations remain stuck at the pilot stage with little or no measurable bottom-line impact. The finding separates access from value: giving people tools is a procurement step, not an outcome. The report frames human skills and process change as the missing link between the two. ([Deloitte Insights, 30 November 2026](https://www.deloitte.com/us/en/insights/topics/talent/human-skills-ai-value.html))
Why it matters to us: it is the argument for process redesign and skills work over further licence expansion, and it comes from a research firm our clients already recognise.

**Proof point**
Microsoft Chief AI Economist Frank Nagle argued in a 30 November analysis that organisations should measure entire workflows rather than isolated tasks. The article reports that on one complex managerial task, AI-assisted workers were 19% less likely to produce the expected result. That figure is the one to handle with care: the available extract truncates the measure, so the exact metric and task need confirming before it goes into a deck. ([eWeek, 1 December 2026](https://www.eweek.com/news/microsoft-ai-productivity-task-speed-workflows))
Why it matters to us: it gives a defensible basis for scoping AI business cases at workflow level, which is the level at which our clients approve spend.

**Regulation and governance**
EU regulators have signalled that AI firms could come under financial supervisory oversight, with the Digital Operational Resilience Act described as the mechanism for extending oversight to technology providers. That would place model and agent providers inside the same critical third party regime that already covers cloud and outsourcing suppliers. The available extract is short, so the underlying regulatory statement needs locating before we describe the scope of any supervision. ([PYMNTS / CPI, 2 December 2026](https://www.pymnts.com/cpi-posts/eu-regulators-signal-financial-supervision-for-ai-firms))
Why it matters to us: for banking and insurance clients this changes concentration risk, exit planning and outsourcing documentation as soon as model providers enter regulated workflows.

**Enterprise and industry**
HPE's 1 December update adds oversight for enterprise AI agents covering model choice, permissions, audit trails and usage accounting. Chat-based AIOps, token metering and a Zerto recovery integration are available now, with model routing slated for Q1 2027 and further inference configurations for Q2 2027. The split between what ships today and what ships next year is the part worth remembering. 🚩 We hold only an aggregator summary of the announcement, so locate the HPE release before publication. ([Superpower Daily, 2 December 2026](https://superpowerdaily.com/posts/hpe-adds-controls-for-enterprise-ai-agents-with-key-features-due-in-2027))
Why it matters to us: agent governance is moving from policy documents into infrastructure controls, and the 2027 dates matter when clients assume they can buy their way out of the audit trail problem this quarter.

**Proof point**
A vendor blog reports that Unilever is scaling AI-enabled digital twins across its factory network, with more than 40 new twins planned over 18 months. It also reports that a twin at the Poznan plant, used to stabilise mayonnaise viscosity, cut minor stoppages by up to 20% and waste by nearly 30%. These are the kind of numbers manufacturing clients ask for when justifying digital twin investment, but they are attributed to the company and not independently verified. 🚩 Secondary source with no link to the Unilever release. ([ThinkPalm, 1 December 2026](https://thinkpalm.com/blogs/digital-twin-in-manufacturing-applications-benefits-and-industry-4-0-use-cases))
Why it matters to us: a named consumer goods manufacturer gives us a usable reference case, provided we present the figures as company-reported.

---

## Client lens

Two conversations open up this week. The first is regulatory: manufacturing, energy, logistics and healthcare clients all need a dated map of which AI Act obligations apply to their live use cases now, and financial services clients need a view on whether their high-risk resourcing plans still hold. Both are inventory and evidence exercises before they are legal ones, and both are work we can scope quickly.

The second is value. Deloitte's access-versus-value finding and Microsoft's workflow argument point at the same engagement: measuring an end-to-end process before and after AI, rather than counting licences or timing individual tasks. That framing also helps clients absorb capability news like Amazon Ergo or PTC Orion, because it forces the question of which workflow the new tool would actually change.

---

## Conversation Starter

A point you can raise in a client conversation this week:

> "The obligations that apply from 2 December 2026 are dated and the penalty ceilings are published. The question is not whether the Act touches your AI use cases, it is which of them you can evidence as compliant today."

This opens a useful conversation because most clients can describe their AI use cases but cannot yet produce that evidence on request.

---

## Question of the week

Which of your clients is still resourcing against the original August 2026 high-risk dates, and what would it cost them to move the plan?

Reply with your answer. We will feature a selection next week.

---

## Worth a read

- [Human skills that turn AI into value](https://www.deloitte.com/us/en/insights/topics/talent/human-skills-ai-value.html): Deloitte's 2026 findings on access to AI tools versus measurable value (Deloitte Insights).
- [Microsoft Says Faster AI Work May Not Boost Productivity](https://www.eweek.com/news/microsoft-ai-productivity-task-speed-workflows): the case for measuring workflows rather than tasks, with a 19% result worth checking closely (eWeek).
- [2026 AWS re:Invent News Briefing](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates): the full list of model, chip and infrastructure launches behind the Ergo announcement (About Amazon).

---

*10C AI Weekly is produced for the 10C consulting team, SCSK / Sumitomo Europe. Archive: [Notion link]. If you have something for next week, reply to this note or post it in the channel.*