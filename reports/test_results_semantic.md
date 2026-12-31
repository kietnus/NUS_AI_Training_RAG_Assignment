# Test results (semantic chunking, top_k=5)

Generated 2026-12-31 20:54 by `scripts/run_test_cases.py`.

| Test | Scenario | Automatic result |
|---|---|---|
| TC1 | Question worded differently from the document | PASS |
| TC2 | /api/search with the TC1 question (top 3) | REVIEW |
| TC3 | Question not covered by any document | PASS |
| TC4 | Expired version and current version both uploaded | PASS |
| TC5 | Switch to another tenant | PASS |
| TC6 | Select only document A (Travel), ask about document B (Annual Leave) | PASS |
| TC7 | Check citations | REVIEW |
| TC8 | Failure mode of similarity | REVIEW |
| ING | Ingestion validation | PASS |

PASS/FAIL = automatic checks; REVIEW = needs a human judgement (write the diagnosis in the README).

## TC1 - Question worded differently from the document

**Automatic result: PASS**

- ✅ Top-1 chunk is from 'Remote Work Policy'
- ✅ Top-1 chunk contains the answer ('two (2) days per week')
- ✅ Status is 'answered'
- ✅ Answer states 2 days
- ✅ Every citation points to a retrieved chunk

- **Tenant:** `company-a`
- **Scope:** Annual Leave Policy v2.0, Business Travel and Expense Policy v1.0, Information Security Policy v1.0, Remote Work Policy v2.0
- **Question:** "How many days per week can I work from home?"

| Rank | Document | Version | Score | Chunk | Content |
|---|---|---|---|---|---|
| 1 | Remote Work Policy | 2.0 | 0.6413 | #1 | 2. Eligibility Employees who have completed their probation period are eligible for remote work. Employees on probation must work on site during their first three months. Roles that require physical presence, such as laboratory and front-d… |
| 2 | Remote Work Policy | 2.0 | 0.6172 | #5 | 8. Working Remotely from Overseas Working remotely from another country requires prior written approval from HR. It is limited to a maximum of ten (10) working days per calendar year. |
| 3 | Remote Work Policy | 2.0 | 0.5726 | #2 | 5. Working Hours and Availability Employees working remotely must be online during core hours from 10:00 to 16:00 Singapore time. They must answer messages within one hour during core hours and join scheduled meetings with their camera on. |
| 4 | Remote Work Policy | 2.0 | 0.5481 | #0 | Remote Work Policy Company A - Human Resources. Version 2.0, valid from 1 January 2025 to 31 December 2027. 1. Purpose and Scope This policy sets out the rules for remote work at Company A. It applies to all permanent and contract employee… |
| 5 | Remote Work Policy | 2.0 | 0.5017 | #3 | 6. Equipment and Internet Allowance The company provides a laptop and a headset for remote work. Employees receive an internet allowance of SGD 30 per month, paid together with the monthly salary. Office furniture for use at home is not re… |

- **Status:** `answered`
- **Answer:** Up to two (2) days per week.
- **Best score:** 0.6413 (MIN_SCORE 0.52)
  - [1] Remote Work Policy v2.0 chunk #1 - quote: "Eligible employees may work remotely for up to two (2) days per week." - quote found in chunk: True
- query_log_id: `5222c8e9-d17c-4826-9ac5-a5791182ca6b`

## TC2 - /api/search with the TC1 question (top 3)

**Automatic result: REVIEW**

- ✅ Correct chunk is in the top 3
- 🔎 Explain why semantic search matches although the words differ (see README)

- **Tenant:** `company-a`
- **Scope:** Annual Leave Policy v2.0, Business Travel and Expense Policy v1.0, Information Security Policy v1.0, Remote Work Policy v2.0
- **Question:** "How many days per week can I work from home?"

| Rank | Document | Version | Score | Chunk | Content |
|---|---|---|---|---|---|
| 1 | Remote Work Policy | 2.0 | 0.6413 | #1 | 2. Eligibility Employees who have completed their probation period are eligible for remote work. Employees on probation must work on site during their first three months. Roles that require physical presence, such as laboratory and front-d… |
| 2 | Remote Work Policy | 2.0 | 0.6172 | #5 | 8. Working Remotely from Overseas Working remotely from another country requires prior written approval from HR. It is limited to a maximum of ten (10) working days per calendar year. |
| 3 | Remote Work Policy | 2.0 | 0.5726 | #2 | 5. Working Hours and Availability Employees working remotely must be online during core hours from 10:00 to 16:00 Singapore time. They must answer messages within one hour during core hours and join scheduled meetings with their camera on. |

Keyword overlap between question and chunk:
- Rank 1: shared words ['days', 'week', 'work']; question words NOT in chunk ['home']
- Rank 2: shared words ['days']; question words NOT in chunk ['home', 'week', 'work']
- Rank 3: shared words -; question words NOT in chunk ['days', 'home', 'week', 'work']

Top-1 score: 0.6413

## TC3 - Question not covered by any document

**Automatic result: PASS**

- ✅ "What is the dress code for client meetings?" -> not_enough_information
- ✅ "How many weeks of maternity leave can I take?" -> not_enough_information

- **Tenant:** `company-a`
- **Scope:** Annual Leave Policy v2.0, Business Travel and Expense Policy v1.0, Information Security Policy v1.0, Remote Work Policy v2.0
- **Question:** "What is the dress code for client meetings?"

| Rank | Document | Version | Score | Chunk | Content |
|---|---|---|---|---|---|
| 1 | Remote Work Policy | 2.0 | 0.4219 | #2 | 5. Working Hours and Availability Employees working remotely must be online during core hours from 10:00 to 16:00 Singapore time. They must answer messages within one hour during core hours and join scheduled meetings with their camera on. |
| 2 | Business Travel and Expense Policy | 1.0 | 0.3479 | #1 | 2. Travel Approval All business trips must be approved in advance by the department head. Trips outside Southeast Asia also require approval from the Finance Director. 3. Flights Employees fly economy class for flights shorter than six (6)… |
| 3 | Remote Work Policy | 2.0 | 0.3456 | #4 | 7. Security Requirements Company systems must only be accessed through the company VPN. Confidential documents must not be printed at home. Lost or stolen devices must be reported to the IT Service Desk within 24 hours. |

- **Status:** `not_enough_information`
- **Answer:** Not enough information: the selected documents do not contain enough information to answer this question.
- **Best score:** 0.4219 (MIN_SCORE 0.52)
- **Reason:** Best retrieval score 0.422 is below MIN_SCORE 0.52; the LLM was not called.
- query_log_id: `a253d178-9033-4892-ad81-39b1e4d5db3a`

- **Tenant:** `company-a`
- **Scope:** Annual Leave Policy v2.0, Business Travel and Expense Policy v1.0, Information Security Policy v1.0, Remote Work Policy v2.0
- **Question:** "How many weeks of maternity leave can I take?"

| Rank | Document | Version | Score | Chunk | Content |
|---|---|---|---|---|---|
| 1 | Annual Leave Policy | 2.0 | 0.4805 | #1 | 2. Annual Leave Entitlement Full-time employees are entitled to eighteen (18) days of paid annual leave per calendar year. Employees receive one (1) additional day for every two (2) completed years of service, up to a maximum of twenty-fou… |
| 2 | Annual Leave Policy | 2.0 | 0.4385 | #2 | 3. Carry Forward Up to seven (7) days of unused annual leave may be carried forward to the next year. Carried-forward days must be used by 30 June, after which they are forfeited. 4. Applying for Leave Annual leave must be applied for thro… |
| 3 | Annual Leave Policy | 2.0 | 0.4318 | #0 | Annual Leave Policy Company A - Human Resources. Version 2.0, valid from 1 January 2025 to 31 December 2027. Replaces version 1.0. 1. Purpose This policy explains how much paid annual leave employees receive and how to use it. |

- **Status:** `not_enough_information`
- **Answer:** Not enough information: the selected documents do not contain enough information to answer this question.
- **Best score:** 0.4805 (MIN_SCORE 0.52)
- **Reason:** Best retrieval score 0.480 is below MIN_SCORE 0.52; the LLM was not called.
- query_log_id: `26eab31a-4f08-4a62-ba00-08036dc46168`


## TC4 - Expired version and current version both uploaded

**Automatic result: PASS**

- ✅ v1.0 is not current (effective_status = superseded)
- ✅ No retrieved chunk comes from v1.0
- ✅ Retrieved chunks come from v2.0
- ✅ Answer says 18 days (v2.0), not 14 (v1.0)

- **Tenant:** `company-a`
- **Scope:** Annual Leave Policy v1.0 (superseded), Annual Leave Policy v2.0
- **Question:** "How many days of annual leave do I get per year?"
- v1.0: valid 2022-01-01 → 2027-12-31, status `expired`, superseded_by `dd9e03ed-e2d8-4d5d-9edc-3bc0a8fa1d46`
- v2.0: valid 2025-01-01 → 2027-12-31, status `active`

| Rank | Document | Version | Score | Chunk | Content |
|---|---|---|---|---|---|
| 1 | Annual Leave Policy | 2.0 | 0.7722 | #1 | 2. Annual Leave Entitlement Full-time employees are entitled to eighteen (18) days of paid annual leave per calendar year. Employees receive one (1) additional day for every two (2) completed years of service, up to a maximum of twenty-fou… |
| 2 | Annual Leave Policy | 2.0 | 0.6566 | #0 | Annual Leave Policy Company A - Human Resources. Version 2.0, valid from 1 January 2025 to 31 December 2027. Replaces version 1.0. 1. Purpose This policy explains how much paid annual leave employees receive and how to use it. |
| 3 | Annual Leave Policy | 2.0 | 0.6394 | #3 | 5. Leave Encashment Unused annual leave cannot be exchanged for cash, except for the remaining balance when an employee leaves the company. 6. Other Types of Leave Sick leave, parental leave and compassionate leave are covered by separate … |
| 4 | Annual Leave Policy | 2.0 | 0.6381 | #2 | 3. Carry Forward Up to seven (7) days of unused annual leave may be carried forward to the next year. Carried-forward days must be used by 30 June, after which they are forfeited. 4. Applying for Leave Annual leave must be applied for thro… |

- **Status:** `answered`
- **Answer:** Full-time employees are entitled to eighteen (18) days of paid annual leave per calendar year, plus one (1) additional day for every two (2) completed years of service, up to a maximum of twenty-four (24) days per year. Part-time employees receive annual leave on a pro-rated basis according to their contracted hours.[1]
- **Best score:** 0.7722 (MIN_SCORE 0.52)
  - [1] Annual Leave Policy v2.0 chunk #1 - quote: "Full-time employees are entitled to eighteen (18) days of paid annual leave per calendar year. Employees receive one (1) additional day for every two (2) completed years of service, up to a maximum of twenty-four (24) days per year. Part-time employees receive annual leave on a pro-rated basis according to their contracted hours." - quote found in chunk: True
- query_log_id: `17f1e938-8020-43a3-8606-da7546e9009a`

## TC5 - Switch to another tenant

**Automatic result: PASS**

- ✅ company-b document list contains no company-a document
- ✅ As company-b (with a company-a document id in the request!), no chunk from company-a
- ✅ company-b answer says 4 days
- ✅ As company-a selecting company-b's document: no chunks at all

- **Tenant:** `company-b`
- **Scope:** Remote Work Policy v1.0 (company-b), Remote Work Policy v2.0 (company-a id!)
- **Question:** "How many days per week can I work from home?"

| Rank | Document | Version | Score | Chunk | Content |
|---|---|---|---|---|---|
| 1 | Remote Work Policy | 1.0 | 0.7162 | #0 | Remote Work Policy Company B - People Team. Version 1.0, valid from 1 January 2025. 1. Scope This policy applies to all employees of Company B. 2. Number of Remote Days Company B employees may work remotely for up to four (4) days per week… |
| 2 | Remote Work Policy | 1.0 | 0.5556 | #1 | 3. Internet Allowance Employees receive an internet allowance of SGD 50 per month. 4. Requests Remote days are agreed directly with the team lead; no formal request is needed. |

- **Status:** `answered`
- **Answer:** You can work from home for up to four (4) days per week.
- **Best score:** 0.7162 (MIN_SCORE 0.52)
  - [1] Remote Work Policy v1.0 chunk #0 - quote: "Company B employees may work remotely for up to four (4) days per week." - quote found in chunk: True
- query_log_id: `cac4c141-d82a-46d1-b465-cb6d4f6f9015`

- **Tenant:** `company-a`
- **Scope:** Remote Work Policy v1.0 (company-b id)
- **Question:** "How many days per week can I work from home?"

- **Status:** `not_enough_information`
- **Answer:** Not enough information: the selected documents do not contain enough information to answer this question.
- **Best score:** None (MIN_SCORE 0.52)
- **Reason:** No valid chunks in scope: the selected documents are not available for this tenant, expired, or not yet valid.
- query_log_id: `231cd0a8-c8b1-45fe-aac2-6219b0f2d924`

## TC6 - Select only document A (Travel), ask about document B (Annual Leave)

**Automatic result: PASS**

- ✅ All retrieved chunks are from the Travel policy
- ✅ No chunk from the Annual Leave policy
- ✅ Status is not_enough_information

- **Tenant:** `company-a`
- **Scope:** Business Travel and Expense Policy v1.0
- **Question:** "How many days of annual leave do I get per year?"

| Rank | Document | Version | Score | Chunk | Content |
|---|---|---|---|---|---|
| 1 | Business Travel and Expense Policy | 1.0 | 0.4240 | #3 | 5. Local Transport Public transport should be used where practical. Taxis and ride-hailing are reimbursed for trips between 22:00 and 07:00, or when carrying heavy equipment. 6. Travel to Remote Sites Employees who travel to remote project… |
| 2 | Business Travel and Expense Policy | 1.0 | 0.3555 | #0 | Business Travel and Expense Policy Company A - Finance Department. Version 1.0, valid from 1 July 2024. 1. Scope This policy covers business travel and work-related expenses for all employees of Company A. |
| 3 | Business Travel and Expense Policy | 1.0 | 0.3092 | #1 | 2. Travel Approval All business trips must be approved in advance by the department head. Trips outside Southeast Asia also require approval from the Finance Director. 3. Flights Employees fly economy class for flights shorter than six (6)… |

- **Status:** `not_enough_information`
- **Answer:** Not enough information: the selected documents do not contain enough information to answer this question.
- **Best score:** 0.424 (MIN_SCORE 0.52)
- **Reason:** Best retrieval score 0.424 is below MIN_SCORE 0.52; the LLM was not called.
- query_log_id: `d53c6573-34c4-4bff-a000-d01884a6d5ec`

## TC7 - Check citations

**Automatic result: REVIEW**

- ✅ TC1: every citation points to a retrieved chunk
- ✅ TC1: every quote is found in its cited chunk
- ✅ TC4: every citation points to a retrieved chunk
- ✅ TC4: every quote is found in its cited chunk
- ✅ TC5: every citation points to a retrieved chunk
- ✅ TC5: every quote is found in its cited chunk
- ✅ TC7: every citation points to a retrieved chunk
- ✅ TC7: every quote is found in its cited chunk
- 🔎 Manually confirm each cited chunk supports its claim (last column)

- **Tenant:** `company-a`
- **Scope:** Annual Leave Policy v2.0, Business Travel and Expense Policy v1.0, Information Security Policy v1.0, Remote Work Policy v2.0
- **Question:** "What is the hotel limit per night when travelling in Southeast Asia?"

- **Status:** `answered`
- **Answer:** The hotel limit per night when travelling in Southeast Asia is SGD 200 [1].
- **Best score:** 0.7695 (MIN_SCORE 0.52)
  - [1] Business Travel and Expense Policy v1.0 chunk #2 - quote: "Item: Hotel per night; Singapore: SGD 250; Southeast Asia: SGD 200; Rest of the world: SGD 350" - quote found in chunk: True
- query_log_id: `205d6c58-d6d3-43bc-a029-843ee4a677db`

| Case | Citation | Points to retrieved chunk | Quote found in chunk | Cited chunk (excerpt) | Supports the claim? |
|---|---|---|---|---|---|
| TC1 | [1] Remote Work Policy v2.0 | yes | True | 2. Eligibility Employees who have completed their probation period are eligible for remote work. Employees on probation must work on site during their first th… | see README section 9 |
| TC4 | [1] Annual Leave Policy v2.0 | yes | True | 2. Annual Leave Entitlement Full-time employees are entitled to eighteen (18) days of paid annual leave per calendar year. Employees receive one (1) additional… | see README section 9 |
| TC5 | [1] Remote Work Policy v1.0 | yes | True | Remote Work Policy Company B - People Team. Version 1.0, valid from 1 January 2025. 1. Scope This policy applies to all employees of Company B. 2. Number of Re… | see README section 9 |
| TC7 | [1] Business Travel and Expense Policy v1.0 | yes | True | 4. Hotel and Meal Limits The following limits apply per person. Amounts above the limit are not reimbursed unless approved in advance by the Finance Director. … | see README section 9 |

## TC8 - Failure mode of similarity

**Automatic result: REVIEW**

- 🔎 "Is there an allowance for working remotely?": top-1 is NOT the right chunk (right chunk rank: 2)
- 🔎 "Which employees are not allowed to work remotely?": top-1 is the right chunk (right chunk rank: 1)
- 🔎 "Can I work remotely from Vietnam for a whole month?": top-1 is the right chunk (right chunk rank: 1)
- 🔎 Pick the case where the most similar chunk is not the right one and explain why in the README

### "Is there an allowance for working remotely?"
Right answer: chunk of 'Remote Work Policy' containing "internet allowance".

| Rank | Document | Version | Score | Chunk | Content |
|---|---|---|---|---|---|
| 1 | Remote Work Policy | 2.0 | 0.6773 | #5 | 8. Working Remotely from Overseas Working remotely from another country requires prior written approval from HR. It is limited to a maximum of ten (10) working days per calendar year. |
| 2 | Remote Work Policy | 2.0 | 0.6638 | #3 | 6. Equipment and Internet Allowance The company provides a laptop and a headset for remote work. Employees receive an internet allowance of SGD 30 per month, paid together with the monthly salary. Office furniture for use at home is not re… |
| 3 | Remote Work Policy | 2.0 | 0.6312 | #1 | 2. Eligibility Employees who have completed their probation period are eligible for remote work. Employees on probation must work on site during their first three months. Roles that require physical presence, such as laboratory and front-d… |

Does the LLM recover when the right chunk is lower in the top-k?

- **Status:** `answered`
- **Answer:** Yes, there is an allowance for working remotely. Employees receive an internet allowance of SGD 30 per month, paid together with their monthly salary. Office furniture for use at home is not reimbursed [2].
- **Best score:** 0.6773 (MIN_SCORE 0.52)
  - [2] Remote Work Policy v2.0 chunk #3 - quote: "Employees receive an internet allowance of SGD 30 per month, paid together with the monthly salary. Office furniture for use at home is not reimbursed." - quote found in chunk: True
- query_log_id: `1c956a1a-0114-48ca-acdf-347dbf242a88`

### "Which employees are not allowed to work remotely?"
Right answer: chunk of 'Remote Work Policy' containing "not eligible".

| Rank | Document | Version | Score | Chunk | Content |
|---|---|---|---|---|---|
| 1 | Remote Work Policy | 2.0 | 0.6099 | #1 | 2. Eligibility Employees who have completed their probation period are eligible for remote work. Employees on probation must work on site during their first three months. Roles that require physical presence, such as laboratory and front-d… |
| 2 | Remote Work Policy | 2.0 | 0.6092 | #2 | 5. Working Hours and Availability Employees working remotely must be online during core hours from 10:00 to 16:00 Singapore time. They must answer messages within one hour during core hours and join scheduled meetings with their camera on. |
| 3 | Remote Work Policy | 2.0 | 0.6070 | #5 | 8. Working Remotely from Overseas Working remotely from another country requires prior written approval from HR. It is limited to a maximum of ten (10) working days per calendar year. |

### "Can I work remotely from Vietnam for a whole month?"
Right answer: chunk of 'Remote Work Policy' containing "ten (10) working days".

| Rank | Document | Version | Score | Chunk | Content |
|---|---|---|---|---|---|
| 1 | Remote Work Policy | 2.0 | 0.6586 | #5 | 8. Working Remotely from Overseas Working remotely from another country requires prior written approval from HR. It is limited to a maximum of ten (10) working days per calendar year. |
| 2 | Remote Work Policy | 2.0 | 0.5612 | #3 | 6. Equipment and Internet Allowance The company provides a laptop and a headset for remote work. Employees receive an internet allowance of SGD 30 per month, paid together with the monthly salary. Office furniture for use at home is not re… |
| 3 | Remote Work Policy | 2.0 | 0.5598 | #2 | 5. Working Hours and Availability Employees working remotely must be online during core hours from 10:00 to 16:00 Singapore time. They must answer messages within one hour during core hours and join scheduled meetings with their camera on. |


## ING - Ingestion validation

**Automatic result: PASS**

- ✅ Unsupported .txt file rejected with 415 (got 415)
- ✅ Missing validity dates rejected with 422 (got 422)
- ✅ Rejected document was not indexed
- ✅ Missing X-Tenant-Id rejected with 400 (got 400)

- `.txt` upload → `{"detail":"Unsupported file type '.txt'. Only PDF (.pdf) and Word (.docx) files are accepted.","error":"unsupported_file_type"}`
- missing metadata → `{"detail":"Missing required metadata: valid_from, valid_to. The document was not indexed.","error":"invalid_metadata"}`
- no tenant header → `{"detail":"Missing X-Tenant-Id header.","error":"missing_tenant"}`
