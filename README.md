# AWS Lambda Power Tuning & Cost Optimization

**Hands-on benchmark case study and proposed automation architecture**

This project explores how AWS Lambda memory configuration affects execution time and estimated invocation cost. It combines reported hands-on benchmark results with a reference design for repeatable testing, reporting and governed configuration changes.

The objective is to select a configuration that meets the workload's latency and reliability requirements at an appropriate cost.

> **More memory does not automatically mean more cost.**
> Lambda allocates CPU in proportion to configured memory. Additional resources can shorten execution enough to offset the higher compute allocation. The outcome depends on the workload.

## Project Scope

| Area | Status |
|---|---|
| Lambda memory/performance comparison | Reported hands-on results summarized below |
| Architecture for API testing and automated tuning | Proposed design |
| GitHub Actions, AWS OIDC and approval gates | Proposed automation capabilities |
| S3 evidence storage and retention | Proposed reporting architecture |
| End-to-end production validation | Not established by the benchmark summary |

The architecture describes how the components can work together. It does not claim that every automation component has been implemented or deployed.

## Architecture

![Proposed Lambda Power Tuning architecture](docs/lambda-power-tuning-architecture.svg)

The design separates application validation, function benchmarking, and pipeline orchestration.

| Component | Function |
|---|---|
| Postman | Defines API requests, assertions and test collections |
| Newman | Executes Postman collections from the command line or pipeline |
| Amazon API Gateway | Receives API requests and invokes the application function |
| AWS Lambda | Executes application logic; memory configuration is the tuning target |
| Amazon DynamoDB | Persists application records accessed by Lambda |
| AWS Step Functions | Orchestrates AWS Lambda Power Tuning executions |
| GitHub Actions | Coordinates tests, tuning, reporting and optional configuration updates |
| AWS IAM with GitHub OIDC | Provides scoped, temporary AWS access for the workflow |
| Amazon S3 | Stores benchmark outputs, API test results and decision evidence |

### Two Complementary Test Paths

**API validation: Newman executes Postman collections against API Gateway, exercising Lambda and DynamoDB. This evaluates correctness and end-to-end behavior.

**Function benchmarking: The Power Tuning state machine invokes Lambda at selected memory configurations to compare execution duration and estimated cost. This measures function behavior, not the full API response path.

Newman can automate repeated or sequential requests. A realistic concurrent load test requires a defined concurrency model and suitable load-generation tooling; collection execution alone does not prove behavior under production traffic.

## Reported Benchmark Results

The following values come from the earlier hands-on results summary. Most durations are approximate; original execution exports and test metadata are not included here.

| Memory | Reported Duration | Observation |
|---:|---:|---|
| 128 MB | ~2,180 ms | Slowest configuration tested |
| 256 MB | 414.38 ms | Lowest estimated invocation cost in the reported run |
| 512 MB | ~220 ms | Lower duration than 256 MB |
| 1,024 MB | ~150 ms | Fastest configuration tested |

Increasing memory from 128 MB to 256 MB reduced the reported duration by approximately 81%.

### Architecture Decision

- **Cost-oriented candidate: 256 MB**, subject to meeting latency and error-rate requirements.
- **Latency-oriented candidate: 1,024 MB**, when the additional performance justifies its execution cost.
- **Intermediate candidate: 512 MB**, if it offers the required balance.

These findings apply to the tested workload. Average duration does not establish P95/P99 behavior, throughput, cold-start performance or production stability. Those require additional measurements.

## Cost Analysis

A useful compute-usage comparison is:

```text
Compute usage (GB-seconds) = configured memory (MB) / 1024 × billed duration (seconds)
```

This is a usage model, not a complete invoice. An estimate must apply the relevant region, processor architecture, pricing rules, request charges and workload volume.

For end-to-end cost analysis, include API Gateway, DynamoDB, Step Functions, S3, CloudWatch and applicable data transfer. Use AWS Pricing Calculator to model the workload. No monthly savings or calculator-derived forecast is claimed here.

## Proposed Automation Workflow

1. Authenticate GitHub Actions to AWS through OIDC and a scoped IAM role.
2. Deploy or select the application resources managed through infrastructure as code.
3. Run API smoke tests through Newman.
4. Execute AWS Lambda Power Tuning with representative inputs and selected memory settings.
5. Collect raw results and generate a cost/performance comparison.
6. Validate candidate settings against API latency, error-rate and workload requirements.
7. Store results and a recommendation summary in S3.
8. Where configured, require human approval before applying a memory change.
9. Update the infrastructure configuration, apply the approved change and rerun validation.
10. Record the decision and retain a rollback path to the previous setting.

If Terraform manages Lambda memory, reflect the approved value in Terraform to avoid a later deployment overwriting an out-of-band change.

## Governance & Security Design

- Use GitHub OIDC federation to obtain temporary AWS credentials without storing long-lived AWS access keys in GitHub secrets.
- Restrict the IAM trust policy to the intended repository, branch or protected environment and validate the expected audience and subject claims.
- Separate benchmark permissions from permissions to change application configuration.
- Use protected environments and approval rules where changes require review.
- Scope S3 access, encryption, retention and lifecycle policies to reporting requirements.
- Remove sensitive payloads, credentials and personal data before publishing evidence.
- Keep benchmark inputs isolated from business transactions: repeated invocations can create writes, messages or other side effects.

OIDC supplies authentication; IAM policies still determine which AWS actions the workflow may perform.

## Evidence & Reporting Design

The paths below are proposed conventions, not links to existing evidence files.

| Artifact | Suggested Location | Purpose |
|---|---|---|
| Raw tuning output | `reports/history/tuning-<run-id>.json` | Preserve measurements and tuning configuration |
| Cost/performance comparison | `reports/history/comparison-<run-id>.md` | Compare candidate settings |
| Newman report | `reports/history/newman-<run-id>.html` | Record API assertions and execution outcomes |
| Decision summary | `reports/history/decision-<run-id>.md` | Explain the recommendation and approval |
| Validation results | `reports/history/validation-<run-id>.json` | Record errors, latency and rollback decision |

Each run should identify the function version, region, runtime, processor architecture, payload, sample count and test conditions. Record whether measurements include initialization and how concurrency was generated.

For a public portfolio, publish sanitized evidence in Git. For enterprise use, a versioned, encrypted S3 bucket can provide central storage with environment prefixes such as dev/, test/ and prod/. Versioning alone does not make evidence immutable; stronger retention controls depend on organizational requirements.

## Well-Architected Considerations

| Pillar | Application to Power Tuning |
|---|---|
| Performance Efficiency | Benchmark resource allocations against latency objectives |
| Cost Optimization | Compare memory and duration, then estimate total workload cost |
| Operational Excellence | Automate repeatable checks and retain decision evidence |
| Reliability | Validate failures, retries, timeouts and tail latency before promotion |
| Security | Apply scoped access, temporary credentials and controlled data handling |
| Sustainability | Avoid unnecessary resource allocation while meeting requirements; emissions are not measured here |
	
## Enterprise Adoption Pattern

The proposed workflow can become a reusable platform capability across teams:

1. Define a common benchmark input and evidence format.
2. Publish a reusable GitHub Actions workflow.
3. Separate accounts and environment-specific roles and report prefixes.
4. Require approvals according to workload criticality.
5. Retest after significant code, dependency or traffic changes.
6. Track regressions over time and validate changes before wider rollout.

Reuse requires workload-specific payloads, permissions, side-effect controls and acceptance criteria. The design is adaptable rather than universally plug-and-play.

## References & Attribution

- [AWS Lambda memory configuration](https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html)
- [AWS Lambda Power Tuning — upstream project](https://github.com/alexcasalboni/aws-lambda-power-tuning)
- [GitHub OIDC authentication to AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Hands-on assignment reference — mdevendr/aws-powertuning](https://github.com/mdevendr/aws-powertuning)

This portfolio adapts the assignment's architectural ideas and credits the upstream tool and reference repository. Retain applicable license and copyright notices when reusing their code.

## Key Takeaway

> Measure the workload, explain the trade-off, and validate the decision.

The next step beyond a benchmark is a repeatable process that connects performance evidence, business requirements and controlled change.

Chris A. Olanrewaju | Cloud Architecture · Platform Engineering · Serverless

[LinkedIn](https://www.linkedin.com/in/otitidachris77a3b114/)