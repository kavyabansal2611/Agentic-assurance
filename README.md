
### Don't trust the agent. Verify the evidence.

**ProofGate** is an independent security assurance platform designed to evaluate, verify, and monitor the security-related decisions and actions of autonomous AI agents.

As AI agents become increasingly capable of discovering vulnerabilities, modifying application code, changing infrastructure, and executing operations, trusting their outputs without independent verification becomes a security risk.

ProofGate aims to introduce an independent assurance layer between AI-generated decisions and their acceptance or execution.

Instead of blindly trusting an agent's findings or proposed modifications, ProofGate evaluates them against security policies, technical evidence, authorization boundaries, and actual execution outcomes.

---

## The Problem

Autonomous AI agents can perform increasingly complex security and development tasks. However, their outputs are not necessarily correct, secure, or authorized.

Some important questions arise:

- Is a reported vulnerability actually exploitable?
- Does an AI-generated code change resolve the original vulnerability?
- Does the proposed fix introduce new security issues?
- Is an infrastructure modification safe and authorized?
- Does an AI agent have permission to perform a particular action?
- Does the actual execution match what was approved?
- Is the proposed vulnerability actually real?
- Are there proper security checks and architectural checks? 

ProofGate aims to address these problems through independent, evidence-driven security assurance.

---

## Core Architecture

ProofGate consists of five interconnected assurance workflows.

### 1. Vulnerability Report Assurance

**Objective:** Verify whether vulnerabilities reported by AI agents are genuine and reproducible.

Workflow:
**Part1:**

1. Ingest vulnerability reports from AI agents.
2. Normalize findings into a standardized format.
3. Verify target authorization and scope.
4. Independently discover and verify reported endpoints.

**Part2:**

5. Validate vulnerabilities through static and dynamic testing in sandboxed or isolated environment
6. Collect evidence.
7. Evaluate vulnerability validity and demonstrated impact.
8. Generate a finding verdict.

**Possible verdicts:** Confirmed, Rejected, Inconclusive, Duplicate.

### 2. Code Change Assurance

**Objective:** Verify whether AI-generated code modifications resolve security issues without introducing new vulnerabilities.

Workflow:

Part1:

1. Ingest proposed code changes and Git diffs.
2. Identify modified files, functions, and dependencies.
3. Perform static code and security analysis.
4. Evaluate the security impact of modifications.

Part2:

5. Apply the proposed patch in an isolated environment.
6. Test whether the original vulnerability is resolved