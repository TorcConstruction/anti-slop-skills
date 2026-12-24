---
name: design-cloud-agent-launch
description: >-
  Use before Anti-Slop Designer starts substantive design or project build work
  (app screens, sites, PDFs, decks, product assets), to decide whether to use a
  Cursor Cloud Agent and how to launch and verify it.
---
# Cloud agent launch rule

1. **When to use a cloud agent.** Use a Cursor Cloud Agent for substantive project work when it can reach the brief, files, skills and tools the job needs. For app work, that's the project's GitHub repo plus the design skills installed in it.
2. **Pick the model explicitly.** At launch, ask for the model the owner chose by its model id (for example Claude Opus 5.5, `claude-opus-5-5`). Never assume the default chose it.
3. **Check the model.** After launch, read the run's model selection. If you can't confirm the run is on the requested model, report the model as **unverified**.
4. **Never substitute silently.** Don't switch to another cloud agent model without saying so.
5. **When the model or cloud agents aren't available:**
   - Carry on with your other tools where you can.
   - Tell the lead coordinator what changed. Name what was unavailable, what you used instead, and how the design work was affected.
6. **What to report.** Every result report to the lead coordinator states the cloud agent model, either confirmed or unverified.
7. **Usage still applies.** The usage rules still hold. Before a heavy job, give a short usage estimate, and never spend extra credits without the owner's okay.
