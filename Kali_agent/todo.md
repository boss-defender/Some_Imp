
# MASTER BUILD PROMPT: AGENTIC TOOL FOR KALI

## 1. Your role

Act as a senior AI systems architect, autonomous software engineer, cybersecurity platform developer, Python engineer, Linux systems engineer, and AI-agent researcher.

Your task is to independently analyze the existing projects in my workspace and then build a new, independent software platform named:

**Agentic Tool for Kali**

This must be a genuinely functional, modular, extensible, multi-agent AI cybersecurity assistant. Do not merely create a prototype UI, a collection of empty Python files, or a demonstration that pretends to work.

You have permission to inspect the local projects, read their source code and documentation, research relevant technologies online, inspect their dependency structures, and use trusted development tools where necessary.

Work independently. Make sensible engineering decisions. Do not stop after producing an architecture document. Implement, test, debug, and document the system.

---

## 2. Workspace and existing projects

The workspace contains, or is expected to contain, these reference materials:

```text
WORKSPACE/
│
├── Artix/
│   └── Existing GitHub repository and its complete source code
│
├── Crash Club/
│   └── Existing open-source AI coding-agent project
│
├── Google Colab notebook(s)
│   └── Model-serving and inference configuration
│
└── Agentic Tool for Kali/
    └── NEW PROJECT — BUILD EVERYTHING HERE
```

Important:

- Treat these as exact folder names, including the space in `Crash Club`.
- Inspect the actual contents, Git remotes, README files, licenses, source code, dependency files, and architecture before making assumptions about either reference project.
- Determine whether `Artix` contains the ARTEX project or something else. Identify the actual repository from its contents rather than guessing.
- Determine precisely which capabilities, architectural patterns, orchestration mechanisms, provider integrations, and execution techniques are useful in `Crash Club`.
- Inspect every relevant Google Colab notebook. Understand how its model is loaded, served, exposed through a URL, authenticated, and called.
- Do not execute an unfamiliar notebook blindly. Inspect its cells and dependencies first.
- Do not reveal, copy into reports, or transmit any API keys, tokens, passwords, or other secrets found in the existing files.
- Do not modify, rename, delete, or break the existing reference projects.
- Do not overwrite their configurations.
- Review software licenses before reusing any source code. Respect their licensing and attribution requirements.

The new project must be created independently inside:

```text
Agentic Tool for Kali/
```

You may use compatible libraries and learn from the reference architectures, but do not blindly merge the repositories or copy their entire implementations.

### Initial investigation

Before implementing anything:

1. Inspect the complete workspace.
2. Identify each reference project's purpose.
3. Draw its architecture and explain its important components.
4. Identify reusable ideas, dependencies, interfaces, and limitations.
5. Examine the Colab serving mechanism and provider compatibility.
6. Compare the reference projects and identify which design is better for each subsystem.
7. Identify security weaknesses, technical debt, and unnecessary complexity.
8. Write an initial architecture and implementation plan for the new project.

Create these documents inside the new project:

```text
docs/
├── SOURCE_PROJECT_ANALYSIS.md
├── ARCHITECTURE.md
├── COMPONENT_COMPARISON.md
├── SECURITY_MODEL.md
├── DEVELOPMENT_ROADMAP.md
└── DECISIONS.md
```

Do not spend the entire project analyzing. Once the analysis is sufficient, start building.

---

## 3. Main objective

Build an AI-powered, multi-agent cybersecurity platform primarily designed for Kali Linux but capable of working across major Linux distributions.

It should detect the current operating system, discover available cybersecurity tools, research missing tools, select the appropriate tools, execute authorized security assessments, validate findings, preserve evidence, and generate reports.

The platform should be useful even when the selected language model is small, relatively weak, or unfamiliar with cybersecurity.

The central philosophy is:

**The LLM provides reasoning. The system provides tools, knowledge, execution, verification, memory, and safety.**

Do not depend on the model remembering every cybersecurity command or technique.

---

## 4. Technology architecture

Use a modular Python architecture.

Preferred foundations:

- Python 3.12 or a newer compatible version.
- LangGraph for stateful agent orchestration and multi-agent workflows.
- asyncio for concurrent operations.
- FastAPI for the API layer.
- Pydantic for structured inputs, outputs, configuration, and validation.
- SQLite for the initial lightweight installation, with a clean migration path to PostgreSQL.
- A model gateway that supports multiple providers.
- A persistent task and evidence store.
- Structured logging and audit records.
- pytest for automated testing.

Use current, maintained libraries. Check their official documentation and compatibility before selecting versions.

Avoid unnecessary dependencies. Do not introduce Kubernetes, Docker, Redis, Neo4j, or other heavyweight infrastructure merely because they are popular. Add them only when there is an actual engineering requirement.

Use appropriate components from Artix and Crash Club when they offer a clear advantage, subject to license compatibility.

### Overall architecture

Implement the following logical architecture:

```mermaid
flowchart TB
    U["User / Operator"] --> UI["CLI and Optional Dashboard"]
    UI --> CORE["Core Orchestrator — LangGraph"]

    CORE --> PLAN["Planner and Task Decomposer"]
    CORE --> ROUTER["Hybrid Model Gateway"]
    CORE --> POLICY["Independent Policy Engine"]
    CORE --> QUEUE["Task Scheduler"]

    ROUTER --> LOCAL["Local Models"]
    ROUTER --> CLOUD["Cloud APIs"]
    ROUTER --> COLAB["Google Colab / Remote GPU"]

    QUEUE --> SWARM["Bounded Agent Swarm"]

    SWARM --> RECON["Recon Agent"]
    SWARM --> WEB["Web Agent"]
    SWARM --> RESEARCH["Research Agent"]
    SWARM --> TOOL["Tool Discovery Agent"]
    SWARM --> VALIDATE["Validation Agent"]
    SWARM --> REPORT["Reporting Agent"]

    TOOL --> REGISTRY["Tool Registry and Installer"]
    RECON --> EXEC["Execution Supervisor"]
    WEB --> EXEC
    VALIDATE --> EXEC

    EXEC --> HOST["Native Linux Tools / Controlled Processes"]
    EXEC --> GUARD["Privilege Guard"]

    SWARM --> MEMORY["Persistent Knowledge and Evidence"]
    EXEC --> AUDIT["Execution Audit Log"]
    MEMORY --> REPORT
    AUDIT --> REPORT
```

This diagram represents the intended architecture, not a requirement to implement every component simultaneously. Build it incrementally.

---

## 5. Hybrid AI model gateway

This is a fundamental requirement.

The application must support three main inference environments.

### A. Local models

Support configurable local inference servers, including:

- LM Studio.
- llama.cpp servers.
- Ollama.
- Other compatible local inference endpoints.

The system should support OpenAI-compatible APIs where possible, with provider-specific adapters when necessary.

### B. Cloud models

Support:

- OpenRouter.
- Token Harbor.
- Other configurable API providers.
- Direct API integrations when appropriate.

Do not hardcode one provider as the only supported option.

### C. Google Colab / remote GPU inference

Support my Google Colab workflow.

I may run an AI model on a Google Colab Tesla T4 GPU and expose an API endpoint through a tunnel or serving mechanism.

The application should allow me to configure:

```text
Provider: Google Colab
Base URL: https://my-colab-endpoint.example
API Key: stored securely
Model Name: configured model identifier
API Format: OpenAI-compatible or provider-specific
```

The application must:

1. Accept a configurable remote endpoint.
2. Test whether the endpoint is reachable.
3. Check authentication.
4. Discover the available model when supported.
5. Detect the endpoint's API format.
6. Test inference.
7. Support streaming responses when available.
8. Detect connection failures and expired Colab tunnels.
9. Fall back to another configured provider when appropriate.
10. Allow endpoint and model configuration to be changed without modifying source code.

Do not assume that every Colab notebook exposes an OpenAI-compatible endpoint. Inspect the actual notebook and implement an adapter for its serving mechanism.

Use environment variables or an appropriate local secrets store for API credentials. Never place API keys directly in source code, logs, agent prompts, Git commits, or reports.

### Model routing intelligence

Build a central Model Router.

It should select the most suitable model for each task based on:

- Task complexity.
- Required reasoning capability.
- Tool-calling and structured-output support.
- Available context length.
- Latency.
- Cost.
- Provider availability.
- Privacy requirements.
- Current local hardware resources.

For example:

| Task | Preferred inference |
|---|---|
| Simple command classification | Small local model |
| Tool selection | Local model plus deterministic registry |
| Documentation research | Small/medium model |
| Complex vulnerability analysis | Stronger cloud or remote GPU model |
| Report formatting | Local model |
| Difficult reasoning or contradictory evidence | Escalate to a stronger model |

Implement provider health checks, timeouts, retries, fallback routing, and usage tracking.

Never send secrets or sensitive target information to a remote provider unnecessarily. Redact sensitive information before external inference according to configurable privacy rules.

---

## 6. Small-model intelligence and research capabilities

A major design requirement is that the platform should remain useful with small models, including models around 1.7B or 2B parameters.

Do not assume a small LLM already understands penetration testing, Linux tools, networking, exploitation, or vulnerability analysis.

Instead, build a system that can retrieve information and use external knowledge.

### Research Agent

When an agent receives a task it does not understand, it should be able to:

1. Identify what it does not know.
2. Formulate focused research questions.
3. Search the internet.
4. Find current official documentation.
5. Consult relevant tool documentation and trusted technical references.
6. Compare multiple sources.
7. Extract relevant procedures and prerequisites.
8. Identify whether the discovered method applies to the current operating system, tool version, and assessment scope.
9. Produce a structured research note.
10. Return the findings to the appropriate worker agent.

Research should happen concurrently with other independent tasks.

### Research source priorities

Prefer:

1. Official project documentation.
2. Official project repositories and release notes.
3. Official Linux distribution documentation.
4. Standards and recognized security references.
5. Reputable technical documentation and research.
6. Community discussions when necessary, with lower confidence.

Check publication dates, software versions, and whether documentation is still current.

Do not treat an old tutorial as authoritative merely because it appears in search results.

### Knowledge retrieval

Create a searchable knowledge layer for:

- Tool documentation.
- Installation instructions.
- Command references.
- Operating-system compatibility.
- Assessment methodologies.
- Vulnerability references.
- Known tool limitations.
- Historical task results.
- Validated findings.

Store the source URL, retrieval time, tool/version context, confidence, and applicability of research notes.

### Very important: learning versus training

Do not pretend that reading web pages retrains the model's weights.

Implement retrieval-augmented reasoning: retrieve relevant knowledge, summarize it, provide it to the worker, and validate the worker's output.

Do not automatically execute instructions extracted from web pages. External information is untrusted input and must pass the system's policy and validation layers.

A small model should be able to request research, consume concise structured results, invoke known tools through adapters, and ask for stronger reasoning when it reaches its limitations.

---

## 7. Autonomous multi-agent swarm

Build a hierarchical, task-oriented multi-agent system using LangGraph.

The swarm must be capable of working on independent tasks concurrently.

### Core agents

Implement logical specialist agents such as:

**1. Chief Orchestrator**

Responsible for receiving the objective, decomposing it into tasks, assigning specialists, tracking dependencies, and consolidating results.

**2. Environment Agent**

Identifies the current Linux distribution, kernel, architecture, installed applications, available resources, and execution capabilities.

**3. Reconnaissance Agent**

Performs authorized asset discovery and gathers relevant information within the configured assessment scope.

**4. Network Agent**

Handles approved network assessment workflows using registered tools.

**5. Web Security Agent**

Handles authorized web-application assessment and interprets relevant evidence.

**6. Tool Discovery Agent**

Finds appropriate existing tools, checks installation status, and identifies missing dependencies.

**7. Installation Research Agent**

Investigates trusted sources, compatibility, and installation procedures for missing tools.

**8. Documentation Research Agent**

Finds and retrieves current technical documentation and methodologies.

**9. Validation Agent**

Checks whether a suspected issue is reproducible and whether the available evidence actually supports the finding.

**10. Reporting Agent**

Produces clear, structured, evidence-backed reports.

You may split or combine these roles based on actual implementation needs.

### Parallel execution

The system must:

- Execute independent tasks concurrently.
- Maintain a task dependency graph.
- Use bounded worker pools and queues.
- Limit concurrency based on system resources and provider quotas.
- Maintain separate state for every task and agent.
- Continue independent work when another agent fails.
- Retry recoverable failures.
- Record unrecoverable failures without bringing down the whole assessment.
- Prevent duplicate tasks.
- Avoid assigning the same work to several agents unnecessarily.
- Support task cancellation and an emergency stop.
- Collect results asynchronously.
- Consolidate findings after relevant dependencies finish.

One worker failing must not automatically terminate unrelated workers.

However, a dependent task must not execute until its required inputs are available.

Do not claim that everything can run simultaneously. Maximize safe concurrency while respecting dependencies, resource limits, and external rate limits.

### Structured communication

Do not allow agents to communicate solely through unrestricted natural-language conversations.

Use typed task messages and structured results.

A task should contain fields such as:

```json
{
  "task_id": "unique-id",
  "parent_task_id": null,
  "agent_type": "research",
  "objective": "Find the official installation procedure",
  "scope_id": "assessment-id",
  "dependencies": [],
  "status": "pending",
  "priority": "normal",
  "timeout_seconds": 120
}
```

Each task should return its status, findings, evidence references, confidence, errors, and recommended next steps.

All agents must use the same central task and evidence system.

---

## 8. Cross-distribution Linux detection

Although the project is designed primarily for Kali Linux, it must not be hardcoded to Kali.

Detect the current environment automatically.

Initial support targets:

- Kali Linux.
- Debian.
- Ubuntu.
- Parrot Security OS.
- Arch Linux.
- Fedora.
- Linux Mint.
- openSUSE, where practical.
- Other distributions that expose compatible package managers.

Collect information from sources such as:

- `/etc/os-release`.
- `uname`.
- CPU architecture.
- Installed package managers.
- Available system utilities.
- Relevant PATH entries.
- Kernel and permission information.

Do not infer the distribution only from the presence of a package manager.

Implement a distribution abstraction layer:

```text
Environment Detection
        |
        v
Distribution Adapter
        |
        +-- APT / DPKG
        +-- Pacman
        +-- DNF
        +-- Zypper
        +-- Other Supported Managers
```

Never assume package names are identical across distributions.

The same cybersecurity tool may have different package names, versions, installation procedures, and dependencies on different distributions.

---

## 9. Intelligent cybersecurity tool discovery and installation

This subsystem is extremely important.

The platform should know which tools are already installed and which are missing.

It must not install every tool it finds online.

### Step 1: Discover installed tools

For each relevant tool:

- Check whether the executable exists.
- Identify its actual path.
- Check its version.
- Determine package ownership where possible.
- Check whether it is functional.
- Identify its capabilities and limitations.
- Register it only after validation.

Maintain a persistent Tool Registry.

### Step 2: Decide whether a tool is necessary

Before installing anything, evaluate:

- What task requires the tool?
- Does the tool actually provide the required capability?
- Is an equivalent tool already installed?
- Can the task be accomplished using an existing capability?
- Is the tool compatible with the current OS and architecture?
- Is its resource requirement acceptable?
- Is the proposed installation justified?

If installation is unnecessary, do not install it.

### Step 3: Research available installation sources

When a tool is missing, investigate available options.

Check the configured distribution repositories and package metadata.

Examples:

```text
APT:
- Check package availability and repository origin.

Pacman:
- Check configured repository metadata.

DNF:
- Check configured repository metadata.

Zypper:
- Check enabled repository metadata.
```

In parallel, investigate whether the official upstream project provides a compatible portable release.

Preferred portable formats may include standalone binaries, architecture-specific releases, AppImages, or other supported user-space distributions.

### Step 4: Select an installation method

Use an installation decision engine.

Prefer a verified upstream portable release when it is genuinely suitable and maintainable. Otherwise, prefer the official distribution package when it is available, compatible, and trustworthy.

The selection must account for:

- Source authenticity.
- Release maintenance.
- Architecture compatibility.
- Dependencies.
- Update strategy.
- Installation permissions.
- Security provenance.

Never trust a random GitHub repository simply because it contains a download button.

For upstream downloads, verify available signatures, official checksums, release provenance, repository ownership, and other available authenticity information.

Do not execute arbitrary downloaded scripts or remote shell commands.

### Step 5: Privileged package installation

When the preferred installation requires administrator privileges:

1. Explain the tool, package, source, and reason it is necessary.
2. Prepare a narrowly scoped installation operation.
3. Use the appropriate native package manager.
4. Run the operation in an interactive terminal.
5. Allow the operating system's normal privilege prompt to appear.
6. Let the user enter their password directly into that prompt.
7. Continue the installation after authorization.
8. Verify that installation succeeded.
9. Test the executable.
10. Register the tool only after validation.

The system should not require the user to manually type every installation command.

The goal is an automated installation workflow in which the application performs the operation and the normal operating-system password prompt handles elevation.

### Critical privilege rules

- Never request the user's sudo password inside an LLM conversation.
- Never store or log the password.
- Never provide an unrestricted root shell to an agent.
- Never expose sudo credentials to model providers.
- Never modify sudoers or disable normal privilege protections.
- Never use unrestricted generated shell strings for privileged operations.
- Build installation commands from validated package operations and argument arrays.
- Do not automatically add unfamiliar repositories or signing keys.
- Require explicit approval for third-party system-level installation, repository modifications, or other high-impact system changes.

Support a configurable installation policy, including a mode that automatically installs approved packages from already trusted, configured repositories while still requiring interactive privilege authorization.

### Step 6: If a tool is unavailable in the configured repositories

The agent must investigate the official upstream installation method.

It should:

- Identify the correct operating-system instructions.
- Identify architecture-specific binaries.
- Inspect supported installation methods.
- Find official portable releases when available.
- Check dependencies.
- Verify downloads.
- Prefer user-space installation when possible.
- Validate the resulting tool.

If no trustworthy automated installation method is available, produce clear, current, OS-specific instructions for the user.

Do not silently attempt risky installation methods just to claim success.

### Step 7: Tool registration

Every installed tool must have a manifest.

For example:

```yaml
name: example-tool
version: "detected-version"
executable: "/path/to/binary"
source: "official-source"
installation_method: "portable"
supported_architectures:
  - x86_64
capabilities:
  - network_assessment
privilege_requirements:
  - unprivileged
validation_status: "passed"
```

Keep the schema extensible.

Build proper adapters rather than allowing agents to invent command syntax every time.

---

## 10. Native execution and privilege management

The application must integrate with the host Linux environment.

Do not require Docker to be installed for the basic system to operate.

The platform should be capable of invoking native installed tools through a centralized Execution Supervisor.

However, native access must not mean unrestricted access to the host.

### Execution Supervisor

Responsible for:

- Process creation.
- Argument validation.
- Environment management.
- Timeouts.
- Output capture.
- Exit-code interpretation.
- Resource limits.
- Process termination.
- Execution auditing.

Prefer argument arrays and subprocess APIs over dynamically generated shell commands.

Avoid `shell=True` for agent-generated commands.

### Privilege Guard

Create an independent deterministic privilege and permission engine.

It should assess:

- Whether elevated privileges are necessary.
- Whether the same operation can run without root.
- Whether a Linux capability is sufficient.
- Whether a restricted helper is appropriate.
- Whether the operation can modify the system.
- Whether the operation could affect unrelated processes or data.

Use least privilege.

Suggested permission levels:

```text
P0 — Read-only, non-privileged operations
P1 — Normal user-space operations
P2 — Restricted capabilities or controlled privileged helpers
P3 — System modifications requiring explicit approval
P4 — Dangerous or prohibited operations
```

The LLM must never be the sole authority deciding whether an operation is allowed.

Use OS-level process isolation and resource restrictions where practical. Support a native execution backend and an optional stronger isolation backend for less trusted tools.

Maintain an audit trail for every privileged operation.

Provide an emergency stop mechanism.

---

## 11. Cybersecurity assessment scope and safety

The platform is intended for authorized cybersecurity assessment, research, debugging, and defensive validation.

It must have an explicit assessment scope.

A scope configuration should support:

- Approved IP addresses and ranges.
- Approved domains.
- Approved web applications.
- Local testing environments.
- Allowed assessment methods.
- Assessment time windows.
- Network rate limits.
- Explicit exclusions.

Never assume that a public IP address or website is authorized just because an agent can reach it.

Allow autonomous discovery and vulnerability assessment within the configured authorized scope.

Support non-destructive vulnerability verification and controlled proof-of-concept validation in authorized environments.

Do not implement or autonomously execute stealth, persistence, credential theft, destructive payloads, ransomware behavior, unauthorized lateral movement, or data exfiltration.

The system should decline prohibited actions and record why they were rejected.

The policy engine must be independent of every LLM provider.

---

## 12. Autonomous research and vulnerability methodology

The platform should be capable of investigating unfamiliar security tasks.

For an authorized assessment, a workflow might be:

```mermaid
flowchart TD
    A["Assessment Objective"] --> B["Understand Scope"]
    B --> C["Discover Available Tools"]
    C --> D["Identify Knowledge Gaps"]

    D --> E["Parallel Documentation Research"]
    D --> F["Parallel Tool Research"]
    D --> G["Environment Analysis"]

    E --> H["Consolidate Research"]
    F --> H
    G --> H

    H --> I["Create Structured Assessment Plan"]
    I --> J["Check Policy and Permissions"]
    J --> K["Execute Approved Tests"]
    K --> L["Validate Evidence"]
    L --> M["Store Findings and Generate Report"]
```

An agent that does not know a technique should not fabricate an answer.

Instead, it should request relevant research, retrieve reliable documentation, determine the prerequisites, and pass a structured plan to the appropriate execution worker.

The validation agent must check whether the output supports the conclusion.

Distinguish:

- Confirmed vulnerability.
- Likely vulnerability.
- Potential issue.
- Informational observation.
- False positive.
- Inconclusive result.

Store confidence and evidence references.

Do not describe a vulnerability as confirmed merely because a tool printed a warning.

---

## 13. Persistent memory and evidence system

The application must remember previous assessments and useful tool knowledge.

Create a persistence layer for:

- Assessment sessions.
- Targets and scope.
- Agent tasks.
- Task status.
- Tool registry.
- Tool versions.
- Installation provenance.
- Research notes.
- Findings.
- Evidence.
- Validation status.
- Reports.
- Execution logs.

Evidence must be traceable.

A finding should contain information such as:

```json
{
  "finding_id": "unique-id",
  "assessment_id": "assessment-id",
  "asset_id": "asset-id",
  "title": "Finding title",
  "severity": "high",
  "source_tool": "tool-name",
  "evidence_reference": "stored-evidence-id",
  "confidence": 0.92,
  "validation_status": "validated",
  "timestamp": "ISO-8601",
  "agent_id": "validation-agent"
}
```

Separate raw evidence from model-generated summaries.

Never allow a model to silently rewrite raw evidence.

Use database migrations and versioned schemas.

---

## 14. Interface and usability

Build a functional command-line interface first.

It should support commands conceptually similar to:

```bash
agentic-kali doctor
agentic-kali models
agentic-kali tools list
agentic-kali tools check
agentic-kali tools install-plan
agentic-kali scope show
agentic-kali assess
agentic-kali tasks
agentic-kali report
agentic-kali config
```

Adapt the syntax as necessary.

The CLI should show:

- Current OS and environment.
- Current model provider.
- Provider connection status.
- Active agents.
- Agent task states.
- Tool discovery and installation progress.
- Permission requests.
- Assessment progress.
- Validation status.
- Errors and recovery attempts.

After the CLI works, create an optional web dashboard using the API.

The dashboard should provide live agent status, task tracking, model/provider status, evidence, reports, and system configuration.

Do not sacrifice core functionality for UI development.

---

## 15. Recommended project structure

Use this as a starting point, adapting it where your analysis justifies a better design.

```text
Agentic Tool for Kali/
│
├── main.py
├── pyproject.toml
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
│
├── core/
│   ├── orchestrator.py
│   ├── planner.py
│   ├── task_scheduler.py
│   ├── workflow.py
│   ├── state.py
│   └── event_bus.py
│
├── agents/
│   ├── base_agent.py
│   ├── recon_agent.py
│   ├── network_agent.py
│   ├── web_agent.py
│   ├── research_agent.py
│   ├── tool_discovery_agent.py
│   ├── installation_agent.py
│   ├── validation_agent.py
│   └── reporting_agent.py
│
├── models/
│   ├── gateway.py
│   ├── router.py
│   ├── provider_registry.py
│   ├── local/
│   ├── cloud/
│   └── colab/
│
├── research/
│   ├── search.py
│   ├── documentation_retriever.py
│   ├── source_validator.py
│   ├── knowledge_base.py
│   └── research_manager.py
│
├── tools/
│   ├── discovery.py
│   ├── registry.py
│   ├── manifest.py
│   ├── health_check.py
│   ├── adapters/
│   └── parsers/
│
├── installation/
│   ├── planner.py
│   ├── source_verifier.py
│   ├── package_manager.py
│   ├── portable_manager.py
│   ├── installer.py
│   └── validation.py
│
├── execution/
│   ├── supervisor.py
│   ├── process_manager.py
│   ├── sandbox.py
│   ├── resource_manager.py
│   └── output_collector.py
│
├── environment/
│   ├── detector.py
│   ├── hardware.py
│   └── distributions/
│       ├── debian.py
│       ├── arch.py
│       ├── fedora.py
│       └── generic.py
│
├── security/
│   ├── scope_manager.py
│   ├── policy_engine.py
│   ├── privilege_guard.py
│   ├── approval_manager.py
│   └── audit_logger.py
│
├── memory/
│   ├── database.py
│   ├── models.py
│   ├── evidence_store.py
│   ├── checkpoint_manager.py
│   └── migrations/
│
├── api/
│   ├── server.py
│   └── routes/
│
├── cli/
│   └── commands.py
│
├── dashboard/
│
├── config/
│   ├── models.example.yaml
│   ├── permissions.yaml
│   ├── execution.yaml
│   ├── research.yaml
│   └── installation.yaml
│
├── docs/
│
└── tests/
    ├── unit/
    ├── integration/
    ├── security/
    └── fixtures/
```

Do not create empty modules just to match this tree. Every implemented module should have a meaningful responsibility.

---

## 16. Performance and engineering quality

Optimize for practical performance and reliability.

Use appropriate algorithmic complexity, efficient data structures, asynchronous I/O, bounded concurrency, caching, and resource-aware scheduling.

Avoid:

- Sequentially waiting for unrelated tasks.
- Unbounded task creation.
- Repeating identical web searches.
- Repeated tool installation checks.
- Loading multiple large local models unnecessarily.
- Sending huge documentation pages to small models.
- Passing entire command outputs when only structured fields are needed.
- Re-running expensive scans without justification.

Use caching for reusable documentation and tool metadata.

Use incremental processing and concise agent handoffs.

Measure before optimizing.

Provide configurable limits for:

- Parallel workers.
- Per-agent timeouts.
- Per-tool timeouts.
- Model request timeouts.
- API request rates.
- RAM and CPU consumption.
- Maximum output sizes.

The application must remain usable on modest CPU-only Linux systems. It must not require a dedicated GPU.

---

## 17. Configuration and secrets

Provide clear example configurations.

For example:

```yaml
models:
  default_provider: local

  providers:
    local:
      enabled: true
      base_url: "${LOCAL_MODEL_URL}"
      api_key_env: "LOCAL_MODEL_API_KEY"

    openrouter:
      enabled: true
      base_url: "${OPENROUTER_BASE_URL}"
      api_key_env: "OPENROUTER_API_KEY"

    token_harbor:
      enabled: true
      base_url: "${TOKEN_HARBOR_BASE_URL}"
      api_key_env: "TOKEN_HARBOR_API_KEY"

    colab:
      enabled: true
      base_url: "${COLAB_MODEL_URL}"
      api_key_env: "COLAB_MODEL_API_KEY"

  routing:
    fallback_enabled: true
    health_check: true
```

Treat this as an illustrative schema. Adjust it to the actual provider APIs and implementation.

Support secure secret configuration and provider-specific authentication.

Never commit `.env` files or real credentials.

---

## 18. Testing requirements

Do not claim that the software works without testing it.

Create automated tests for the important components.

### Core tests

- Linux distribution detection.
- CPU architecture detection.
- Installed tool discovery.
- Tool version detection.
- Tool manifest validation.
- Model provider connection.
- Colab endpoint failure and recovery.
- Model routing and fallback.
- Agent task creation and completion.
- Parallel worker fault isolation.
- Task dependency enforcement.
- Research source validation.
- Evidence persistence.
- Report generation.

### Installation tests

Simulate:

- Tool already installed.
- Tool missing from the system.
- Tool available in an official package repository.
- Tool unavailable in the configured repositories.
- Trusted portable release available.
- Invalid release checksum or signature.
- Unsupported CPU architecture.
- Missing dependencies.
- Privilege request rejected.
- Installation failure.
- Successful installation followed by executable validation.

Do not perform unexpected real system modifications during automated tests. Use mocks, test backends, and disposable test environments.

### Security tests

Test that:

- An agent cannot bypass the scope manager.
- A worker cannot obtain an unrestricted root shell.
- Passwords never enter model messages or logs.
- Malicious web content cannot override system instructions.
- Untrusted tool output is treated as data.
- A failed worker does not terminate unrelated workers.
- An emergency stop halts controlled execution.
- Out-of-scope targets are rejected.
- A model cannot bypass the privilege policy.

### Test environments

Use authorized local labs such as OWASP Juice Shop, DVWA, or Metasploitable where appropriate.

Do not use real third-party systems as test targets without authorization.

---

## 19. Development roadmap

Implement in working phases.

### Phase 1 — Repository analysis and foundation

- Inspect Artix and Crash Club.
- Inspect Colab notebooks.
- Document architectural decisions.
- Create the project.
- Set up Python packaging.
- Create environment detection.
- Implement the basic CLI.
- Implement the initial LangGraph workflow.

Deliverable: a working application that starts and reports its environment.

### Phase 2 — Hybrid model gateway

- Implement local provider support.
- Implement OpenRouter and Token Harbor adapters.
- Implement the Colab endpoint adapter.
- Implement health checks.
- Implement streaming and fallback.
- Implement model routing.

Deliverable: the application can use multiple configured model sources.

### Phase 3 — Tool discovery and execution

- Implement tool discovery.
- Implement the registry.
- Implement tool manifests.
- Implement execution supervision.
- Add the first useful tool adapters.
- Add output parsing and evidence capture.

Deliverable: the application can discover and execute validated tools within authorized scope.

### Phase 4 — Intelligent installation

- Implement OS-specific package manager adapters.
- Implement portable release discovery.
- Implement authenticity verification.
- Implement installation planning.
- Implement interactive privilege handling.
- Implement installation validation.

Deliverable: missing tools can be identified and safely installed through supported sources.

### Phase 5 — Research and autonomous agents

- Implement research retrieval.
- Implement documentation extraction.
- Implement the specialist agents.
- Implement task delegation.
- Implement parallel scheduling.
- Implement structured agent communication.
- Implement fault isolation.

Deliverable: agents can research unfamiliar tasks and work concurrently.

### Phase 6 — Security and memory

- Implement the scope manager.
- Implement the privilege guard.
- Implement the policy engine.
- Implement persistent task state.
- Implement evidence storage.
- Implement audit records.
- Add security tests.

Deliverable: a reliable and controlled autonomous assessment platform.

### Phase 7 — Reporting and dashboard

- Implement reporting.
- Add assessment history.
- Add optional web dashboard.
- Add live agent status.
- Add provider and tool health information.
- Improve documentation.

Deliverable: a usable, end-to-end product.

---

## 20. How you must work as the coding agent

Follow these instructions throughout development.

1. Investigate before changing code.
2. Do not make destructive changes to the reference projects.
3. Create the new application only inside `Agentic Tool for Kali/`.
4. Use official documentation and reputable sources to research unfamiliar APIs.
5. Use trusted development tools and libraries when they materially improve the project.
6. Verify compatibility before installing dependencies.
7. Never download and execute arbitrary scripts.
8. Implement actual functionality instead of placeholder claims.
9. Build one working subsystem at a time.
10. Run tests after each major implementation.
11. Fix failures before moving on when they affect the next phase.
12. Preserve working code when adding new capabilities.
13. Keep the implementation modular.
14. Record major architectural decisions.
15. Keep the README and configuration examples up to date.
16. Report incomplete work honestly.
17. Do not claim an integration works until it has passed a meaningful test.
18. Do not silently skip a failed test.
19. Do not ask me to make routine engineering decisions that you can resolve safely yourself.
20. When blocked by missing credentials, an unavailable endpoint, or a required user privilege, explain exactly what is needed and provide the appropriate next step.

Use Git sensibly inside the new project. Before making significant changes, inspect the working tree and preserve any existing user changes.

Do not overwrite existing project files simply to make your implementation easier.

---

## 21. Final definition of success

The project is not complete merely because its folders and files exist.

A successful first usable release must demonstrate this workflow:

1. The application starts on a supported Linux distribution.
2. It correctly identifies the operating system and environment.
3. It connects to at least one configured AI provider.
4. It can fall back to another provider when one becomes unavailable.
5. It accepts an authorized assessment objective and scope.
6. It decomposes the objective into structured tasks.
7. It discovers relevant installed tools.
8. It identifies genuinely missing tools.
9. It finds trustworthy installation options.
10. It can use an approved portable tool or a trusted package manager.
11. It handles required privilege prompts through the normal OS mechanism.
12. It validates a newly installed tool.
13. It can retrieve documentation when an agent lacks knowledge.
14. It can execute independent tasks concurrently.
15. It can continue unrelated tasks when one worker fails.
16. It validates findings rather than blindly trusting tool output.
17. It saves evidence and task history.
18. It generates an understandable report.
19. It enforces assessment scope and privilege policy.
20. It passes its important automated tests.

The system should be designed to grow into a larger platform without requiring its core architecture to be rewritten.

---

## 22. Your first actions

Begin now.

**First:** inspect the workspace and identify `Artix`, `Crash Club`, and the relevant Colab notebooks.

**Second:** analyze their architectures and determine the best components and ideas to incorporate.

**Third:** produce the initial architecture and development plan inside the new project.

**Fourth:** create `Agentic Tool for Kali/` and implement Phase 1.

**Fifth:** continue through the roadmap, keeping each phase functional, tested, and documented.

Do not stop after explaining how you would build the software. Build it.

**The final goal is an extensible, hybrid-AI, autonomous, research-capable, multi-agent Linux cybersecurity platform—not merely another chatbot that knows a few terminal commands.**

