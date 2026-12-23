# Aaron

I build AI systems that can be trusted with real work: models draft, fixed
rules decide, people approve anything consequential, and everything leaves an
audit trail.

**Hackathons:** 5th of 194 in Theory Ventures' AI hackathon, and the next day
a top-5 finalist at the 1Password × xAI AI Agent Hackathon with
[an attacker agent](https://github.com/technoir7/agent-org-pentest) that tests a
26-agent company before and after its fixes. Both solo. Before that, 2nd place
with a team at the Hacker House Hackolympics (June 2025), a hackathon that mixed
building with live challenges.

**Recently:** lead engineer (contract) taking an AI-built startup app to
launch, with security audits, payments, CI gates and a suite of about 8k tests.
Also built a governed multi-agent system with approval gates, a kill switch
and evals.

**Invoices:** [exception_resolution_model_orchestrator](https://github.com/technoir7/exception_resolution_model_orchestrator)
checks supplier invoices before payment: Claude reads each invoice, as
data or from a PDF, checks it against the purchase order and receipts, and says
pay or hold. On 200 hard test invoices it caught all 58 bad payments the rules
let through, held just 2 payable ones for a person, and the cheapest model did
it for $0.62 per thousand invoices. Given the same invoices as PDFs, it read
all 200 exactly.

**Reasoning:** the [Probabilistic Ontology Engine](https://github.com/technoir7/probabilistic_ontology_engine),
a working argument about how beliefs should be held and given up, written as
software. It forms rival explanations from public data, keeps each one until
the evidence refutes it, and [runs live](https://epistemic-monitor-production.up.railway.app)
on eleven domains. Replayed over 23 years of weekly economic data, no
cause-and-effect story beat each signal simply following its own past. For
art, a companion [engine](https://github.com/technoir7/abductive_engine) read
26 years of Guardian and New York Times criticism into 561,000 claims, each
checked against its article. Across 9,000 museum-collected artists, the Times'
attention comes before museums buy, while stories about an artist's life
predict nothing. A model reads; code judges.

**Security:** [seamscan](https://github.com/technoir7/seamscan) 1.0, a checker for
the security mistakes AI coding tools ship: open Supabase tables, open Firebase
rules, leaked secrets. I measured it on 120 public apps, and
[the write-up](https://github.com/technoir7/seamscan/blob/main/docs/writeup.md)
covers what that showed and what I changed because of it.

**Chess:** [chess_coach](https://github.com/technoir7/chess_coach), a chess
coach where engines establish the facts and a language model only puts them
into words. Over twelve blind-labelled rounds on fresh positions, explanations
that say something false went from 32 in 100 to 1 in 100.
[See every answer, checked.](https://technoir7.github.io/chess_coach/)

**Background:** UC Berkeley. TypeScript, Python, Postgres.

**Open to** full-time roles building AI systems, and to consulting: hardening
AI-built apps, agent guardrails and evals. Reach me at aaronfung77@gmail.com.
