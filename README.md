# MacKinzy | Applied AI & Intelligent Automation

**Turning complex problems into practical, AI-enabled solutions.**

I specialize in applied AI, intelligent automation, agent orchestration, and AI-assisted software development. My approach combines technical problem-solving, strategic planning, and hands-on experimentation to develop practical solutions for real-world challenges.

With a professional background in construction supply, I bring an operational perspective to AI implementation, focusing on accessibility, reliability, efficiency, and meaningful business value.

My projects explore everything from small business automation and local AI deployment to multi-agent development environments and intelligent software interfaces.

**Google AI Professional Certificate | Northeast Wisconsin**

## Core capabilities

| Capability | How I apply it |
| --- | --- |
| Applied AI integration and business enablement | Translate business needs into workflows staff can understand, review, and run. |
| Intelligent automation and operational analysis | Turn recurring records into structured outputs and surface exceptions for action. |
| Multi-agent orchestration, delegation, and context management | Define task boundaries, give agents relevant context, and coordinate handoffs and review. |
| Local LLM deployment, evaluation, and hybrid AI workflows | Evaluate local inference and choose where models, deterministic rules, and human review fit. |
| AI-assisted software development, architecture, and testing | Design workflows, direct implementation, and verify behavior against clear acceptance criteria. |
| Responsible AI, human oversight, and data privacy | Use synthetic data for demonstrations and build approval and escalation into the workflow. |

## Featured showcase · Small Business AI Enablement

Five prototypes help small businesses turn routine work into decisions staff can verify. I set the scope, selected the workflows, and approved the use of synthetic data. Codex implemented and verified the prototypes.

**5 working prototypes · 55 unit and integration tests · 19 browser tests**

The test totals cover the [wider private application build](showcases/small-business-ai-enablement/README.md#evidence-and-project-roles), including a sixth demonstration outside this showcase. The results use fictional data.

[**Explore the complete five-demo showcase**](showcases/small-business-ai-enablement/README.md)

![Business reporting application showing weekly sales, late-order rates, and source-linked findings from fictional data](showcases/small-business-ai-enablement/media/business-reporting.png)

| Demonstration | What it does |
| --- | --- |
| [Business Reporting](showcases/small-business-ai-enablement/case-studies/business-reporting.md) | Transform operational data into actionable management reports. |
| [Invoice Reconciliation](showcases/small-business-ai-enablement/case-studies/invoice-reconciliation.md) | Identify billing discrepancies, overbilling, and potential duplicate invoices. |
| [Inventory Analysis](showcases/small-business-ai-enablement/case-studies/inventory-analysis.md) | Identify shortages, excess inventory, and purchasing opportunities. |
| [Document Processing](showcases/small-business-ai-enablement/case-studies/document-processing.md) | Convert recurring business documents into structured, reviewable records. |
| [Customer Inquiry Assistant](showcases/small-business-ai-enablement/case-studies/customer-inquiries.md) | Streamline routine customer responses and escalate sensitive inquiries using controlled, rules-based automation. |

## Additional projects

### Windows AI Desktop Companion

An animated Windows interface for exploring speech input and playback, local model responses through Ollama, and desktop interactions. The clip shows the companion pointing at a supplied practice target.

[Read the voice interfaces case study](case-studies/voice-interfaces.md)

![The animated companion walks to a Save button and points at it](media/companion-walk-and-point.gif)

### Multi-Agent Development Workflows

An OpenClaw workflow for assigning scoped tasks across assistants, passing context between workspaces, and reassigning stalled work. I defined the work and acceptance criteria, directed the handoff, and reviewed the results.

[Read the agent workflows case study](case-studies/agent-workflows.md)

### AI-Assisted Game Development

Godot prototypes explore connected encounters, inventory, and persistent game state. I set the shop and encounter rules and directed integration priorities. The clip shows a purchase staying sold out after the game reloads the save in a fresh process.

[Read the game development case study](case-studies/game-development.md)

![A merchant offer stays sold out after the player saves and reloads the game](media/godot-merchant-gameplay.gif)

### Local LLM Deployment & Evaluation

Local inference work with Ollama and LM Studio examines response latency, generation rate, and memory use alongside task validation. The case study documents the evaluation environment, measurement approach, and collaborator contributions.

[Read the local inference case study](case-studies/local-inference.md)

### Skybreak | Intelligent Home Display

An Android household hub with an offline chore board, photo playback, scheduled display sleep, and natural-language dashboard customization. I own the project and direct its household-use priorities. The screenshot shows the customization interface with a sample request.

[Read the Skybreak case study](case-studies/skybreak.md)

![Skybreak's dashboard customization panel with a sample meal-planner request](media/skybreak-codex-customization.png)

## My approach to AI development

1. **Problem definition.** Identify who does the work, where it slows down, and what a successful result looks like.
2. **Solution architecture.** Choose tools, data flows, and review points that fit the task and the people using them.
3. **Directed implementation.** Give AI development tools and collaborators clear requirements, examples, and acceptance criteria.
4. **Agent coordination.** Assign bounded work, pass along relevant context, and review handoffs before combining results.
5. **Functional validation.** Test ordinary cases and failure paths against expected outputs and supporting evidence.
6. **Responsible deployment.** Set data boundaries, document manual fallbacks, and keep consequential decisions with a person.
7. **Continuous improvement.** Use review findings and feedback to improve the workflow, tests, and instructions.

I use AI-assisted development tools, local language models, and collaborative workflows while retaining responsibility for scope, tradeoffs, and acceptance decisions.

## Technical ecosystem

| Tools | Where they fit |
| --- | --- |
| Codex and OpenClaw | AI-assisted implementation, scoped delegation, and development handoffs. |
| Ollama, LM Studio, and Qwen | Local model serving, inference evaluation, and a recorded inventory review draft. |
| Python | Offline demonstrations, synthetic fixtures, and automated verification. |
| Godot and Android | Game systems, persistent state, and household display interfaces. |
| Git and GitHub | Version control, change review, automated checks, and publication of portfolio evidence. |

## Technical demonstrations and evidence

Run the offline demonstrations from the repository root with Python 3.10 or later.

```sh
python demos/run.py all --verify
python -m unittest discover -s tests -v
```

The demonstrations use the Python standard library and [synthetic input data](configs/scenarios.json). See the [offline demo guide](demos/README.md), [architecture diagrams](architecture.md), [security and sharing notes](SECURITY.md), and [business showcase evidence](showcases/small-business-ai-enablement/README.md#evidence-and-project-roles).

**Evidence labels.** Source reviewed refers to inspected code or configuration. Recorded validation refers to a result documented by the original project. Showcase verified refers to an offline demo or test run in this repository. Detailed case studies identify any remaining evidence gaps.

## Professional interests

Small business AI adoption, intelligent automation, agent architecture, local and hybrid AI systems, AI-assisted software engineering, and responsible AI implementation.

**Building solutions that make AI useful, accessible, and practical.**
