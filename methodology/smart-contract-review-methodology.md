# Smart Contract Security Review Methodology

## 1. Introduction

This document describes a structured methodology for reviewing the security of Solidity-based smart contracts.

The methodology focuses on identifying implementation weaknesses, evaluating security assumptions, analyzing contract behavior, and documenting findings supported by reproducible evidence.

The objective is to provide a consistent assessment process that considers both individual contract functions and the broader protocol architecture.

The methodology emphasizes accuracy, technical transparency, and evidence-based classification rather than relying exclusively on automated tool output or theoretical vulnerability patterns.

## 2. Assessment Objectives

The primary objectives are:

- Identify potentially unsafe smart contract behavior.
- Examine authorization and access-control boundaries.
- Evaluate financial calculations and accounting consistency.
- Review external contract interactions.
- Analyze state transitions and execution paths.
- Identify potential arithmetic and data-handling weaknesses.
- Evaluate upgradeability and storage compatibility.
- Assess protocol-specific security assumptions.
- Validate potential findings through controlled testing.
- Produce clear and technically reproducible assessment reports.

## 3. Scope Definition

Before beginning an assessment, the review scope should be explicitly established.

Relevant scope information includes:

- Contract names and addresses.
- Source-code availability.
- Solidity compiler version.
- Relevant dependencies and libraries.
- Proxy and implementation architecture.
- Network and deployment environment.
- Functions and protocol components under review.
- Excluded components and known limitations.

The assessment should distinguish between verified source code, reconstructed source code, deployed bytecode, and externally supplied technical documentation.

Any uncertainty about the reviewed implementation should be documented.

## 4. Protocol Architecture Analysis

Understanding the protocol architecture is an essential first step.

The reviewer should identify:

- Core contracts and their responsibilities.
- Relationships between contracts.
- External dependencies.
- Token and asset flows.
- Administrative and governance components.
- Oracle integrations.
- Upgrade mechanisms.
- Important state variables.
- Critical financial operations.

A contract dependency map can help identify security boundaries and execution paths that require additional investigation.

## 5. Threat Modeling

Threat modeling establishes the assumptions used during the security assessment.

Relevant questions include:

- Which functions are publicly accessible?
- Which operations require authorization?
- What actions can ordinary users perform?
- Which actors have privileged permissions?
- Can external contracts influence execution?
- Which assets or protocol states require protection?
- What assumptions exist about external data sources?
- What conditions could affect protocol availability?

Threat scenarios should be based on the actual implementation and realistic actor capabilities.

The assessment should distinguish between an attacker-controlled input, an externally influenced condition, and an assumption that has not yet been verified.

## 6. Source Code and Static Analysis

Static analysis examines source code and relevant program structures without requiring normal transaction execution.

The review should consider:

### 6.1 Arithmetic and Integer Handling

- Addition and multiplication boundaries.
- Subtraction and underflow conditions.
- Integer division and precision loss.
- Unsafe type conversions.
- Financial calculations involving multiple decimal systems.

### 6.2 Access Control

- Function visibility.
- Role-based authorization.
- Ownership management.
- Privileged configuration changes.
- Administrative recovery mechanisms.

### 6.3 State Management

- State-variable consistency.
- Storage layout.
- Initialization behavior.
- State transitions.
- Invariants associated with financial operations.

### 6.4 External Interactions

- External contract calls.
- Token transfer behavior.
- Return-data validation.
- Reentrancy considerations.
- Failure propagation.

### 6.5 Protocol-Specific Logic

- Oracle-dependent calculations.
- Collateral and debt accounting.
- Liquidation conditions.
- Vault share calculations.
- Governance execution.

Automated static analysis should support manual investigation rather than replace it.

## 7. Data Flow and Execution Analysis

Important values should be traced through their relevant execution paths.

The review may examine:

- User-controlled inputs.
- Function parameters.
- Internal calculations.
- Storage reads and writes.
- External call arguments.
- Returned values.
- Financial state transitions.

Particular attention should be given to values that influence balances, prices, collateral, debt, permissions, and asset transfers.

The analysis should establish whether a suspicious value can reach a security-sensitive operation and under what conditions.

## 8. Dynamic Testing and Controlled Validation

Potential findings should be evaluated through controlled testing whenever appropriate.

Testing may include:

- Unit tests.
- Boundary-value tests.
- State-transition tests.
- Integration tests.
- Invariant testing.
- Fuzz testing.
- Fork-based execution tests.
- Reproducibility checks.

Tests should document the initial state, relevant inputs, expected behavior, observed behavior, and execution environment.

A test failure alone does not necessarily demonstrate a security vulnerability. The cause and security implications must be investigated.

Testing should be performed only in authorized environments and should not expose unrelated users or production assets to risk.

## 9. Financial and Accounting Analysis

Financial logic requires particular attention because seemingly small implementation errors may affect asset balances and protocol solvency.

Relevant assessment areas include:

- Token balance accounting.
- Deposit and withdrawal calculations.
- Fee calculations.
- Reward distribution.
- Exchange-rate calculations.
- Collateral valuation.
- Debt tracking.
- Liquidation accounting.
- Share-to-asset conversion.

The reviewer should examine whether the implemented calculations preserve the protocol's intended accounting invariants.

Where applicable, mathematical assumptions should be documented and tested against relevant boundary conditions.

## 10. Evidence Collection

Every potential finding should be supported by relevant technical evidence.

Evidence may include:

- Source-code references.
- Relevant function definitions.
- Execution traces.
- Test results.
- State comparisons.
- Compiler information.
- Contract configuration.
- Reproducible test cases.
- Relevant transaction or deployment context.

Evidence should be sufficient for another reviewer to understand the observation and independently evaluate the conclusion.

Unsupported assumptions should be explicitly identified rather than presented as established facts.

## 11. Finding Classification

Findings should be classified according to the strength of available evidence.

### 11.1 Observation

A code pattern or implementation behavior deserves attention but has no established security impact.

### 11.2 Candidate Finding

A potential vulnerability has been identified, but important assumptions or execution conditions remain unverified.

### 11.3 Validated Finding

The relevant behavior has been reproduced under documented conditions, and its security implications have been established.

### 11.4 Confirmed Security Impact

A reproducible issue has demonstrated a meaningful violation of a security property, financial invariant, or expected protocol behavior.

The classification should reflect actual evidence rather than the apparent seriousness of a code pattern.

## 12. Severity Assessment

Severity should be evaluated using the demonstrated impact and realistic conditions required for the issue to occur.

Relevant considerations include:

- Potential financial loss.
- Unauthorized access or control.
- Protocol availability.
- Integrity of persistent state.
- Scope of affected functionality.
- Required attacker permissions.
- Execution complexity.
- External dependencies.
- Practical reproducibility.

A theoretical possibility should not automatically receive a high severity classification.

Severity assessments should include a concise explanation of both impact and exploitability assumptions.

## 13. Reporting Structure

Each security finding should use a consistent structure.

Recommended report sections:

1. Finding Title
2. Severity
3. Status
4. Affected Contract
5. Affected Function
6. Description
7. Technical Analysis
8. Preconditions
9. Evidence
10. Impact
11. Recommended Remediation
12. Validation Status
13. Limitations

Reports should clearly distinguish verified facts from assumptions and unresolved questions.

## 14. Remediation and Retesting

Recommendations should address the underlying security weakness rather than only its visible symptoms.

The remediation review should consider:

- Correctness of the proposed change.
- Preservation of intended functionality.
- Compatibility with existing state.
- Effects on dependent contracts.
- Regression risks.
- Relevant edge cases.
- Reproducibility of the original finding.

After remediation, the affected behavior should be tested again.

A finding should not be considered resolved solely because source code has changed. The relevant security property must be re-evaluated.

## 15. Assessment Limitations

Every security assessment has limitations.

Potential limitations include:

- Incomplete source code.
- Unsupported EVM instructions or execution behavior.
- Missing deployment configuration.
- Inaccessible external dependencies.
- Incomplete transaction history.
- Symbolic execution limitations.
- Incomplete test coverage.
- Unverified economic assumptions.
- Differences between local testing and deployed environments.

These limitations should be documented because they influence the confidence and completeness of the assessment.

The absence of detected findings does not independently establish that a contract is free from vulnerabilities.

## 16. Quality Assurance

Before finalizing a report, the reviewer should verify:

- The affected code and execution path are correctly identified.
- The issue is not based on an incorrect assumption.
- Relevant preconditions are documented.
- Evidence supports the stated impact.
- The finding classification is appropriate.
- Recommendations address the underlying cause.
- Limitations are disclosed.
- Results can be independently reviewed.

A second review is valuable for findings involving complex financial calculations, cross-contract behavior, or uncertain execution assumptions.

## 17. Ethical and Operational Considerations

Security research should be conducted responsibly.

Assessment activities should:

- Respect the authorization and scope of the engagement.
- Avoid unauthorized access or modification of third-party systems.
- Use controlled environments for potentially disruptive testing.
- Protect confidential source code and assessment data.
- Avoid exposing sensitive information in public reports.
- Follow applicable disclosure requirements.
- Communicate uncertainty accurately.

The methodology is intended to support defensive security research and responsible vulnerability assessment.

## 18. Conclusion

A reliable smart contract security review requires more than identifying suspicious code patterns.

It requires understanding protocol architecture, modeling realistic threats, analyzing execution paths, evaluating financial invariants, validating potential findings, and documenting reproducible evidence.

This methodology establishes a consistent framework for conducting structured Solidity security assessments while maintaining clear distinctions between observations, candidate findings, and confirmed security impacts.

The quality of an assessment should be measured by the accuracy, reproducibility, and practical relevance of its findings rather than by the number of reported issues.

---

**Document Category:** Security Assessment Methodology

**Primary Focus:** Solidity Smart Contract Security

**Assessment Principles:** Evidence-Based Analysis, Reproducibility, Technical Transparency, and Responsible Research
