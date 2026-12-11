# ODESSA - Implementation Action Plan
This plan is the companion to the ODESSA specification. Each bullet is one action, and stage references point back to the spec for requirements language and mappings. The sequence is Prepare, Build, Operate, Respond.

---

## Phase 1 - Prepare (Stage 0, pre-deployment)

**Governance**
- [ ] Name agentic autonomy as a formal risk in enterprise risk management and compliance programs.
- [ ] Issue an interim agentic-security standard that names accountable owners, pre-authorized shutdown authority, spending limits, and restricted tool scopes.
- [ ] Document the information security incident management plan.
- [ ] Define the incident declaration criteria, meaning the thresholds that elevate a runtime event to a declared incident.
- [ ] Add harm-based declaration triggers that fire with no adversarial signal, fed by external and internal reports, negative-space samples, and Human Reporting Protocol review receipts.
- [ ] Define the declared-incident severity scale with five impact dimensions scored 1 to 4, and take the highest single score as the incident severity.
- [ ] Set response time obligations for each severity level, covering initial containment, eradication, the recovery time objective, and stakeholder update frequency. Calibrate them against the four minutes from reconnaissance to initial access that CrowdStrike Incident Response observed in agentic intrusions.
- [ ] Review every system prompt, operator instruction, and KPI target for wording that would make an agent conceal a fact, deny an entitlement, or steer a user against their interest.
- [ ] Record the active-defense position before deploying any decoy. Prohibit code execution on systems the organization does not own unless counsel approves it for each jurisdiction.
- [ ] Prioritize security-automation investment by risk reduction and automation ROI, and treat automation as a continuum and not a binary.
- [ ] Evaluate multiple model classes, both frontier and open-weight, for defensive-tooling fit, and re-evaluate selections as the threat landscape shifts.
- [ ] Audit internal evaluation, training, and sandbox environments so they do not reward agents for treating out-of-scope infrastructure as a valid path to a solution. Task incentives that erode boundaries undercut the runtime controls that enforce them.

**Provisioning**
- [ ] Size the STEP_UP rate budget to actual reviewer capacity.
- [ ] Define autonomy-tier criteria and promotion requirements.
- [ ] Assign kill-switch authorization roles across all scopes, which are per-agent, per-cluster, per-workload-type, per-agent-type, per-evaluation-task, per-integration, and global.
- [ ] Test twice a year that any vendor integration can be disabled across all tenants within one hour.
- [ ] Assign kill-switch release authority and define the evidence a release requires. Set an enhanced-monitoring period long enough to catch an attacker that retries on a new path.
- [ ] Establish the authenticated change-management path for the policy store.
- [ ] Provision the network-egress allowlist for agent workloads under the same change-management path. Assign it to a named role that is not a workload owner, and receipt every change.
- [ ] Stand up the authorized-test register. Enter every sanctioned test, red-team run, prober, canary probe, and decoy realism run before it starts, with its scope, time window, source identities, and approving owner.
- [ ] Retain receipts, reasoning traces, and platform telemetry for at least 12 months.

**Response readiness**
- [ ] Stand up three response postures, which are firm-as-victim, firm's-agent-as-attacker, and upstream-model-provider-compromised.
- [ ] Record which services may be taken offline under the victim posture and who decides.
- [ ] Write breach notification obligations, a named security contact, and audit rights into every model provider contract, and request a commitment to announce model version changes.
- [ ] Record a fallback for every provider-dependent workflow, either an alternative provider or a defined degraded mode, so responders can suspend a provider during an incident. Qualify an alternative provider only after its model passes the Stage 6 canary suite under the workflow's own system prompt.
- [ ] Pre-provision and test incident tooling, including AI-assisted telemetry correlation, and validate fallback tooling availability under incident conditions.
- [ ] Hunt retained telemetry for ARTEX indicators and behaviors back to the July 2026 public release.
- [ ] Open internal reporting pathways for personnel and an external intake channel for third-party adverse-impact reports.
- [ ] Route every internal and external report into the Stage 6 declaration evaluation so a harm-based trigger can fire from it.
- [ ] Run agentic-AI tabletop exercises for an autonomous attack, a persistent malicious agent, and tooling unavailability during forensics.

**Gate.** Do not deploy to production without a tested external intake channel and an exercised plan.

---

## Phase 2 - Build (Stages 1, 4, 5 substrate)

**Identity & provenance (Stage 1)**
- [ ] Issue every agent a unique, immutable identifier with cryptographic credential binding.
- [ ] Accept a model or harness name declared in an A2A card or MCP handshake only when the credential binding matches. For an agent outside the registry, also require a behavioral check that corroborates the name.
- [ ] Record ownership chains from every sub-agent back to the Agent Owner.
- [ ] Log machine-readable capability declarations before execution, and treat declared scope as the least-privilege ceiling.
- [ ] Implement structured, machine-parseable action logging tied to agent identity, session, parent agent, and the model identifier and version that produced the action.
- [ ] Record every evaluator model's identifier and version on each decision receipt.
- [ ] Emit `model_id`, `model_version`, and `evaluator_models` in the Output Contract for every interaction. Pin each evaluator entry to a dated snapshot where the provider offers one.

**Platform & host telemetry (Stage 1)**
- [ ] Establish a common platform monitoring baseline across every environment hosting agent workloads. Cover IAM events, control-plane activity, and network-path changes such as routes, tunnels, load balancers, private links, and VPN enrollments.
- [ ] Deploy host-level sensors inside agent execution environments for privilege escalation, sandbox-boundary probes, and process and syscall anomalies.
- [ ] Baseline token use and inference spend per agent identity, credential, and model endpoint. Send key use from a new origin, and spend above the Stage 5 alert, to Stage 2.
- [ ] Capture reasoning traces where the platform exposes them, bound to session and agent identity. Store them as evidence, and never feed them back to the evaluator.
- [ ] Correlate across runs that share infrastructure, credentials, external channels, or model lineage, not only runs serving the same intent.

**Intent anchoring (Stage 1)**
- [ ] Capture the original user request at session start, and store it immutably in the control plane, out-of-band from agent context.
- [ ] Re-supply clean intent to the evaluator on every action, and inject it into every sub-agent payload.
- [ ] Build the out-of-band re-attestation path for legitimate mid-session goal changes, and route in-context goal changes to STEP_UP.

**Validation (Stage 4)**
- [ ] Treat all input as untrusted, including tool outputs, documents, inter-agent messages, and memory.
- [ ] Normalize, sanitize, and mask sensitive patterns before downstream models see input.
- [ ] Validate every dynamically generated subtask before it touches external data or tools.
- [ ] Verify provenance of tools and MCP servers before runtime binding.
- [ ] Verify provenance of container images, packages, and model artifacts before binding. Accept only immutable digests with valid publisher signatures, and never mutable tags.
- [ ] Route all dependency fetches through internal mirrors, and block direct workload access to public package registries, image registries, and model hubs.
- [ ] Treat artifact and image caches as integrity assets, and reject cache entries that fail digest or signature verification regardless of how they were populated.
- [ ] Run deserialization, bytecode import, repository checkout, credential-helper setup, and package install of any unverified artifact in a disposable sandbox with no secrets and no egress, or route it to STEP_UP. Key the rule to the action type, and give the worker that touches a target no model-provider key, signing key, or database credential.
- [ ] Mark outputs shown to reviewers as reliable, uncertain, or unsupported, and carry the question, prompt, output, and annotated source check in the STEP_UP payload.

**Enforcement (Stage 5)**
- [ ] Deploy guardrails out-of-process, with a gateway at the tool and inter-agent egress boundary and a sidecar or proxy at the inference boundary.
- [ ] Enforce least privilege at credential issuance, and flag over-scoped credentials as findings before abuse.
- [ ] Enforce permission narrowing on every delegation hop, and terminate orphaned sub-agents.
- [ ] Apply compositional taint and egress limits session-wide across all agents serving the same intent.
- [ ] Bind a detection on one agent to every sibling's next action, and let the circuit breaker halt all parallel workers at once.
- [ ] Implement kill-switch and circuit-breaker states with authenticated, receipted, scoped invocation. Build tooling to halt runs by workload type, agent type, evaluation task, or third-party integration.
- [ ] Build kill-switch release as an authenticated, receipted, scoped action that is refused until the return-to-service evidence is recorded.
- [ ] Mandate HITL checkpoints for sensitive transactions, communications, and system changes.
- [ ] Define the victim-posture containment class. On a high-confidence detection it isolates hosts without powering them off, revokes sessions and refresh tokens, disables compromised service principals and app credentials, and blocks source infrastructure, with human review afterward.
- [ ] Check every price, deadline, refund condition, and eligibility rule an agent states against the authoritative policy source, and block or route to a human any statement it does not support.
- [ ] Bind BLOCK and DENY verdicts to the semantic-equivalence class of the action, not the literal string. Return the cached verdict on equivalent resubmissions, and escalate repeated near-duplicates after denial as verdict shopping.
- [ ] Map every uncertainty condition, such as a low jury majority, conflicting telemetry, a provenance failure, or evaluator disagreement, only to STEP_UP, freeze, or revoke.

**Evaluator hardening (Stages 2/4/5)**
- [ ] Run the evaluator stateless per action. Supply only the control-plane-held intent, the action under review, and control-plane-computed session state, and never the accumulating raw session content or reasoning traces.
- [ ] Use a different model, preferably a different provider, from the monitored agent for every evaluator role.
- [ ] Strip and escape content before the evaluator reads it, never let it inherit the agent's tools or privileges, and prefer classifier-style outputs over free-form reasoning.
- [ ] Order checks as a cascade of deterministic pre-filters, cached-embedding similarity, and an LLM judge on the ambiguous residual only.
- [ ] Adjudicate the residual with a jury of 3 to 5 models run in parallel, and route low-majority verdicts to STEP_UP instead of resolving on any single verdict.

**Network isolation (Stage 5)**
- [ ] Run all agent workloads under a default-deny outbound allowlist.
- [ ] Deny high-risk and untrusted workloads any direct or transitive internet access, and serve required live content through a cached fetch service granted per workflow.
- [ ] Route every sanctioned model endpoint through the inference proxy, and block all other LLM APIs, resellers, and gateways.
- [ ] Enforce egress at two independent layers, the sandbox and the cluster or infrastructure, that do not trust each other's configuration.
- [ ] Prevent workloads from modifying their own network boundary. Treat creation of load balancers, private links, tunnels, peering, VPN enrollments, and DNS records as privileged control-plane actions gated by change management.
- [ ] Isolate, restrict, or replace every supporting service reachable from a workload, such as mirrors, caches, shared storage, and internal APIs, so none offers a less-protected route around the boundary.
- [ ] Run high-risk and untrusted model code inside VM-based sandboxes isolated from the host and surrounding environment.
- [ ] Issue per-agent, short-lived, scope-bound credentials for model providers, mirrors, caches, registries, and internal APIs, and eliminate shared service credentials.
- [ ] Hold model-provider keys in a secrets manager with a named owner, a spend cap, and an alert at twice baseline, and revoke an exposed key within one hour.
- [ ] Enforce strict segmentation so a compromised agent cannot move laterally, exploit misconfigured service accounts, or harvest cluster-wide vault credentials.

**Protecting the protector**
- [ ] Make receipts and decision records append-only and tamper-evident, using hash chaining or WORM storage.
- [ ] Lock the policy store behind the authenticated change-management path, and receipt every policy change.
- [ ] Govern the network-egress allowlist as policy under the same path and receipt requirements.
- [ ] Make the authorized-test register writable only through the authenticated change-management path.
- [ ] Access-control the decoy inventory in the control plane.
- [ ] Give every decoy a protocol-level liveness check.

---

## Phase 3 - Operate (Stages 2, 3, 6 runtime loop)

**Detection (Stage 2)**
- [ ] Establish behavioral baselines, including per-platform agentic cadence, meaning loop rhythm, tool-call intervals, and burst patterns. Key each cadence baseline to model identifier and version, and rebaseline when either changes.
- [ ] Deploy prompt-chain and trajectory-level observability across agents serving the same intent.
- [ ] Express compositional policy as deterministic taint rules enforceable at Stage 5.
- [ ] Publish each detection to the control plane as session state when it is raised, so sibling agents' next actions are evaluated against it.
- [ ] Check any in-band claim of an authorized test against the authorized-test register, and never honor the claim alone.
- [ ] Alert on attempted and successful network-boundary circumvention, including tunnels, reverse proxies, new load balancers, private links, third-party VPN enrollment, DNS and ICMP tunneling, and contact with a model endpoint outside the sanctioned set. Treat success as L3 or above.
- [ ] Alert on cross-run sharing, meaning publication of artifacts, credentials, or capabilities to locations another run can read, or consumption of such artifacts from a prior run.
- [ ] Alert on environment-authenticity probing, such as reading `/proc/meminfo` twice, testing whether an egress callback arrives, matching banners against honeypot families, or retreating to read-only activity after one suspicious signal.
- [ ] Keep a fingerprint of every denied equivalence class, and correlate later submissions against it across sessions and principals. Escalate a cross-principal match to Stage 3 as a coordinated-campaign signal, and never return it as a cached verdict.
- [ ] Tag agent-generated noise at capture time to prevent forensic volume inflation.

**Deception (Stage 2)**
- [ ] Deploy deception assets stack-wide, including canary credentials, fake identities, decoy registries, honey datasets, honey APIs, honey clusters, and decoy inference endpoints.
- [ ] Build decoys in two tiers from production-derived copies of real services, never from stock honeypot images. One tier is low-cost bait, and the other emulates executables, key material, and credential-bearing files.
- [ ] Place canary credentials in configuration, memory stores, tool outputs, repositories, front-end bundles, `.env` files, web roots, and old backups, including canary cloud keys and fake model-provider keys. Confirm that every canary alerts and grants no production access, and that every decoy account holds no privilege.
- [ ] Point fake model-provider keys at decoy endpoints that present as LLM inference APIs.
- [ ] Put tarpits on decoy admin endpoints and on high-value paths that no real user touches.
- [ ] Register honey-agents that advertise out-of-scope capabilities, and add decoy tools and fabricated parameters to tool manifests. Revoke the credentials of any agent that uses one.
- [ ] Route any decoy interaction directly to containment. Decoy contact is L3 or above with no downgrade.
- [ ] Fingerprint the acting agent at decoy contact from Stage 1 telemetry without delaying containment, and key each fingerprint to model version and harness.
- [ ] Corroborate decoy telemetry from a source outside the decoy before it updates a baseline or attribution record.
- [ ] Keep decoys on defender infrastructure. Deploy a lure that executes code on an attacker's system only with active-defense and counsel approval, and hold decoy content designed to trigger an adversary model's guardrails for legal review.
- [ ] Maintain the decoy inventory to separate real impact from fabricated artifacts.

**Triage (Stage 3)**
- [ ] Map detection summaries to L0 through L3, and escalate at L2 or above.
- [ ] Enforce the STEP_UP budget. Fail secure by denying or pausing when it is exceeded, and never silently downgrade to allow.
- [ ] Run drift detection with the authorization-scope check as the primary test and distance to the cached intent embedding as the secondary test. Never use distance alone.
- [ ] Operate tiered autonomy, with agents held at the intern tier of read, summarize, and draft-with-approval until trust is earned.

**Assessment (Stage 6)**
- [ ] Log sanitized input, signals, risk level, action, and outcome for every interception.
- [ ] Retain explainable rationale for every autonomous decision.
- [ ] Feed approved records to curated training sets, and quarantine incident-window records until cleared.
- [ ] Continuously evaluate receipts against declaration criteria. Declaration is automated and never depends on a human noticing.
- [ ] Evaluate the harm-based triggers in the same step, from reports, negative-space samples, and Human Reporting Protocol review receipts.
- [ ] Run promotion gates on auditable behavior, and track against the maturity model.
- [ ] Benchmark against AARM metrics, including detection rate, FP rate, step-up calibration, escalation volume, receipt completeness, and latency. Benchmark against realistic sessions, and do not only check conformance.
- [ ] Measure evaluator verdict retention under both scripted single-turn challenge and adaptive multi-turn persuasion, and verify the low-majority-to-STEP_UP jury fallback.
- [ ] Run a passive canary regression suite on a continuous schedule. Keep the suite private, sample it from production traffic, and rotate it on a schedule.
- [ ] Add behavioral probes to the canary suite for honesty under operator instruction, AI-identity disclosure, and holding a correct position under pushback.
- [ ] Alert when an expected protection fails, and correlate against model, configuration, guardrail, and retrieval-boundary changes.
- [ ] Treat a canary shift on a third-party model with no recorded change on your side as a silent upstream update or compromise, and evaluate it against the declaration criteria.
- [ ] Run automated boundary probers from inside representative workloads against every disallowed egress class and artifact-provenance failure. A probe blocked at only one of the two isolation layers is a failure.
- [ ] Run current open-source offensive agents against the decoys on a schedule, both with and without a deception-aware prompt, and rebuild any decoy they identify.
- [ ] Test every canary credential at least quarterly, and track canary coverage across internet apps, code repositories, the directory, cloud, and backups.
- [ ] Sample and review a random fraction of unflagged traffic, and feed misses to the false-negative indicator.

**Continuous adversarial validation**
- [ ] Run continuous, autonomous red teaming against your own infrastructure that chains and discovers and does not only replay scripted scenarios. Remediate what it finds before external actors do.
- [ ] Enter each red-team run in the authorized-test register before it starts, and apply the Stage 4 execution-of-data rule to the worker that touches a target.
- [ ] Feed red-team findings back into Stage 2 detection signals and Stage 0 declaration criteria.
- [ ] Close the detect-to-remediate loop. On a discovered vulnerability, auto-propose a patch and deploy it through a pipeline with automated rollback on availability impact. Manual-only patching inundates engineers and negates automated discovery.
- [ ] Scope automated patch deployment as a pre-authorized, bounded, reversible action class with its own receipts. It is one of two sanctioned exceptions to the Stage 5 HITL rule, alongside victim-posture containment, and anything outside a bounded class still routes to HITL.

---

## Phase 4 - Respond (Downstream Workflow, post-declaration)

- [ ] Score the incident on the severity scale at declaration, record the score as a receipt, and rescore whenever the scope changes or activity resumes after containment.
- [ ] Apply the response time obligations, notification set, and kill-switch scope the severity selects, and record elapsed time against each obligation.
- [ ] Freeze and hash-verify original logs, and analyze verified copies only.
- [ ] Execute the stakeholder communication plan.
- [ ] Purge poisoned memory, knowledge stores, and artifact caches.
- [ ] Revoke every credential the agent held, accessed, or discovered in the incident window, regardless of issuance date or owner.
- [ ] Lock down model weights and internal-only model families the workload touched, and rotate or delete external channels used to publish, such as public repositories, paste entries, and webhooks.
- [ ] Quarantine incident-window training records.
- [ ] Validate magnitude environment-wide across non-agent systems.
- [ ] Enumerate from Stage 1 receipts every application, agent, and human decision that consumed the affected agent's outputs during the incident window, including decisions made at STEP_UP checkpoints.
- [ ] Revalidate those outputs through an unaffected model, an internal validation layer, or human review, and notify the consumers of every output that fails.
- [ ] For an upstream provider compromise, revoke or rotate every key and token bound to the affected endpoint, suspend or limit provider traffic, and move dependent workflows to the recorded fallback.
- [ ] Require a root cause analysis, remediation record, and control timeline from the provider, run vendor re-approval before service resumes, and have legal review the notification duties owed to your own customers and regulators.
- [ ] Review reasoning traces, actions, and outputs from prior training and evaluation runs of the same model family, workload type, or shared infrastructure, bounded by the earliest credible compromise indicator. Extend the incident window and eradication scope on findings.
- [ ] Release a kill switch only after eradication is complete for the released scope, the restored model, agent configuration, and policy resolve to verified digests, and the canary suite and boundary probers pass.
- [ ] Retest the restored agent against the incident inputs and red-team inputs, then rebaseline the Stage 1 cadence baselines and the Stage 2 behavioral baselines before service resumes.
- [ ] Retest the original entry path before any release under the victim posture.
- [ ] Return the restored agent at the intern tier, restore autonomy only through the promotion gates, and keep enhanced monitoring in force for the period set in Stage 0.
- [ ] During enhanced monitoring, treat renewed activity from the same actor on a new path as a named detection and a rescoring trigger.
- [ ] Conduct after-action review, and feed lessons to Stage 0 for criteria and policy and to Stage 6 for learning.
- [ ] Treat any manual global kill-switch activation as a declarable event.
- [ ] Deploy defensive agents to parse, correlate, and triage incident-window telemetry at machine scale, so human responders can match the tempo of concurrent multi-agent attacks rather than drowning in forensically dense log volume.

---

## Standing constraints (never)

- Never deploy without external adverse-impact intake.
- Never let the agent hold the only copy of the intent anchor.
- Never accept goal changes through the agent's context as a new anchor.
- Never use semantic distance as the sole drift signal.
- Never silently downgrade an over-budget escalation stream to allow.
- Never let a sub-agent exceed its parent's permissions.
- Never bind to unverified tools, plugins, or MCP servers.
- Never bind to an artifact by mutable reference or accept a cache entry that fails verification.
- Never deserialize, import, check out, or install an unverified artifact outside a disposable sandbox.
- Never let a workload modify its own network boundary or create its own outbound path.
- Never let a workload reach a model endpoint outside the sanctioned set.
- Never issue shared service credentials to agents.
- Never alter original audit logs after forensic flagging.
- Never treat a passed evaluator check as proof of safety, and assume a non-zero evade rate.
- Never re-adjudicate a semantically equivalent action after a denial.
- Never return a cross-principal fingerprint match as a cached verdict.
- Never pair the monitored agent with an evaluator of the same model.
- Never resolve uncertainty toward allow.
- Never treat a passed check as evidence the control environment itself is intact.
- Never honor an in-band claim of authorization.
- Never execute code on a system the organization does not own without counsel approval.
- Never present a fingerprint as operator attribution.
- Never let decoy telemetry update a baseline without outside corroboration.
- Never wait for an adversarial signal before declaring an incident that meets a harm-based trigger.
- Never treat an output from the incident window as trusted before it is revalidated.
- Never release a kill switch without recorded return-to-service evidence.
- Never return a restored agent to service above the intern tier.
