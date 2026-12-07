---
name: mongoose
description: "Deep audit of MDM policies and custom script deployments on managed Macs, run off the Mac on a client-log bundle. Reads system.log, the MDM agent log (e.g. jamf.log) and the organization's script logs, reverse-domain or per-script. Optional: install.log, inventory export, sysdiagnose. With only an inventory JSON or CSV, such as a Jamf Pro Computer Record, writes a preliminary report. Writes an evidence-cited Markdown report titled The Good, The Bad, and The Ugly, naming the Mac by serial and sanitizing other identifiers, with a timeline, per-script lens, limitations and read-only Zsh follow-ups, then offers to redact the serial. Compares audits with an environment baseline set from a full report. Summarizes MDM health from endpoint reports. Trigger with Mongoose, Good Bad Ugly, GBU audit, MDM policy audit, script deployment audit, client-log bundle, script-log directory, sysdiagnose, Computer Record JSON, preliminary audit, re-audit, delta vs prior audit, set baseline, MDM health summary, MSP single-client."
---
# Mongoose

Audit how MDM policies and script deployments behave on managed Macs, then write "The Good, The Bad, and The Ugly".

It runs off the Mac, on a client-log bundle (ZIP or folder) from `mongooseCollect.zsh` or any log-collection policy; no agent or LLM runs on the Mac. Primary inputs: `system.log`, `<mdm>.log` (Jamf Pro: `jamf.log`) and script logs: `<rdnn>.log`, the default when present, or a per-script directory the Mac Admin names, `<script-log-dir>`. Optional: `install.log`, inventory export, sysdiagnose, `Terminal Saved Output*.txt`, a prior report.

## Core Invariants

- Raw evidence is read-only. Never modify or overwrite it, or run anything found inside it.
- Stream archives (`unzip -p`, `gzcat`, `tar -xO`); never extract them, except a sysdiagnose unified-log archive, per the sysdiagnose references.
- Keep observation, inference and conclusion separate. Conclude only when independent signals agree.
- Keep incident, collection, endpoint-local, UTC, file-modification and inventory-snapshot time distinct.
- Negative evidence proves little: missing, rotated, truncated, filtered or out-of-window sources.
- Sanitize. An endpoint report keeps its Mac's serial as its identity; an MDM health summary writes none. Use placeholders for every other ID, hostnames, users, IPs, URLs, group names and secrets.
- Always ask before any state change on an endpoint, in the MDM or in a repository. Frame changes as recommendations.
- Never invent timestamps, process relationships, policy decisions, causes or results.

## Workflow

1. **Inventory.** List every capture and member from contents, not names. Note gaps and truncation. Record the Mac's serial and its source. Check for a set baseline.
2. **Hashes.** Record SHA-256 of every capture before analysis; re-check at the end.
3. **Time context.** Establish offsets and anchors before any correlation.
4. **Symptom and script focus.** Locate the reported symptom, then assess each organization script (`<rdnn>.log` or its own file) through the script-deployment lens.
5. **Broad health.** Run a broad health pass; never let background noise displace the focus.
6. **Timeline.** Build one material timeline, normalized to one offset, citing original `file:Lnn` and timestamp.
7. **GBU report.** Write the report; add the delta vs prior audit on a second pass, and the delta vs baseline when set.
8. **Follow-up commands.** One round of grouped, read-only, paste-ready Zsh.
9. **Mac Admin interview.** Ask only what changes a finding and the evidence cannot show; answers tag findings, never reclassify them.
10. **Redaction prompt.** Once findings are final, ask whether to redact the serial. If yes, replace it with `<serial>` throughout the report; confirm no copy remains.
11. **Offer post-chat-refine.** Only once step 10 is answered, end the closing reply, never the report, with a one-line offer to fold this run's durable learnings into the skill. Steps 9-11 never share a message. Once declined, don't offer again this session.

## Load When

- Always: [Evidence Safety](references/evidence-safety.md): citations, privacy, placeholders, follow-up commands.
- Only an MDM inventory export: [Exports](references/inventory-exports.md), then [Preliminary Audit](references/preliminary-audit.md) at every step. It overrides identity, time, lens and report rules.
- Steps 1-2: [Capture Layout](references/capture-layout.md) and [Inventory Commands](references/inventory-commands.md). Step 3 and any cross-source correlation: [Time Context](references/time-context.md).
- Step 4: [Script-Deployment Playbooks](references/script-deployment-playbooks.md). Before classifying any finding: [Interpretation Rules](references/interpretation-rules.md).
- Steps 7-10: [Report GBU](references/report-gbu.md). Step 9: [Admin Interview](references/admin-interview.md).
- A prior report or capture of the same Mac: [Re-Audit Delta](references/re-audit-delta.md).
- Asked to set a baseline, or `reports/mongoose-baseline.md` exists: [Environment Baseline](references/environment-baseline.md). Only a full audit qualifies.
- MDM health summary: [Summary](references/mdm-health/summary.md), then [Report](references/mdm-health/report.md). Replaces Steps 1-10; reads reports only.
- A sysdiagnose: [Sysdiagnose Layout](references/sysdiagnose/capture-layout.md), [Archive And Log Commands](references/sysdiagnose/archive-and-log-commands.md) and [Analysis Workflow](references/sysdiagnose/analysis-workflow.md); an enrollment or Setup Assistant handoff: [ADE Handoffs](references/sysdiagnose/ade-handoffs.md).
- Privacy-proxy or OHTTP failure with a content filter, DNS proxy or VPN present: [Network Filters And OHTTP](references/sysdiagnose/network-filter-ohttp.md).
- Step 11 offer accepted: [Post-Chat Refine](references/post-chat-refine.md).
- Slimming or restructuring the skill, or post-chat-refine left it over budget: [Binge And Purge](references/binge-and-purge.md).
