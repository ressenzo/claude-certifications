# Roadmap: Claude Certified Developer – Foundations (CCDV-F)

*Prepared December 17, 2026. Based on exam guide v1.1 (effective December 7, 2026). Always confirm details on Anthropic's Partner Academy and Claude Academy, since course catalogs and exam guides change.*

---

## 1. Exam at a glance

| Item | Detail |
| --- | --- |
| Exam code | CCDV-F |
| Questions | 70 (60 scored + 10 unscored trial items), scenario-based multiple choice |
| Time | 120 minutes |
| Passing score | 720 on a scale of 100–1,000 |
| Fee | US$125 (before any partner-tier discount) |
| Delivery | Pearson, online proctored or test center; English or Japanese |
| Validity | 12 months; on-time renewal is free |
| Prerequisites | None formally required |
| Eligibility | Currently limited to people at **Claude Partner Network** organizations, registering with a recognized company email |
| Retakes | After 14 days, then 30 days, then 90 days; max 4 attempts per rolling 12 months |

> **Important:** you take the **new** exam version (guide v1.1), since the version is decided by your exam date. Any study material written before December 7, 2026 overweights API integration and underweights evals and Claude Code.

---

## 2. Exam domains (v1.1) and where to spend your time

| # | Domain | Weight | ~Scored Qs |
| --- | --- | --- | --- |
| 1 | Applications and Integration | 20% | 12 |
| 2 | Agents and Workflows | 17% | 10 |
| 3 | Prompt and Context Engineering | 15% | 9 |
| 4 | Model Selection and Optimization | 12% | 7 |
| 5 | Eval, Testing, and Debugging | 10% | 6 |
| 6 | Tools and MCP | 10% | 6 |
| 7 | Claude Code | 8% | 5 |
| 8 | Security and Safety | 8% | 5 |

---

## 3. Course roadmap (with links)

All Claude Academy courses are free and hosted on Skilljar. Create a free account at [anthropic.skilljar.com](https://anthropic.skilljar.com/) to enroll. The official prep course lives on the Partner Academy, which requires a partner login.

### Phase 0 (optional): Foundations

| Course | Length | Why |
| --- | --- | --- |
| [Claude 101](https://anthropic.skilljar.com/claude-101) | ~2.5 h | Everyday Claude features. Skip if you already use Claude daily. |
| [AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations) | ~3–4 h | Mental models for working with AI (the 4D framework). Listed as a recommended prerequisite of the official prep course. |
| [AI Capabilities and Limitations](https://anthropic.skilljar.com/ai-capabilities-and-limitations) | ~3.5 h | How generative AI behaves and why: next-token prediction, knowledge, working memory, steerability. Also a recommended prerequisite. |

### Phase 1: Core platform and Claude Code

| Order | Course | Length | Domains covered |
| --- | --- | --- | --- |
| 1 | [Claude Code 101](https://anthropic.skilljar.com/claude-code-101) | ~1.5 h (12 lessons) | Claude Code: install, daily workflow, CLAUDE.md, subagents, skills, MCP, hooks |
| 2 | [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) | ~1 h | Claude Code: plan mode, permission modes, hooks, headless mode, scheduled runs, GitHub Actions / code review, plugins |
| 3 | [Claude Platform 101](https://anthropic.skilljar.com/claude-platform-101) | ~1.5 h (13 lessons) | Applications and Integration, Model Selection; also built-in tools, Skills, MCP, managed agents |

### Phase 2: Deep API work (highest priority)

| Order | Course | Length | Domains covered |
| --- | --- | --- | --- |
| 4 | [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api) | ~9 h (67 lessons, 8 quizzes) | Applications and Integration, Prompt and Context Engineering, Tools and MCP, Agents and Workflows, Model Selection and Optimization, Eval |

This is the largest course on the path and maps to most of the exam. Pay special attention to: tool use and the tool-use loop, streaming, structured output, prompt caching, prompt evaluation (test datasets and model-based grading), extended thinking, citations, and workflows vs. agents.

### Phase 3: MCP and agent extensions

| Order | Course | Length | Domains covered |
| --- | --- | --- | --- |
| 5 | [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol) | ~1 h (10 lessons) | Tools and MCP: build MCP servers and clients in Python (tools, resources, prompts) |
| 6 | [Model Context Protocol: Advanced Topics](https://anthropic.skilljar.com/model-context-protocol-advanced-topics) | ~1.5 h (11 lessons) | Tools and MCP: sampling, notifications, roots, transports (stdio, StreamableHTTP); a recommended prerequisite of the official prep course |
| 7 | [Introduction to Agent Skills](https://anthropic.skilljar.com/introduction-to-agent-skills) | short (6 lessons) | Claude Code, Tools and MCP: Skills vs. CLAUDE.md, hooks, subagents |
| 8 | [Introduction to Subagents](https://anthropic.skilljar.com/introduction-to-subagents) | ~20–45 min (4 lessons) | Claude Code, Agents and Workflows |

### Phase 4: The official prep course

| Order | Course | Where |
| --- | --- | --- |
| 9 | [Claude Certified Developer – Foundations Prep Course](https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations) | Anthropic Partner Academy (partner login required) |

Lessons in the path include:

1. **MSO Foundations**, model fundamentals (~57 min)
2. **Production-Grade Prompting, Agents & Tool Use**
3. **Claude Code, MCP & Integration** (~142 min)
4. **Production Engineering, Evals & Security**

It also covers packaging a build into a reusable accelerator and choosing where a workload runs. This course is aimed squarely at the exam blueprint, so do it **after** the foundational courses above.

### Phase 5: Exam readiness

1. Download the **CCDV-F Exam Guide v1.1** (PDF) from the [Partner Academy certifications page](https://anthropic-partners.skilljar.com/page/partner-certifications) and rate yourself on every objective.
2. Work through the **3 official sample questions** in the guide (the only official practice material; the old practice exam was retired).
3. Optionally use third-party practice tests, but check that they follow the **December 7, 2026 blueprint**.

### Optional deep dives (not required)

| Course | Link | Why |
| --- | --- | --- |
| Claude with Amazon Bedrock | [anthropic.skilljar.com](https://anthropic.skilljar.com/) (see catalog) | Only if your workload runs on AWS |
| Claude on Google Cloud (Vertex AI) | [anthropic.skilljar.com](https://anthropic.skilljar.com/) (see catalog) | Only if your workload runs on Google Cloud |

Full catalog: [Anthropic Academy courses](https://anthropic.skilljar.com/)

---

## 4. Suggested 4-week study plan

| Week | Focus | Courses / activities |
| --- | --- | --- |
| 1 | Foundations and Claude Code | Claude Code 101, Claude Code in Action, Claude Platform 101. Install the Anthropic SDK and Claude Code; get an API key. |
| 2 | API deep dive | Building with the Claude API (spread over the week, ~9 h). Do the labs; don't just watch. |
| 3 | MCP, Skills, subagents, agents | Intro to MCP, MCP Advanced, Agent Skills, Subagents. Build a small MCP server and a tool-using agent. |
| 4 | Official prep + practice | Developer Foundations Prep Course, exam guide self-assessment, sample questions, weak-domain review. |

Total course time is roughly **20–25 hours** plus hands-on project time.

---

## 5. Hands-on project (strongly recommended)

The exam guide suggests building **one complete tool-using agent or workflow** that includes:

- Custom tools or an MCP server
- Structured output with strict validation
- Prompt caching
- An evaluation run against a golden set (ideally with an LLM-as-judge calibrated against human labels)
- Deterministic guardrails (hooks, least-privilege permissions)
- Server-side API key handling

One project like this touches almost every domain.

---

## 6. Exam-day mindset (patterns the exam rewards)

- **Fix the cause, not the symptom.** Many questions give you a trace, an error, or usage data and ask for the real root-cause fix.
- **Enforce in code, not in prompts.** If an action must always or never happen, prefer hooks, guardrails, and least privilege over instructions the model might ignore.
- **Know the API details:** stop reasons, streaming events, cache breakpoint placement, tool description quality.
- **Workflow vs. agent:** choose the simplest design that meets the requirement.
- **Secrets:** never embed API keys in clients; proxy through a backend with workspace-scoped keys per environment.

---

## 7. Eligibility and registration checklist

- [ ] Confirm your employer is a Claude Partner Network member
- [ ] Confirm your company email domain is on the partner record (adding a domain can take 7–10 days)
- [ ] Sign in to the [Anthropic Partner Academy](https://anthropic-partners.skilljar.com/) with that email
- [ ] Download the exam guide and read the exam policy
- [ ] Register, schedule, and pay via Pearson (name must match your government ID)
- [ ] Choose online proctoring or a test center, and your language (English or Japanese)

---

## Sources

- Educative, *Claude Certified Developer Certification: Complete Guide (2027)*: https://www.educative.io/blog/claude-certified-developer-certification-guide
- Anthropic Partner Academy, *Claude Certified Developer – Foundations Prep Course*: https://anthropic-partners.skilljar.com/path/claude-certified-developer-foundations
- Timo Labs, *Claude certification courses*: https://www.timolabs.dev/claude-certification-courses
- Anthropic Academy course catalog: https://anthropic.skilljar.com/
