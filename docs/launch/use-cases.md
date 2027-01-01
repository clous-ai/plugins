# Five workflows for Clous plugins

The [offline example](index.html) builds a JSON draft for the first workflow. For live workflows, use an authorized workspace and the minimum necessary data. Review outputs and obtain any required approval before writing or sending anything.

## 1. Prepare a new engineer’s first 90 days

**Use** [Onboarding](../../clous-hr/skills/onboarding/SKILL.md) with the role, start date, manager, buddy and access dependencies.

Ask for a first-month walkthrough, a scoped second-month task and an independently presented result by day 90. Assign a reviewer and measurable evidence to each checkpoint. If warehouse access is delayed, schedule a sample-data walkthrough. Compare the draft to the [plan template](../../clous-hr/skills/onboarding/templates/30-60-90-template.json) and agree on it with the new hire.

## 2. Prepare a first manager check-in

**Use** [One-on-one preparation](../../clous-hr/skills/one-on-one-prep/SKILL.md) with the agreed onboarding plan, prior actions and feedback approved for the conversation.

Ask for a short agenda covering current blockers, progress against the first milestone and one specific support request. Verify every factual statement against its source. Leave room for the employee’s perspective and record owners only after agreement.

## 3. Reconcile a monthly headcount change

**Use** [People reporting](../../clous-hr/skills/people-reporting/SKILL.md) with approved aggregate opening and closing snapshots, hires, exits and transfers for the same population.

Ask for a bridge from opening to closing counts with cutoff dates, an explicit treatment of transfers and a residual. Investigate discrepancies before sharing. Respect reporting thresholds and remove identifying detail from the leadership summary.

## 4. Answer a policy question with evidence

**Use** [Knowledge retrieval](../../clous-use/skills/knowledge-retrieval/SKILL.md) to find which equipment policy applies to a remote hire in a specific jurisdiction.

Provide the question, location and effective date. Request a concise answer with a source pointer and the policy’s scope. Escalate to the policy owner when the source is missing, outdated or inconsistent. Avoid broad searches across employee records.

## 5. Prepare a host connection

**Use** [Remote MCP integration](../../clous-development/skills/remote-mcp-integration/SKILL.md) and the [Python SDK](../../clous-development/sdk/python/README.md).

Run `clous mcp config` locally. Compare the employee entry with the plugin’s configuration before setting up an employee-facing assistant. Review the selected endpoint and allowed tools with the workspace administrator. Test an authorized read in a sandbox and keep tokens out of logs, prompts and example files.

[Marketplace installation](../../QUICK_START.md) · [Contribution guide](../../CONTRIBUTING.md) · [License](../../LICENSE)
