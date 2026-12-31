# Semantic vs structure-based chunking

Generated 2026-12-31 20:54 by `scripts/compare_chunking.py` (tenant `company-a`, 4 current documents, top_k=5).

## Retrieval quality

| Metric | Semantic | Structure-based |
|---|---|---|
| Hit@1 (right chunk ranked first) | 14/15 | 14/15 |
| Hit@3 | 15/15 | 15/15 |
| MRR@5 | 0.967 | 0.967 |
| Mean top-1 score | 0.7087 | 0.7045 |
| Mean score of the right chunk | 0.7039 | 0.7008 |
| Mean length of top-1 chunk (chars) | 305 | 262 |

## Per question (rank of the right chunk, '-' = not in top 5; score of the right chunk)

| Question | Semantic | Structure |
|---|---|---|
| How many days per week can I work from home? | 1 (0.641) | 1 (0.699) |
| Do I need my manager's approval before working remotely? | 2 (0.661) | 2 (0.677) |
| What hours do I have to be online when working remotely? | 1 (0.735) | 1 (0.735) |
| How much does the company pay for my home internet? | 1 (0.652) | 1 (0.652) |
| How many days can I work remotely from overseas? | 1 (0.814) | 1 (0.814) |
| How many days of annual leave do I get per year? | 1 (0.772) | 1 (0.772) |
| Until when can I use leave days carried over from last year? | 1 (0.747) | 1 (0.752) |
| Can I get paid for annual leave I did not take? | 1 (0.724) | 1 (0.724) |
| Can I fly business class to London? | 1 (0.573) | 1 (0.602) |
| What is the hotel limit per night in Southeast Asia? | 1 (0.768) | 1 (0.768) |
| How long do I have to submit an expense claim after a trip? | 1 (0.841) | 1 (0.823) |
| Is alcohol reimbursed on business trips? | 1 (0.723) | 1 (0.579) |
| How often must I change my password? | 1 (0.668) | 1 (0.675) |
| What should I do if my laptop is stolen? | 1 (0.675) | 1 (0.675) |
| Can I use the Wi-Fi in a coffee shop for work? | 1 (0.565) | 1 (0.565) |

## Chunk statistics per document

| Document | Semantic: chunks / avg / min / max chars | Structure: chunks / avg / min / max chars | Semantic threshold |
|---|---|---|---|
| Annual Leave Policy v2.0 | 4 / 320 / 226 / 396 | 5 / 255 / 179 / 359 | 0.8131 (3 similarity breaks, 0 length breaks) |
| Business Travel and Expense Policy v1.0 | 6 / 277 / 175 / 373 | 7 / 238 / 167 / 392 | 0.7485 (5 similarity breaks, 0 length breaks) |
| Information Security Policy v1.0 | 4 / 242 / 160 / 375 | 4 / 242 / 215 / 280 | 0.7366 (3 similarity breaks, 0 length breaks) |
| Remote Work Policy v2.0 | 6 / 320 / 183 / 771 | 8 / 240 / 183 / 283 | 0.7889 (5 similarity breaks, 0 length breaks) |

## How 'Remote Work Policy' was split

### semantic

| # | Chars | Why it starts here | First words |
|---|---|---|---|
| 0 | 260 | start (sim None) | Remote Work Policy Company A - Human Resources. Version 2.0, valid from 1 January 2025 to… |
| 1 | 771 | low_similarity (sim 0.7454) | 2. Eligibility Employees who have completed their probation period are eligible for remot… |
| 2 | 239 | low_similarity (sim 0.7405) | 5. Working Hours and Availability Employees working remotely must be online during core h… |
| 3 | 248 | low_similarity (sim 0.7372) | 6. Equipment and Internet Allowance The company provides a laptop and a headset for remot… |
| 4 | 219 | low_similarity (sim 0.6381) | 7. Security Requirements Company systems must only be accessed through the company VPN. C… |
| 5 | 183 | low_similarity (sim 0.6901) | 8. Working Remotely from Overseas Working remotely from another country requires prior wr… |

### structure

| # | Chars | Why it starts here | First words |
|---|---|---|---|
| 0 | 260 | section: 1. Purpose and Scope | Remote Work Policy Company A - Human Resources. Version 2.0, valid from 1 January 2025 to… |
| 1 | 283 | section: 2. Eligibility | 2. Eligibility Employees who have completed their probation period are eligible for remot… |
| 2 | 244 | section: 3. Number of Remote Days | 3. Number of Remote Days Eligible employees may work remotely for up to two (2) days per … |
| 3 | 242 | section: 4. Requesting Remote Days | 4. Requesting Remote Days Remote days must be requested through the HR Portal at least th… |
| 4 | 239 | section: 5. Working Hours and Availability | 5. Working Hours and Availability Employees working remotely must be online during core h… |
| 5 | 248 | section: 6. Equipment and Internet Allowance | 6. Equipment and Internet Allowance The company provides a laptop and a headset for remot… |
| 6 | 219 | section: 7. Security Requirements | 7. Security Requirements Company systems must only be accessed through the company VPN. C… |
| 7 | 183 | section: 8. Working Remotely from Overseas | 8. Working Remotely from Overseas Working remotely from another country requires prior wr… |

Observations: see README section 8.
