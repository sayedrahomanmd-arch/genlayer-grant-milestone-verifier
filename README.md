# GenLayer Grant Milestone Verifier

A reusable GenLayer Intelligent Contract that evaluates grant milestones against public evidence. A program defines explicit acceptance criteria once; anyone can then submit a public HTTPS evidence URL (a GitHub release, report, or demo page) and validators fetch that evidence, judge it with an LLM, and store a structured verdict on-chain.

## Why this needs GenLayer

Milestone review is a judgment call over unstructured web content — exactly what deterministic contracts cannot do and what a single off-chain reviewer cannot prove. This contract combines:

- **Web access** (`gl.nondet.web.render`) to fetch the submitted evidence.
- **LLM judgment** (`gl.nondet.exec_prompt`, JSON mode) against the stored criteria.
- **Validator-checked consensus** (`gl.vm.run_nondet_unsafe`): validators reject any verdict that is not structurally valid (known verdict value, score 0-100, bounded summary, bounded risk list), so a malformed or manipulated leader result cannot be stored.
- **Prompt-injection resistance**: the evidence page is explicitly treated as untrusted data, and instructions inside it must be ignored.

## Contract

`contracts/grant_milestone_verifier_contract.py` — class `GrantMilestoneVerifier`, pinned to runner `py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6`.

| Method | Type | Description |
| --- | --- | --- |
| `__init__(program_name)` | deploy | Names the grant program; records the deployer as owner. |
| `create_milestone(title, criteria)` | write | Creates a milestone (title 3-160 chars, criteria 20-2000 chars) and returns its ID. |
| `evaluate_milestone(milestone_id, evidence_url)` | write | Fetches the HTTPS evidence, runs the LLM review under validator consensus, stores verdict/score/summary/risks, returns the full JSON record. |
| `get_milestone(milestone_id)` | view | Returns the milestone record as JSON. |
| `get_milestone_count()` | view | Number of milestones created. |
| `get_program_name()` / `get_owner()` | view | Program metadata. |

Verdicts are `APPROVED`, `NEEDS_WORK`, or `REJECTED`, with a 0-100 criteria-coverage score and up to five named risks (missing or weak proof). Re-evaluating a milestone increments its `evaluations` counter, so improved evidence can be resubmitted transparently.

## Example flow

1. Deploy with `program_name = "Open Source Grants 2026"`.
2. `create_milestone("v1.0 release", "A public tagged release exists with changelog, installation instructions, and passing CI badge.")` → `1`
3. `evaluate_milestone(1, "https://github.com/example/project/releases/tag/v1.0.0")`
4. `get_milestone(1)` → JSON with `status`, `score`, `summary`, `risks`, `evidence_url`, `evaluations`.

## Try it in GenLayer Studio

1. Open [GenLayer Studio](https://studio.genlayer.com/contracts) and create a new contract file.
2. Paste `contracts/grant_milestone_verifier_contract.py` and deploy with a program name.
3. Call `create_milestone`, then `evaluate_milestone` with any public HTTPS evidence page.

## Design notes and limitations

- Evidence must be public and reachable over HTTPS; login-walled pages will read as empty and score poorly.
- Only the first 8,000 characters of rendered evidence are judged, so link the most specific page (release notes, not a homepage).
- The verdict is advisory evidence for a program team, not an automatic payout trigger; pair it with a multisig or escrow release step for fund movement.

## License

MIT
