---
title: "Agent Skills vs Tools vs MCP"
author: "mersea"
---

> Understanding the fundamental building blocks of AI Agent Engineering.

## 1. Overview

Agent Skills, Tools and Model Context Protocol (MCP) are complementary concepts in modern AI agent architectures.

| Concept | Main question | Purpose |
|---|---|---|
| Skill | How? | Provide knowledge, instructions and workflows |
| Tool | What can I do? | Execute operations |
| MCP | How do I connect? | Standardize communication with external capabilities |

**Key principle:**

- Skill = Knowledge and procedure
- Tool = Executable capability
- MCP = Communication protocol

## 2. Agent Skills

An Agent Skill encapsulates reusable domain expertise, instructions and workflows.

Example: CVE analysis methodology.

### Example structure

```text
cve-analysis/
├── SKILL.md
├── references/
│   └── severity-guidelines.md
└── scripts/
    └── normalize_report.py
```

### Example SKILL.md

```markdown
---
name: cve-analysis
description: Analyze software vulnerabilities
---

# CVE Analysis Skill

## Workflow

1. Identify affected components.
2. Retrieve CVE information.
3. Evaluate CVSS, KEV and EPSS.
4. Identify affected versions.
5. Find fixed versions.
6. Recommend remediation.

## Output

- CVE ID
- Component
- CVSS
- KEV
- EPSS
- Affected versions
- Fixed versions
- Remediation
```

### Characteristics

- Reusable knowledge.
- Domain-specific instructions.
- Can include reference documents and supporting scripts.
- Does not inherently provide external system access.
- Should be version-controlled and reviewed.

## 3. Tools

A Tool is an executable capability available to an agent.

### Examples

| Tool | Description |
|---|---|
| `search_nvd` | Search NVD |
| `get_epss` | Retrieve EPSS |
| `check_kev` | Check CISA KEV |
| `analyze_maven` | Analyze Maven dependencies |
| `search_gitlab` | Retrieve GitLab information |
| `generate_report` | Generate security reports |

### Example Python Tool

```python
def get_cve_information(cve_id: str) -> dict:
    """Retrieve CVE information."""

    # Implement external API request

    return {
        "cve_id": cve_id,
        "cvss": 9.8,
        "severity": "CRITICAL"
    }
```

### Tool lifecycle

```text
User Request
     |
     v
LLM Reasoning
     |
     v
Tool Selection
     |
     v
Structured Tool Call
     |
     v
Agent Runtime
     |
     v
Tool Execution
     |
     v
Tool Result
     |
     v
LLM Reasoning
     |
     v
Final Response
```

The LLM selects the tool, while the runtime executes it.

## 4. Model Context Protocol (MCP)

MCP is an open protocol that standardizes communication between AI applications and external capability providers.

### Architecture

```text
AI Application / MCP Host
          |
          v
      MCP Client
          |
          v
      MCP Server
          |
     +----+----+
     |    |    |
   Tools Resources Prompts
```

### Main components

| Component | Responsibility |
|---|---|
| Host | AI application |
| Client | MCP communication |
| Server | Exposes capabilities |
| Tools | Executable operations |
| Resources | Contextual information |
| Prompts | Reusable prompt templates |

### Example CVE MCP Server

Tools:
- `search_cve`
- `get_epss`
- `check_kev`

Resources:
- Vulnerability database
- Security policy
- Dependency inventory

Prompts:
- CVE assessment
- Vulnerability triage

Official documentation: https://modelcontextprotocol.io/

## 5. Comparison

| Dimension | Skill | Tool | MCP |
|---|---|---|---|
| Nature | Instructions | Executable code | Protocol |
| Purpose | Guide behavior | Perform operations | Connect systems |
| Typical implementation | SKILL.md | Python/Java/API | JSON-RPC-based protocol |
| Execution | Agent interprets | Runtime executes | Client/server communication |
| Reusability | Across compatible agents | Via integrations | Across compatible clients |
| Example | CVE methodology | NVD API function | NVD MCP server |

## 6. Reference Architecture

Example: CVE Monitor Agent.

```text
                    CVE Monitor Agent
                            |
                    Agent / LLM
                            |
              +-------------+-------------+
              |                           |
           Skills                      Native Tools
              |                           |
       +------+-------+           +-------+-------+
       |              |           |               |
   CVE Analysis   Java Security  Maven Analyzer  Report Generator
       |              |           |               |
       +--------------+-----------+---------------+
                            |
                        MCP Client
                            |
              +-------------+-------------+
              |             |             |
           NVD MCP      GitLab MCP     Nexus IQ MCP
              |             |             |
              +-------------+-------------+
                            |
                    External Systems
```

This is a hybrid architecture. Native tools and MCP integrations can coexist.

## 7. Security Considerations

| Layer | Risks | Recommended controls |
|---|---|---|
| Skill | Prompt injection, malicious instructions | Code review, trusted sources, version control |
| Tool | Excessive privileges, unsafe execution | Least privilege, validation, sandboxing |
| MCP | Untrusted servers, exposed capabilities | Authentication, authorization, allowlisting |
| Agent | Unintended decisions, indirect prompt injection | Guardrails, approval, monitoring |

### Security principles

1. Never trust a Skill as an authorization boundary.
2. Enforce permissions inside the execution layer.
3. Use least privilege for all external integrations.
4. Validate tool inputs and outputs.
5. Protect credentials and secrets.
6. Require approval for sensitive write operations.
7. Maintain audit logs.

**An agent's instructions must never grant it privileges that its runtime or tools do not authorize.**

## 8. Practical Learning Roadmap

### Exercise 1: Create a Skill

- Create `cve-analysis/SKILL.md`.
- Define a CVE analysis workflow.
- Add severity assessment guidelines.
- Test the Skill with different CVEs.

### Exercise 2: Implement Tools

Implement:
- NVD query
- EPSS lookup
- CISA KEV lookup
- Maven dependency analysis
- Security report generation

### Exercise 3: Implement an MCP Server

- Expose NVD functionality through MCP.
- Connect the MCP server to an agent.
- Test tool discovery and invocation.
- Compare native tool integration with MCP integration.

### Exercise 4: Apply Security Controls

- Implement read-only access first.
- Add authorization checks.
- Test malicious inputs.
- Add approval for write operations.
- Audit tool execution.

## 9. Key Takeaways

- Skills describe how an agent should perform a task.
- Tools define what an agent can execute.
- MCP standardizes how capabilities are exposed and accessed.
- These concepts are complementary.
- Security must be enforced independently of LLM instructions.

## 10. References

- [Agent Skills](https://agentskills.io/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)

---

*AI Agent Engineering — Learning Notes*

*Topic 02: Agent Skills vs Tools vs MCP*
