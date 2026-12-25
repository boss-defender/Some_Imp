My recommendation: Build your own agent on top of an existing framework
For your project, I would choose a hybrid approach: existing agent runtime + custom AI orchestration + custom Kali integration layer.

I would NOT build everything from scratch, and I would NOT simply fork ARTEX and modify it.

Here's why.

You aren't just building a chatbot that can execute terminal commands. You're building an autonomous, multi-agent cybersecurity platform with:
- Dynamic Kali tool discovery.
- Automatic installation of missing tools.
- Tool compatibility and dependency management.
- Intelligent privilege and sudo assessment.
- Parallel agent execution (swarm).
- Shared memory and evidence.
- Autonomous planning and task delegation.
- Validation and reporting.
That's a substantial engineering project. Rebuilding basic agent infrastructure would waste time that should go into the parts that make your system special.
1. First, understand the three options
Approach	What it means	My verdict
Use ARTEX directly	Modify an existing cybersecurity agent	Too restrictive as your foundation
Use an agent framework	Build your own platform using an existing runtime	Best choice
Build everything from scratch	Implement orchestration, memory, tools, agents, etc. yourself	Unnecessary initially
One clarification: Google Colab is not an agent framework. It is a hosted Jupyter Notebook environment that provides computing resources. You can prototype Python code in it, but it isn't the foundation I'd choose for a persistent Kali-based agent. 

Google Research+1

2. Which framework should you use?
These are the options I'd seriously consider.
1. LangGraph
My first choice

aws.amazon.com


Official documentation: LangGraph

Why I recommend it:
- Build custom multi-agent workflows.
- Run specialized agents with shared state.
- Control exactly which agent can execute which task.
- Persist execution state and recover from failures.
- Add human approval checkpoints.
- Mix deterministic code with AI reasoning.
LangGraph is a low-level orchestration runtime, which is particularly suitable when you want fine-grained control instead of accepting somebody else's agent architecture. 

Docs by LangChain+1

2. CrewAI
medium.com


Official website: CrewAI · Documentation
- Convenient role-based agents.
- Task delegation.
- Multi-agent crews and workflows.
- Faster initial prototyping.
Good if you want to get a prototype working quickly.

3. AutoGen
venturebeat.com


Official documentation: AutoGen
- Multi-agent conversations.
- Specialized agent collaboration.
- Extensible execution environments.
Worth investigating, but I'd choose LangGraph for your first implementation.

My choice: LangGraph + custom Python tool adapters.

You get a mature orchestration engine while retaining control over the actual cybersecurity system.
3. Your most important component: the Kali Tool Manager
This is where I'd invest serious engineering effort.

I would build a separate subsystem called KaliToolManager.

It would have four responsibilities:

A. Discover

Scan the system for installed tools, versions, executable paths and supported capabilities.

B. Research

If a requested tool is missing:
1. Search Kali's official package repositories first.
2. Check the project's official GitHub repository.
3. Check releases, signatures, checksums and maintainership.
4. Check dependencies and compatibility.
5. Assess whether a portable or user-space installation is available.
C. Install

Use an installation policy:
Installation method	Preference
Existing executable	First
User-space portable binary	Preferred
Python virtual environment	Preferred when suitable
Official Kali APT package	Preferred system installation
Official GitHub release	After provenance verification
Building from source	Only when necessary
Kali itself provides metapackages and official package management for organizing tool collections. Don't reinvent its package manager. 

Kali Linux Documentation+1

D. Register

After installation, test the tool and add its capabilities to the framework's registry.

One important rule: never automatically execute an arbitrary GitHub installation script just because an AI agent found it. A repository being public does not make its contents trustworthy.

New tools should initially run in a restricted environment and undergo validation before becoming available to agents.
4. Your intelligent SUDO decision engine
I particularly like this requirement in your design.

But I'd implement it differently from simply asking an LLM whether sudo is safe.

The LLM can assess the requirement; a separate deterministic policy engine must enforce the decision.
Privilege assessment workflow
Agent requests an operation
Privilege analyzer
- Does the operation actually require root?
- Is a user-space alternative available?
- What files and devices will it access?
- Could it modify system configuration?
- Does it affect the network or other users?

Unprivileged

Execute with dedicated user permissions.


Elevated privilege

Check policy and request approval.



Audited execution


For example:
- Reading a local file: normally no root.
- Installing a system package: requires elevated privileges.
- Capturing packets from a restricted interface: may require specific capabilities.
- Modifying system networking: requires additional privileges.
Never give the LLM unrestricted root access. Even if it concludes that root is necessary, the policy engine should independently decide whether that exact operation is permitted.
5. How I'd implement your swarm architecture
I wouldn't make every agent an independent AI model. That wastes memory and increases coordination overhead.

Instead, use a hierarchical swarm.
Chief Orchestrator

Understands objectives, controls task assignment and monitors progress.

Recon Agent

Authorized asset discovery


Web Agent

Web application assessment


Network Agent

Network security assessment


Research Agent

CVE and documentation research


Validation Agent

Finding verification


Reporting Agent

Evidence and reports



Shared task queue + knowledge database

Agents exchange structured findings rather than endlessly chatting.


How parallel execution works
Suppose three independent investigation tasks are available.
- Agent A investigates network assets.
- Agent B examines web application configuration.
- Agent C researches relevant vulnerability information.
They work concurrently and send their findings to the shared database.

The orchestrator then decides what to investigate next.

However, parallelism isn't always faster. Agents competing for the same network interface, CPU, memory or target can slow each other down. Use task dependencies, concurrency limits and resource locks.
6. Recommended project architecture
I'd organize the code like this:
Kali-AI/
│
├── core/
│   ├── orchestrator.py
│   ├── planner.py
│   ├── task_scheduler.py
│   └── state_manager.py
│
├── agents/
│   ├── recon.py
│   ├── network.py
│   ├── web.py
│   ├── research.py
│   ├── validator.py
│   └── reporter.py
│
├── tools/
│   ├── discovery.py
│   ├── registry.py
│   ├── adapters/
│   └── output_parser.py
│
├── installation/
│   ├── source_verifier.py
│   ├── dependency_manager.py
│   └── installer.py
│
├── security/
│   ├── permission_analyzer.py
│   ├── policy_engine.py
│   ├── execution_guard.py
│   └── audit_logger.py
│
├── memory/
│   ├── knowledge_graph.py
│   ├── evidence_store.py
│   └── history.py
│
├── dashboard/
│
├── tests/
│
├── config/
│
└── main.py


7. What about your PC?
Your Ryzen 7 7700, 16 GB RAM and integrated graphics are enough to develop this architecture.

I'd recommend:
- One shared model connection.
- Six logical agents initially.
- Async execution for independent tasks.
- SQLite initially, PostgreSQL when the project grows.
- Cloud LLM inference if local CPU inference becomes a bottleneck.
You don't need six simultaneously loaded models to have six agents.
8. My actual development roadmap
1. Phase 1 — Build the foundation
   
   LangGraph, LLM integration, task state, basic orchestrator.
   Start here
2. Phase 2 — Native Kali integration
   
   Tool discovery, registry, adapters, execution engine and output parsing.
3. Phase 3 — Intelligent installation
   
   Source verification, dependency resolution, portable installations and installation approval.
4. Phase 4 — Swarm intelligence
   
   Specialized agents, parallel scheduling, shared memory and coordination.
5. Phase 5 — Security governance
   
   Privilege analysis, policy enforcement, audit logs, execution isolation and emergency stop.
6. Phase 6 — Full platform
   
   Dashboard, reporting, performance optimization and extensive lab testing.

Final verdict
Build your own. Don't build everything from scratch.
Layer	My choice
Agent orchestration	LangGraph
Agent logic	Custom
Swarm coordination	Custom
Kali tool integration	Custom
Installation manager	Custom
Privilege engine	Custom
Memory	Custom
LLM	Model-agnostic
Execution	Native Kali with controlled permissions
The framework should be yours; the infrastructure should be reused.


