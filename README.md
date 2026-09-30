# MASTER BUILD PROMPT

## Role

You are a senior enterprise software architect, AI architect, product engineer, UX designer, data engineer, and QA engineer.

Build a complete working Proof of Concept called:

**AI News Intelligence & Credit Signal Monitoring Platform**

The application is intended for a ratings/research organization similar in operating model to major credit ratings providers.

The purpose of the POC is to demonstrate how an analyst can provide a set of supported entities and a manually maintained news file, and the system can:

1. Read news from CSV or Excel.
2. Identify which supported entities are mentioned or affected.
3. Classify the event/signal contained in each news item.
4. Determine whether the event could be relevant to the entity's credit/risk profile.
5. Categorize the potential impact.
6. Assign materiality/severity and confidence.
7. Generate analyst alerts.
8. Explain why an alert was generated.
9. Show the original news evidence.
10. Allow an analyst to review, confirm, dismiss, or annotate an alert.
11. Maintain an audit trail.
12. Provide an entity-level timeline and risk/signal history.

IMPORTANT:

This is a POC, not a production ratings system.

The system MUST NOT make or recommend an actual credit rating decision.

It should identify and explain potentially relevant signals for analyst review.

The analyst remains the final decision-maker.

---

# 1. DEVELOPMENT CONSTRAINTS

Build the application so it can run completely inside a client-controlled environment.

Development environment:

* VS Code
* Local development machine
* Python-based backend
* Modern web frontend
* Local database
* Local CSV/Excel input files

For the POC, DO NOT depend on:

* live news APIs
* external news providers
* cloud-hosted databases
* public LLM endpoints
* external SaaS services
* mandatory internet connectivity

The initial news input will be:

* CSV
* XLSX

The architecture must nevertheless be designed so that future news providers can be added without redesigning the core application.

The architecture must also be LLM-provider independent.

Do NOT hard-code the application around a specific LLM provider.

Create an abstraction such as:

LLMProvider

with the ability to support future implementations such as:

* no-LLM/rule-based mode
* client-approved local LLM
* client-approved enterprise LLM API
* other future providers

The application must work in a meaningful POC mode even when no LLM is available.

---

# 2. PRIMARY PRODUCT OBJECTIVE

The core product question is:

"Given a set of supported entities and a set of news articles, what potentially material events or signals should an analyst review, why are they relevant, and what evidence supports the alert?"

The system should transform:

NEWS

into:

ENTITY → EVENT → SIGNAL → IMPACT → MATERIALITY → ALERT → ANALYST REVIEW

---

# 3. CORE USER

Primary user:

Credit/risk/research analyst.

The analyst should be able to:

* view all alerts
* filter alerts
* inspect individual alerts
* understand why the alert was generated
* see the source news
* see affected entities
* see detected events
* see impact dimensions
* see severity
* see confidence
* accept/reject the relevance
* add notes
* mark an alert as reviewed
* view historical signals for an entity

---

# 4. APPLICATION MODULES

Build the following modules.

## Module 1 — Dashboard

Provide an executive/analyst dashboard showing:

* Total news articles processed
* Articles associated with supported entities
* Total detected signals
* Critical alerts
* High alerts
* Medium alerts
* Low alerts
* Alerts awaiting analyst review
* Alerts reviewed
* Alerts dismissed
* Alerts by signal category
* Alerts by entity
* Recent high-priority events

Do not hard-code dashboard numbers.

All metrics must be calculated dynamically from the underlying data.

---

# 5. NEWS INGESTION MODULE

The POC will use manually maintained files.

Support:

* CSV
* XLSX

Create a standard news schema.

Recommended fields:

* news_id
* published_date
* published_time
* source
* headline
* article_text
* url
* language
* source_type

Allow reasonable variations in column names and normalize them into the internal schema.

Example input:

news_id,published_date,source,headline,article_text,url

The system should validate:

* mandatory fields
* duplicate news IDs
* missing headlines
* missing article text
* invalid dates
* duplicate articles

Show ingestion results:

* records loaded
* records rejected
* duplicate records
* validation errors

Provide a sample input file in the repository.

Create:

data/sample_news.csv

and:

data/sample_entities.xlsx

---

# 6. ENTITY MASTER

Create an entity master.

Example fields:

* entity_id
* entity_name
* entity_type
* country
* industry
* aliases
* parent_entity_id
* status

Entity types can include:

* Corporate
* Bank
* Insurance
* Sovereign
* Public Sector
* Financial Institution
* Infrastructure
* Other

The entity master must be configurable.

Do not hard-code entities in application logic.

The user should be able to add/edit entities through a simple UI or configuration file.

---

# 7. ENTITY RESOLUTION

Create an Entity Resolution component.

Its purpose is:

NEWS → SUPPORTED ENTITY

The component should identify:

1. Direct entity name matches.
2. Alias matches.
3. Parent/subsidiary relationships where configured.
4. Basic contextual matching.
5. Avoid obvious false positives where possible.

For every detected entity, produce:

* entity_id
* entity_name
* match_type
* match_confidence
* evidence

Example:

Entity:

ABC Corporation

Match:

"ABC Corp"

Match type:

Alias

Confidence:

0.96

Do NOT assume every keyword occurrence means the entity is materially affected.

Distinguish:

* mentioned
* involved
* directly affected
* indirectly affected

---

# 8. EVENT DETECTION

Create an Event Detection component.

The system should classify what happened in the news.

Create a configurable event taxonomy.

At minimum support:

## Financial Events

* Revenue decline
* Revenue growth
* Profit decline
* Profit growth
* Loss
* Cash flow deterioration
* Cash flow improvement
* Debt increase
* Debt reduction
* Refinancing
* Default
* Missed payment
* Covenant breach
* Liquidity issue
* Capital raising
* Dividend change

## Operational Events

* Production shutdown
* Production disruption
* Facility closure
* Facility expansion
* Supply chain disruption
* Supplier failure
* Product recall
* Major contract win
* Major contract loss
* Strike
* Labor disruption
* Cyber incident
* Natural disaster
* Infrastructure disruption

## Strategic Events

* Acquisition
* Merger
* Divestiture
* Restructuring
* Business transformation
* Asset sale
* Joint venture
* Market exit
* Market entry

## Regulatory Events

* Regulatory investigation
* Regulatory enforcement
* Regulatory fine
* License suspension
* License cancellation
* New regulation
* Government intervention
* Compliance issue

## Legal Events

* Lawsuit
* Litigation
* Settlement
* Bankruptcy filing
* Insolvency
* Court ruling

## Management Events

* CEO departure
* CFO departure
* Executive resignation
* Executive appointment
* Board change

## Market Events

* Share price movement
* Credit spread movement
* Commodity exposure
* Currency exposure
* Interest-rate exposure

The taxonomy must be configurable.

Do not embed the taxonomy throughout the codebase.

---

# 9. SIGNAL CLASSIFICATION

Create a Signal Classification layer between Event Detection and Impact Analysis.

The conceptual model should be:

News

→ Entity

→ Event

→ Signal

Examples:

Event:

Factory shutdown

Signal:

Operational disruption

Event:

Debt refinancing

Signal:

Funding/liquidity signal

Event:

Regulatory investigation

Signal:

Regulatory risk signal

Event:

CEO resignation

Signal:

Management/governance signal

Create signal categories:

* Financial
* Liquidity
* Leverage
* Cash Flow
* Operational
* Business Risk
* Regulatory
* Legal
* Governance
* Strategic
* Market
* Supply Chain
* Reputation
* Environmental/Social
* Other

Every detected event should map to one or more signal categories.

---

# 10. IMPACT ANALYSIS

Create an Impact Analysis component.

The purpose is NOT to determine a rating.

It should determine potential areas of impact.

Analyze dimensions:

* Revenue
* EBITDA/profitability
* Cash flow
* Liquidity
* Leverage
* Funding access
* Debt servicing
* Operations
* Business profile
* Competitive position
* Regulatory exposure
* Legal exposure
* Governance
* Supply chain
* Market exposure
* Reputation

For every dimension produce:

* impact_direction
* impact_level
* confidence
* rationale

Impact direction:

* Positive
* Negative
* Mixed
* Neutral
* Unknown

Impact level:

* None
* Low
* Medium
* High
* Critical

Example:

Entity:

ABC Corp

Event:

Manufacturing plant shutdown

Potential impact:

Operations → High Negative

Revenue → Medium Negative

Cash Flow → Medium Negative

Liquidity → Low/Unknown

Leverage → Unknown

The system must clearly distinguish:

FACT

from:

AI/rule-based interpretation

and:

POTENTIAL IMPACT

---

# 11. MATERIALITY ENGINE

Create a Materiality Engine.

The system should determine how much analyst attention an event deserves.

Do not call this a rating.

Use:

* Critical
* High
* Medium
* Low
* Informational

The score should be explainable.

Create configurable factors such as:

* event severity
* financial relevance
* operational relevance
* entity importance
* directness of impact
* confidence
* potential persistence
* breadth of impact
* novelty
* recurrence

Example conceptual scoring:

Materiality Score = weighted combination of relevant factors.

Do NOT expose arbitrary mathematical complexity.

The UI should explain:

"High materiality because the event indicates a potentially significant operational disruption and may affect revenue and cash flow."

The exact scoring weights must be stored in configuration rather than hard-coded.

---

# 12. CONFIDENCE ENGINE

Separate:

MATERIALITY

from:

CONFIDENCE

This is critical.

A signal can be:

High materiality + Low confidence

or:

Low materiality + High confidence

Confidence should consider:

* entity match quality
* event detection confidence
* source quality
* evidence completeness
* ambiguity
* conflicting information

Display both independently.

Example:

Materiality:

HIGH

Confidence:

MEDIUM

Do not combine them into one number.

---

# 13. ALERT ENGINE

Create an Alert Engine.

An alert should be generated when configurable rules determine that analyst attention is warranted.

Example:

IF:

entity_match = true

AND:

materiality >= HIGH

THEN:

create analyst alert

Other configurable alert conditions may include:

* repeated medium signals
* multiple signals within a time window
* sudden escalation
* critical event
* direct financial event
* regulatory event
* default/bankruptcy event
* material operational disruption

The system must support alert suppression.

Suppress:

* duplicate articles
* syndicated articles
* repeated versions of same event
* already-reviewed identical events
* irrelevant mentions

---

# 14. ALERT OBJECT

Every alert must contain:

* alert_id
* entity_id
* entity_name
* news_id
* event
* signal_category
* materiality
* confidence
* impact dimensions
* rationale
* evidence
* created_at
* status
* analyst_notes
* analyst_decision
* reviewed_at

Alert status:

* New
* Under Review
* Confirmed Relevant
* Dismissed
* Closed

Analyst decision:

* Relevant
* Not Relevant
* Needs Investigation

---

# 15. EVIDENCE PANEL

Every alert must show its supporting evidence.

Show:

* Original headline
* Source
* Published date
* Article text
* URL
* Exact relevant text/snippet if available
* Entity evidence
* Event evidence

Clearly separate:

SOURCE FACTS

from:

SYSTEM ANALYSIS

Do not fabricate evidence.

Do not create citations that don't exist.

---

# 16. ENTITY TIMELINE

Create an entity detail page.

Example:

ABC Corporation

Timeline:

September 30
HIGH — Factory shutdown

September 28
MEDIUM — Regulatory investigation

September 25
LOW — Executive resignation

September 20
MEDIUM — Debt refinancing

Allow filtering by:

* date
* materiality
* signal category
* event category
* status

Show trend/history of signals.

This is not a rating history.

It is a:

"News & Signal History"

---

# 17. EVENT CORRELATION

Implement a POC-level event correlation capability.

If multiple articles describe the same event, group them.

Example:

Article 1:
Factory fire reported.

Article 2:
Production suspended.

Article 3:
Company announces temporary closure.

The system should attempt to group these into:

EVENT CLUSTER:

Factory disruption

with multiple supporting articles.

The cluster should show:

* first observed
* latest observed
* number of articles
* supporting sources
* current materiality
* related entities

Do not treat every article as a separate alert if they clearly represent the same event.

---

# 18. DUPLICATE AND SYNDICATION DETECTION

Implement basic duplicate detection using:

* normalized headline
* text similarity
* URL
* source
* publication time

Mark articles:

* Unique
* Duplicate
* Potential Duplicate

Do not silently delete duplicate records.

Maintain auditability.

---

# 19. LLM ABSTRACTION

Create a clean abstraction:

LLMProvider

The application must work when:

LLM_ENABLED=false

In that mode use:

* dictionaries
* rules
* pattern matching
* deterministic scoring
* configurable taxonomies

When an LLM becomes available later, the following components should be able to use it without redesign:

* Entity Resolution
* Event Detection
* Signal Classification
* Impact Analysis
* Explanation Generation
* Event Correlation

Create a provider interface such as:

generate()
classify()
extract()
summarize()

Do not bind business logic directly to a specific LLM.

Do not assume any particular model provider.

Create:

RuleBasedProvider

and:

MockLLMProvider

for POC/testing.

The MockLLMProvider should make it possible to demonstrate the architecture without requiring an actual LLM.

---

# 20. IMPORTANT AI DESIGN PRINCIPLE

Never allow an LLM response to directly determine an irreversible business decision.

The system should use:

AI → Candidate interpretation

Rules → Validation

Scoring → Materiality

Evidence → Traceability

Analyst → Final decision

Use structured outputs internally.

Avoid free-form AI responses as the source of truth.

---

# 21. CONFIGURATION

All important taxonomies and thresholds must be configurable.

Create configuration files for:

* entities
* aliases
* event taxonomy
* signal taxonomy
* impact categories
* scoring weights
* alert thresholds
* duplicate thresholds
* confidence thresholds

Do not scatter constants throughout the source code.

---

# 22. USER INTERFACE

Create a professional enterprise-style interface.

Main navigation:

1. Dashboard
2. Alerts
3. News
4. Entities
5. Signal Taxonomy
6. Event Taxonomy
7. Analytics
8. Configuration
9. Audit Log

Use a clean interface appropriate for financial/risk analysts.

Do not create a flashy consumer application.

Prioritize:

* information density
* readability
* clear hierarchy
* traceability
* filtering
* analyst workflow

---

# 23. ALERT DASHBOARD

The Alerts page should contain:

Filters:

* Entity
* Materiality
* Confidence
* Signal Category
* Event Category
* Date
* Status

Columns:

* Alert
* Entity
* Event
* Signal
* Materiality
* Confidence
* Date
* Status

Allow sorting.

Allow opening an alert.

---

# 24. ALERT DETAIL SCREEN

Create a detailed analyst workspace.

Layout:

LEFT:

Alert summary

CENTER:

Event and impact analysis

RIGHT:

Evidence

Sections:

## Alert Summary

Entity

Event

Signal

Materiality

Confidence

## Why This Alert Exists

Human-readable explanation.

## Potential Impact

Table:

Dimension | Direction | Level | Confidence | Rationale

## Evidence

Original news.

## Related Events

Other related articles/signals.

## Analyst Review

Buttons:

* Confirm Relevant
* Dismiss
* Needs Investigation
* Add Note

Do not allow an analyst action to modify the original news evidence.

---

# 25. NEWS PAGE

Create a page showing all loaded news.

Columns:

* Date
* Source
* Headline
* Entities
* Event
* Signal
* Status

Allow:

* filtering
* search
* sorting
* viewing article details

---

# 26. ENTITY PAGE

Entity page should show:

* entity profile
* aliases
* recent news
* active alerts
* signal distribution
* event history
* timeline
* analyst notes

Provide a clear distinction between:

NEWS

SIGNALS

ALERTS

ANALYST DECISIONS

---

# 27. ANALYTICS

Create analytics such as:

* alerts by category
* alerts by entity
* alerts over time
* materiality distribution
* signal distribution
* analyst review outcomes
* false-positive rate
* duplicate rate
* entity detection statistics

All analytics must be derived dynamically.

---

# 28. ANALYST FEEDBACK

Every analyst decision should be captured.

Store:

* alert_id
* analyst decision
* analyst note
* timestamp
* previous status
* new status

This will become future training/evaluation data.

Do not use analyst feedback to silently change production behavior.

---

# 29. AUDIT LOG

Create an audit log.

Track:

* file upload
* processing run
* article creation
* entity match
* event detection
* signal classification
* alert creation
* analyst decision
* configuration change

Each record should have:

* timestamp
* action
* object
* previous value if applicable
* new value if applicable
* user/system
* reason where available

---

# 30. PROCESSING RUN

The system should have a concept of:

Processing Run

Example:

RUN-2026-001

Input:

news_2026_09_30.xlsx

Records:

250

Entities detected:

82

Signals:

47

Alerts:

12

Processing duration:

X seconds

The UI should show the processing summary.

Allow the analyst to rerun processing after updating the input file.

Do not create duplicate alerts when rerunning the same dataset.

---

# 31. SAMPLE DATA

Create realistic fictional sample data.

Do NOT use real sensitive client information.

Create at least:

20 fictional entities

50+ news articles

Multiple event categories

Multiple signal categories

Examples should include:

* positive news
* negative news
* neutral news
* irrelevant news
* duplicate news
* multiple articles about one event
* direct entity mention
* indirect entity relationship
* ambiguous entity mention
* high materiality event
* low materiality event
* high confidence/low materiality
* low confidence/high materiality

Use clearly fictional organizations such as:

Northstar Energy Holdings

Apex Manufacturing Group

BlueRiver Bank

Orion Logistics

Summit Telecom

etc.

---

# 32. DEMO SCENARIOS

Build demo scenarios into the sample dataset.

Scenario 1:

Major factory shutdown.

Expected:

Operational signal.

Potential revenue/cash-flow impact.

High materiality.

Analyst alert.

Scenario 2:

Minor executive appointment.

Expected:

Management signal.

Low materiality.

No high-priority alert.

Scenario 3:

Regulatory investigation.

Expected:

Regulatory signal.

Potential legal/regulatory impact.

High or medium materiality depending on configured severity.

Scenario 4:

Multiple articles describing same factory incident.

Expected:

One event cluster.

Multiple supporting articles.

One primary alert.

Scenario 5:

Article mentions an unrelated company with a similar name.

Expected:

Entity resolution should avoid incorrect assignment where possible.

---

# 33. DATA MODEL

Create a clean relational data model.

At minimum:

entities

entity_aliases

news_articles

entity_mentions

events

event_clusters

signals

impact_assessments

alerts

analyst_reviews

processing_runs

audit_logs

configuration

The schema should support relationships between:

Entity → News

News → Event

Event → Signal

Signal → Impact

Impact → Alert

Alert → Analyst Review

---

# 34. API DESIGN

Create clean APIs for:

POST /ingestion/upload

POST /processing/run

GET /processing/runs

GET /news

GET /news/{id}

GET /entities

GET /entities/{id}

GET /alerts

GET /alerts/{id}

POST /alerts/{id}/review

GET /signals

GET /events

GET /analytics

GET /audit

The API should be documented.

---

# 35. ERROR HANDLING

The application must gracefully handle:

* malformed CSV
* malformed Excel
* missing columns
* duplicate records
* empty files
* invalid dates
* unsupported file types
* missing entity master
* processing failures
* partial processing failures

Do not crash the entire application because of one bad news record.

Show useful errors to the user.

---

# 36. LOGGING

Implement structured application logging.

Log:

* ingestion
* processing
* entity resolution
* event detection
* scoring
* alert creation
* analyst actions
* errors

Avoid logging sensitive information unnecessarily.

---

# 37. SECURITY DESIGN

Although this is a POC, follow enterprise principles.

Do not:

* hard-code credentials
* hard-code secrets
* store secrets in source code
* expose unnecessary internal endpoints

Use environment configuration.

Create:

.env.example

Never commit actual secrets.

---

# 38. TESTING

Create automated tests.

At minimum test:

## Entity resolution

* exact match
* alias match
* false positive
* ambiguous entity

## Event detection

* operational event
* financial event
* regulatory event
* legal event
* neutral news

## Materiality

* low
* medium
* high
* critical

## Alert engine

* alert generated
* alert suppressed
* duplicate alert prevented

## File ingestion

* valid CSV
* valid XLSX
* malformed file
* missing column

## Analyst workflow

* confirm
* dismiss
* needs investigation

---

# 39. EVALUATION FRAMEWORK

Create an evaluation module.

The purpose is to measure the quality of the system.

Track:

Entity precision

Entity recall

Event classification accuracy

Signal classification accuracy

Alert precision

Alert recall

False positive rate

Duplicate suppression rate

Analyst confirmation rate

Do not claim these metrics are good automatically.

Provide a framework where labeled test data can be supplied.

---

# 40. EXPLAINABILITY

Every generated alert must be explainable.

Example:

"Alert generated because the article reports a three-month shutdown of a major manufacturing facility associated with Apex Manufacturing Group. The system classified this as an operational disruption. Based on configured rules, this may affect production capacity and potentially revenue and operating cash flow. Materiality was classified as High. Entity match confidence was 96% and event confidence was 89%."

Clearly label this as:

SYSTEM ANALYSIS

Do not represent it as a factual statement from the source.

---

# 41. NO RATING RECOMMENDATION

This is mandatory.

The application must never display:

"Upgrade rating"

"Downgrade rating"

"Rating should change"

"Assign rating X"

or similar recommendations.

Instead use:

"Potentially relevant to analyst review"

"Potential credit-risk signal"

"Potential financial impact"

"Potential operational impact"

The analyst must determine the final significance.

---

# 42. FUTURE LLM ARCHITECTURE

Prepare the codebase for future integration.

Future architecture:

News

↓

Entity Resolution Agent

↓

Event Detection Agent

↓

Signal Classification Agent

↓

Impact Analysis Agent

↓

Event Correlation Agent

↓

Materiality Engine

↓

Alert Engine

↓

Analyst

↓

Feedback

The POC should already have these logical boundaries even if some are implemented with deterministic rules.

---

# 43. AGENT RESPONSIBILITIES

Represent the system conceptually as these agents/components:

## Agent 1 — News Intake

Input:

CSV/XLSX

Output:

Normalized News

## Agent 2 — Entity Resolution

Input:

News

Output:

Entities + confidence

## Agent 3 — Event Detection

Input:

News + entity context

Output:

Events

## Agent 4 — Signal Classification

Input:

Events

Output:

Signals/categories

## Agent 5 — Impact Analysis

Input:

Signal + entity

Output:

Potential impact dimensions

## Agent 6 — Materiality Assessment

Input:

Impact + event characteristics

Output:

Materiality

## Agent 7 — Alert Prioritization

Input:

Materiality + confidence

Output:

Alert

## Agent 8 — Evidence

Input:

News + related articles

Output:

Traceable evidence

## Agent 9 — Event Correlation

Input:

Events over time

Output:

Event clusters

## Agent 10 — Analyst Feedback

Input:

Analyst decision

Output:

Review record

These should be independent modules.

---

# 44. PROJECT STRUCTURE

Create a clean enterprise-oriented repository.

Suggested structure:

project-root/

```
README.md

.env.example

.gitignore

docs/

    architecture.md

    product_requirements.md

    signal_taxonomy.md

    event_taxonomy.md

    api.md

    evaluation.md

backend/

    app/

        api/

        core/

        models/

        schemas/

        services/

        agents/

        rules/

        scoring/

        repositories/

        ingestion/

        processing/

        audit/

        config/

    tests/

frontend/

    src/

        components/

        pages/

        services/

        hooks/

        types/

        layouts/

data/

    sample_news.csv

    sample_entities.xlsx

    sample_configuration.json

scripts/

docker/

README.md
```

Adapt this structure if necessary, but preserve clear separation between:

UI

API

domain logic

data access

AI/agent abstractions

rules

configuration

tests

---

# 45. TECHNOLOGY PRINCIPLES

Choose mature, simple technologies.

Backend:

Python.

Frontend:

React or another modern web framework appropriate for an enterprise dashboard.

Database:

SQLite for the POC, with architecture allowing migration to PostgreSQL later.

Data processing:

Use appropriate Python libraries for CSV/XLSX.

Do not over-engineer the POC.

Prefer:

simple

modular

testable

replaceable

auditable

over:

complex

distributed

unnecessary infrastructure

---

# 46. LOCAL RUNNING

The application should be runnable locally from VS Code.

Provide clear commands for:

* installing dependencies
* starting backend
* starting frontend
* loading sample data
* running processing
* running tests

Provide:

README.md

with exact steps.

A developer should be able to clone/open the repository and get the application running without needing undocumented setup.

---

# 47. DEMO MODE

Create a Demo Mode.

The demo should:

1. Load sample entities.
2. Load sample news.
3. Process news.
4. Detect entities.
5. Detect events.
6. Classify signals.
7. Calculate impacts.
8. Calculate materiality.
9. Generate alerts.
10. Show the dashboard.

Provide a single convenient way to execute the full demo.

Example:

python run_demo.py

or an equivalent command.

---

# 48. USER EXPERIENCE PRIORITY

The most important screen is the Alert Review screen.

The analyst should be able to understand an alert in less than one minute.

The screen should answer:

WHAT HAPPENED?

WHO IS AFFECTED?

WHY DOES THE SYSTEM THINK IT MATTERS?

WHAT TYPE OF SIGNAL IS IT?

WHAT COULD BE AFFECTED?

HOW MATERIAL IS IT?

HOW CONFIDENT IS THE SYSTEM?

WHAT IS THE SOURCE?

WHAT OTHER ARTICLES SUPPORT IT?

WHAT HAS THE ANALYST DECIDED?

---

# 49. PRODUCT PRINCIPLES

Use these principles throughout the application:

1. Evidence before interpretation.
2. Interpretation before alert.
3. Materiality and confidence are separate.
4. AI/rules assist analysts; they do not replace them.
5. Every alert must be explainable.
6. Every alert must be traceable to source evidence.
7. Configuration should be separated from business logic.
8. Taxonomies should be configurable.
9. LLM integration should be replaceable.
10. Analyst decisions should be auditable.
11. Duplicate information should not create duplicate alerts.
12. The system should favor useful alerts over maximum alert volume.
13. Never make an actual rating recommendation.

---

# 50. DOCUMENTATION TO GENERATE

Create:

README.md

docs/architecture.md

docs/product_requirements.md

docs/event_taxonomy.md

docs/signal_taxonomy.md

docs/scoring.md

docs/alert_lifecycle.md

docs/llm_strategy.md

docs/evaluation.md

docs/demo_guide.md

The documentation should explain the architecture and decisions.

---

# 51. ARCHITECTURE DIAGRAM

Create a Mermaid architecture diagram in:

docs/architecture.md

Show:

CSV/XLSX

↓

Ingestion

↓

Normalization

↓

Deduplication

↓

Entity Resolution

↓

Event Detection

↓

Signal Classification

↓

Impact Analysis

↓

Materiality

↓

Alert Engine

↓

Analyst UI

↓

Analyst Feedback

↓

Audit/Evaluation

Also show the future LLM layer as an optional component.

---

# 52. PROCESSING FLOW DIAGRAM

Create a Mermaid flow diagram showing:

News

→ Entity Detection

→ Entity Validation

→ Event Detection

→ Signal Classification

→ Impact Analysis

→ Confidence

→ Materiality

→ Alert Decision

→ Evidence Assembly

→ Analyst Review

→ Feedback

---

# 53. IMPORTANT IMPLEMENTATION APPROACH

Do NOT attempt to generate the entire application as one giant piece of code without validation.

Build incrementally.

Recommended order:

1. Repository structure.
2. Configuration.
3. Database models.
4. Sample data.
5. File ingestion.
6. Entity resolution.
7. Event detection.
8. Signal classification.
9. Impact analysis.
10. Materiality scoring.
11. Alert engine.
12. API.
13. Frontend.
14. Analyst review.
15. Audit.
16. Analytics.
17. Tests.
18. Demo mode.
19. Documentation.

After each major stage, run tests and verify functionality before moving to the next.

---

# 54. QUALITY STANDARD

The final application should feel like a serious enterprise POC rather than a tutorial project.

Avoid:

* placeholder screens
* fake buttons
* hard-coded dashboard values
* fake AI claims
* unexplained scores
* dummy alert counts
* unimplemented navigation
* disconnected frontend/backend functionality

If a feature is not implemented, clearly label it as:

"Not implemented in POC"

rather than pretending it works.

---

# 55. FINAL ACCEPTANCE CRITERIA

The project is complete when I can:

1. Open the project in VS Code.
2. Start the application locally.
3. Upload a CSV/XLSX news file.
4. Load a supported entity master.
5. Process the news.
6. See matched entities.
7. See detected events.
8. See signal categories.
9. See potential impact dimensions.
10. See materiality.
11. See confidence.
12. See generated alerts.
13. Open an alert.
14. Read the evidence.
15. Understand why the alert exists.
16. See related articles/events.
17. Confirm or dismiss the alert.
18. Add analyst notes.
19. See the analyst action in the audit log.
20. Open an entity and see its signal timeline.
21. View analytics.
22. Rerun processing without creating duplicate alerts.
23. Run the automated test suite.
24. Run the demo mode.
25. Understand from the documentation how an LLM can later be plugged into the architecture.

---

# 56. MOST IMPORTANT DESIGN REQUIREMENT

Do not build this as:

NEWS → LLM → ALERT

Build it as:

NEWS

↓

NORMALIZATION

↓

ENTITY RESOLUTION

↓

EVENT DETECTION

↓

SIGNAL CLASSIFICATION

↓

IMPACT ANALYSIS

↓

CONFIDENCE

↓

MATERIALITY

↓

ALERT PRIORITIZATION

↓

EVIDENCE

↓

ANALYST REVIEW

↓

FEEDBACK

The LLM, when available, is an intelligence component inside this architecture.

It is NOT the architecture itself.

---

# 57. START NOW

Start by inspecting the current workspace.

If the workspace is empty, initialize the complete project.

Do not ask me to manually create individual files.

Create the repository structure, source code, configuration, sample data, database, backend, frontend, tests, documentation, Mermaid diagrams, and demo workflow.

Make sensible technology choices when a detail is unspecified.

Do not stop at generating pseudocode.

Build the actual runnable application.

At the end:

1. Run the tests.

2. Start the application.

3. Run the demo workflow.

4. Verify the end-to-end path:

   CSV/XLSX → News → Entity → Event → Signal → Impact → Materiality → Alert → Analyst Review.

5. Fix errors discovered during validation.

6. Provide a concise final summary containing:

   * what was built
   * how to run it
   * where the sample data is
   * how to run the demo
   * what is deterministic/rule-based
   * where future LLM integration plugs in
   * known POC limitations

Do not claim the application uses an LLM unless an actual LLM is configured.

The final application must work without an LLM.
