# Deep Review

Deep adversarial code review using four parallel agents with opposing mindsets.

## Overview

Adversarial code review with four parallel agents:

- **Advocate** - Defends design choices, finds the "why"
- **Skeptic** - Tries to break the code, finds bugs
- **Architect** - Evaluates direction, finds debt and coupling
- **Security** - Finds vulnerabilities, auth gaps, injection vectors

Agents run in parallel with opposing mindsets.
Their disagreement surfaces issues; their agreement signals confidence.

**Note:** Spawns 4 parallel agents - use for complex or high-stakes reviews.

## Why Use This

Single-reviewer blind spots miss issues.
This skill spawns four agents that create productive tension:

- **Advocate** - Defends design choices, finds the "why", understands trust boundaries
- **Skeptic** - Tries to break the code, finds bugs, spots code smells that indicate bugs
- **Architect** - Evaluates direction, assesses system-wide impact, identifies structural smells
- **Security** - Finds vulnerabilities, auth gaps, injection vectors, trust boundary violations

Their disagreement surfaces issues.
Their agreement signals confidence.

**Note**: This spawns 4 parallel agents - use for complex or high-stakes reviews, not trivial changes.

## Agent Capabilities

### Advocate (Defense)

Represents the author's perspective with evidence:

- **Trust boundary defense** - Explains why internal code correctly trusts guarantees rather than over-validating
- **Context derivation** - Infers intent from observable code patterns (comments, naming, surrounding architecture)
- **False-positive smell defense** - Recognizes intentional patterns that others may incorrectly flag
- **Testing assessment** - Evaluates when thin unit test coverage is appropriate (e.g., integration tests exist elsewhere)
- **Trade-off explanation** - Articulates what was optimized for and what was sacrificed

### Skeptic (Attack)

Tries to break the code with specific scenarios:

- **Code smells that indicate bugs** - Over-checking, redundant validation, dead defensive code, check-then-ignore
- **Call stack analysis** - Looks UP to callers (what guarantees do they provide?) and DOWN to callees (what do they assume?)
- **Testing scrutiny** - Identifies disconnected tests, wrong scenarios tested, claimed-vs-verified gaps
- **Trust boundary violations** - Missing validation at entry points, or over-validation deep in trusted paths
- **Edge case exploration** - Null, empty, boundary values, stale data, error paths, concurrency

### Architect (Direction)

Evaluates the big picture and trajectory:

- **System-wide impact** - What else uses this code path? What's the blast radius if assumptions are wrong?
- **Scope vs correctness** - Identifies tension between scoped fixes and architectural fixes
- **Structural smells** - God objects, feature envy, shotgun surgery, leaky abstractions
- **API/contract smells** - Signature/guarantee mismatch, inconsistent error handling, stringly-typed data
- **Complexity smells** - Unjustified complexity, premature abstraction, config creep
- **Pattern observation** - Notes legacy or confusing patterns without necessarily demanding changes

### Security (Vulnerabilities)

Finds security issues with high confidence:

- **Auth/AuthZ gaps** - Missing authorization, bypass paths, privilege escalation
- **Input→sink flows** - Traces user input to shell commands, file I/O, DB queries, prompt construction
- **Trust boundary crossings** - User→API, API→Agent, Agent→Tools
- **Secrets exposure** - Credentials in logs/URLs/plaintext, certificate validation bypasses
- **AI-specific threats** - Prompt injection, excessive agency, output to dangerous sinks
- **Dependency changes** - Flags new packages in csproj/package.json

## Usage

```
/deep-review                    # Review uncommitted local changes
/deep-review <PR-ID>            # Review a pull request
/deep-review <commit>           # Review a specific commit
/deep-review <file1> <file2>    # Review specific files
```

The review perspectives are also direct-invokable Copilot agents: `DeepReviewAdvocate`, `DeepReviewSkeptic`, `DeepReviewArchitect`, and `SecurityReview`.
Use `/deep-review` when you want the orchestrated four-agent synthesis. Invoke an individual review agent when you only need one perspective.

## How It Works

```
Phase 1: GATHER CONTEXT
    Orchestrator collects changes and writes context to a unique temp file

Phase 2: PARALLEL ANALYSIS
    Four agents spawn simultaneously, each reading the same context file

Phase 3: SYNTHESIS
    Orchestrator reconciles findings into final review
    Context file deleted (always, even on failure)
```

**Key design points:**

- Agents don't inherit conversation history - they start fresh and only see the context file
- Context file is written to a unique temp path outside the repository, such as `$(mktemp "${TMPDIR:-/tmp}/deep-review-context.XXXXXX.yaml")`
- The orchestrator invokes the named DeepReview/SecurityReview custom agents directly
- Advocate, Skeptic, and Architect instructions live in `agents/*.agent.md` so they can also be invoked directly
- Large changes (>50KB) should be split into multiple reviews
- Agents may find pre-existing bugs in surrounding code - include them, they're valuable
- Context file is always deleted after review (may contain sensitive code)

## Output Format

Findings show each agent's perspective:

```markdown
- <issue>
  - **Priority**: High
  - **Advocate**: <defense>
  - **Skeptic**: <concern>
  - **Architect**: <assessment>
  - **Security**: <finding>
```

The synthesizer may adapt formatting based on review complexity.

## Priority Scale

All agents use the same scale:

- **Critical** - Must fix now: corruption, crash, security in normal usage
- **High** - Should fix before merge: bug exists, specific conditions
- **Medium** - Fix soon: correct but fragile, maintenance risk
- **Low** - Nice to have: minor improvement, not urgent

## Conflict Resolution

When agents disagree, the orchestrator applies these rules:

- **Evidence beats assertion** - whoever cites `file:line` wins over "probably"
- **Skeptic owns correctness** - if they show a reproducible bug path, it's a bug
- **Architect owns direction** - they win on architectural concerns
- **Unresolved** - marked as "Disputed" for user to decide

## File Structure

```
deep-review-skill/
├── SKILL.md              # Main workflow and orchestration
├── README.md             # This file
└── agents/
    ├── DeepReviewAdvocate.agent.md    # Defense mindset
    ├── DeepReviewSkeptic.agent.md     # Attack mindset
    ├── DeepReviewArchitect.agent.md   # Direction mindset
    ├── SecurityReview.agent.md        # Security mindset
    └── security-knowledge/
        └── owasp-llm-top10.md         # OWASP LLM Top 10 reference
```

Key files:
- [SKILL.md](SKILL.md) - Main workflow and orchestration
- [DeepReviewAdvocate.agent.md](agents/DeepReviewAdvocate.agent.md) - Defense perspective instructions
- [DeepReviewSkeptic.agent.md](agents/DeepReviewSkeptic.agent.md) - Attack perspective instructions
- [DeepReviewArchitect.agent.md](agents/DeepReviewArchitect.agent.md) - Direction perspective instructions
- [SecurityReview.agent.md](agents/SecurityReview.agent.md) - Security perspective instructions
