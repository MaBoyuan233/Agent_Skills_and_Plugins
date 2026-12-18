---
name: project-management
description: Initialize an engineering project, audit a repository's maintenance practices, or retrofit human and agent navigation, verification, experiment tracking, terminology consistency and safe artifact cleanup.
---

# Project management

Start with the user's outcome and scope. A review or discussion stays read-only.
Respect local instructions and decisions. Never infer permission to delete historical
data, install software, change global configuration or publish from a setup request.

## Choose the smallest useful change

1. Locate workspace, repository and build roots independently. Read applicable instructions,
   entry points, manifests, CI and local skills. Inspect version-control status, generated
   paths and external consumers. Protect unrelated work, credentials and private overrides.
2. For a new project, identify audience, first observable success, toolchain and where outputs
   go. Supply a short start page, runnable example or check, and only the directories it uses.
   For an existing project, trace one real workflow from user input to observable output.
   Establish the baseline before edits. Identify duplicated facts, broken references,
   unmanaged outputs and missing evidence. Reuse supported commands and paths.
3. Show material trade-offs, compatibility risks, protected assets and an acceptance check
   per proposed change. Resolve uncertainties that affect data loss, scientific meaning or
   public behavior. Separate navigation changes from physical migration. If implementation
   is authorized, deliver one runnable change at a time and verify before expanding.

## Establish shared ownership

Give each fact one home. Link human onboarding and short conditional agent instructions
to the same requirements, examples and tests. A small project may fit in one README.
As it grows, map each workflow to its contract, interface, producer, consumers, acceptance
criterion, evidence and gap. Keep next actions separate from dated observations.
Record consequential decisions with alternatives, consequences and a recovery path.

For repeated work, first reuse an existing command. Encode deterministic checks in tools
and keep judgment in task-specific skills. Give each skill a distinct trigger, inputs,
steps, stop conditions and observable result. Test references and a realistic scenario,
including a failure. Retire duplicate guidance when the replacement is proven.

## Keep terminology consistent

Inventory existing terms, abbreviations, units and public spellings before editing.
Reuse a single human-readable glossary with stable keys. Prefer one name, an optional
short form and at most two justified variants. Record retired forms separately.
Distinguish similar concepts by definition, dimension, owner and example.

During terminology work, preserve existing spellings in source, headers, APIs,
databases, schemas, JSON, build files, fixtures and machine-readable outputs.
Correct terminology in explanatory comments. Preserve directives, doctests,
code examples and comments that tools consume. Record exact protected variants
by glossary key and owner, separately from prose aliases. Verify them against
the source and check the diff outside comments. Keep unlisted contracts protected.
Treat any migration as separate work requiring explicit approval.

After a manual rename, compare the glossary with its pre-edit revision by key.
Preview all affected occurrences, including comments, docs, examples, tests,
agent guidance and external contracts. If the edit started elsewhere, resolve
intent in the glossary first. Synchronize unambiguous maintained prose within
the approved scope. Preserve code spans, links, quotes, evidence, vendor and
generated content. Discuss identifier, schema, option, unit or public output
changes with the user before changing them. Report unresolved matches.

Use the existing audit to reject ambiguous definitions and deterministic unit
conflicts. Flag uncertain meanings for review. Check changed files routinely,
expand to full scope on glossary changes and before releases. Test a rename,
a conflict, a protected interface and a second pass with no further changes.

## Manage generated data

For builds, tests and studies, inventory writers, readers and replay needs. Distinguish
source, fixtures, results, disposable scratch, failed runs, active builds and recovery.
Use a fresh directory per run. Declare exact disposable scope before starting. Capture
revision and local changes, command, environment, input identity, criterion and result.
Keep meaningful findings and representative regressions. Close writers before cleanup.
Only automatically remove approved, owned scratch after acceptance and durable evidence.
Verify containment, tracking, file identity and links at deletion. Preserve ambiguous,
locked, interrupted and failed work. Never delete by age, extension or ignore rule alone.
Report historical candidates separately with savings, consumers and recovery needs.

## Develop a subproject independently

Register an owner, purpose, interfaces, protected paths, milestones and approval
boundary in the project index. Link the contract, roadmap, evidence and handoff.
Prefer existing implementations and tests. Isolate adapters and fixtures from
frozen production trees. Compare staged, unstaged and untracked paths before and
after. Require a separate integration decision where the owner has deferred it.
Plan the merge, rollback, platform checks and retirement of temporary adapters
before development. Deep-clean only after the merged workflow passes and its
remaining dependencies have been reviewed.

Group task notes and inventories by development round and date. For dated records
use an unambiguous YYYYMMDD before the extension. Preserve machine-required names,
content addresses, tool entry points and archive internals unless their consumers
can migrate together. Update incoming links, indexes, scripts, manifests and
tests together. Verify a real reader and a replay from the new location.
At a pause, record what passed, failed, was deferred or interrupted, the relevant
revision, and the next command with its expected observation.

## Design disposal with each verification case

1. Before generating data, define the physical or functional family, newest
   completed variant, controls, independent reference, fixed settings, acceptance
   per observable and resource comparisons. Do not replace a failing fixture
   with an easier variant. Record attempts and deferrals under local rules.
2. List each producer and downstream reader. Mark durable inputs, generated
   prerequisites, shared dependencies, minimal evidence and transient outputs.
   Declare a byte budget, exact scratch names, cleanup trigger and recovery
   command. Keep one pinned runtime per compatible environment. Resolve it
   locally per process. Never replicate it into every case.
3. Exercise the case and controls in a fresh owned directory. Check effective
   settings, hashes, exit status and meaningful outputs. Record the command,
   source and tool identities, decision and performance in a compact record.
   Close databases and join child processes. Automate removal of declared scratch
   at successful closeout through the project runner. Fail closed on changed
   inputs or evidence, unknown files, links, active writers or incomplete runs.
   Verify the residual inventory and budget. Test the actual trigger with a
   passing case, a refusal and a legitimate retained dependency.
4. For authorized backlog cleanup, rank families by unique storage. Trace
   dependencies across families before removing old variants. Keep the newest
   complete case and its controls per distinct fixture under the agreed policy.
   A generated intermediate with a live consumer is an input. Verify regeneration
   without old results, including controls and failure guards. Preserve unresolved
   prerequisites. Share byte-identical objects by digest. Group similar bytes
   losslessly only when worthwhile. Validate every restored member and preserve
   the path map. Remove an object only after its last reference is retired.
5. Rerun from the retained set. Record removals, remaining paths, replay gaps,
   before and after bytes including indexes, and the measurement method.
   Separate logical size from physical savings. Never pass a budget by moving
   outputs into an unmeasured store. Report proposed policy changes separately.

## Verify and hand off

Run the normal user-facing workflow and inspect its output. For cleanup, exercise success,
failure, interruption, concurrent runs, links and unknown files in isolation. Repeat setup
to check it creates no duplicates. For migrations, test old inputs and downstream readers.
State exactly what passed, failed, was skipped or remains blocked. Separate fresh runs from
historical evidence. Update only affected sources of truth. Show residual files and risks,
the next runnable check and any decision required. Keep publication separately authorized.
