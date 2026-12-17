# ATLAS Testing Report Samples

Sample reports from **ATLAS** (Agentic Testing and Lifecycle Automation Suite), the testing layer of Oracle's AI Studio Skill for **Oracle AI Agent Studio**.

The reports come from hands-on runs against two Payables agentic apps on the same Fusion demo pod:

| | **Payables Invoice Holds** | **Payables Balances Workspace** |
|---|---|---|
| What it does | Groups invoice holds by root cause, answers questions, drafts emails, applies fixes | Shows supplier balances by aging bucket, opens invoice details, drafts emails, prepares a quick-pay review |
| Panels | 2 | 1 |
| Workflow agent | 46 nodes, 8 AI steps | 15 nodes, 7 AI steps |
| Changes data? | Yes: can release holds and change invoice amounts | No: read-only, emails and payments are drafts only |
| Tests passed | **13 / 16** | **8 / 8** |
| AI Units per suite run | 70 | 45 |

## How the tests were run

1. ATLAS read each agent's graph and planned scenarios for each app stage (display, query, summary, actions, invoke action), plus branch cases.
2. Real Fusion data was recorded once (read-only) and trimmed to fit ATLAS's size limit for recorded responses.
3. Every later run replayed that recorded data. No further calls went to Fusion.
4. Deterministic path and widget checks ran first, then an AI judge scored each answer against a rubric. A test passes at a score of 4 or higher.

---

## Payables Invoice Holds

Two panels ("Holds Overview" and "Root Causes") backed by one 46-node workflow agent, **PAYABLES_INVOICE_HOLDS**.

| Report | What it shows | Result |
|---|---|---|
| [Workflow Suite Result](Payables%20Invoice%20Holds%20-%20Workflow%20Suite%20Result.pdf) | Every workflow test for the agent: route checks, deterministic assertions and AI judge scores | **12 / 14 passed** |
| [App Panel Suite Result](Payables%20Invoice%20Holds%20-%20App%20Panel%20Suite%20Result.pdf) | Panel tests for Holds Overview and Root Causes | **1 / 2 passed** |
| [App Report (Consolidated)](Payables%20Invoice%20Holds%20-%20App%20Report%20(Consolidated).pdf) | Workflow and panel results in one view | **13 / 16 passed** |
| [Workflow Model Sweep Report](Payables%20Invoice%20Holds%20-%20Workflow%20Model%20Sweep%20Report.pdf) | Each AI step rerun on a cheaper and a premium model, judged against the current model | Recommendations only (see notes) |

### What the failures mean

- **Two workflow tests can never pass.** ATLAS's planner expected them to go through a different route than the agent actually takes. This is a test-generation issue, not an app bug.
- **One panel failed.** The panel tests didn't send the panel selector, so the panels rendered nothing until it was added to the test input by hand.

### Notes on the model sweep

- **Safe on the cheaper model:** the action buttons, the email drafts and the overview panel.
- **Keep on the current model:**
  - **Answering questions:** the cheaper models offered a broken "apply fix" button.
  - **Fix result report:** they produced a card that wouldn't render.
  - **Root-cause panel:** it showed empty "0 holds" tabs once combined with the other changes.
  - **Summary and full analysis:** small quality dips.
- **ATLAS's recommended plan failed validation (11/14).** Its four changes were each safe alone, but together they broke the root-cause panel.
- **Corrected plan passed 12/14 at 50 AI Units instead of 65 (23% less).** This plan moves only the three safe steps. 12/14 is the same pass rate as the baseline.
- **The sweep PDF doesn't show these validation runs.** It was compiled before they ran, so it says the plan "has not been validated yet".
- Write steps (releasing holds) were kept out of every recorded test.

---

## Payables Balances Workspace

One panel ("Payables Aging by Supplier") backed by one 15-node read-only workflow agent, **PAYABLES_BALANCES**.

| Report | What it shows | Result |
|---|---|---|
| [Workflow Suite Result](Payables%20Balances%20-%20Workflow%20Suite%20Result.pdf) | Every workflow test for the agent: route checks, deterministic assertions and AI judge scores | **7 / 7 passed**, 45 AI Units per suite run |
| [App Panel Suite Result](Payables%20Balances%20Workspace%20-%20App%20Panel%20Suite%20Result.pdf) | The panel test: the app renders its supplier aging widget correctly | **1 / 1 passed** |
| [App Report (Consolidated)](Payables%20Balances%20Workspace%20-%20App%20Report%20(Consolidated).pdf) | Workflow and panel results in one view | **8 / 8 passed** |
| [Workflow Model Sweep Report](Payables%20Balances%20-%20Workflow%20Model%20Sweep%20Report.pdf) | Each AI step rerun on a cheaper and a premium model, judged against the current model | Recommended plan validated **5 / 7** (see notes) |

### Notes on the model sweep

- **Safe on the cheaper model:** the summary, invoice details, the email draft and the quick-pay review steps.
- **Keep on the current model:** the main panel. The cheaper model dropped one of nine rows.
- **ATLAS's recommended plan failed validation (5/7).** It also moved the Query and actions-help steps to the cheaper model, even though the same report marked both as "keep premium".
- **Corrected plan passed 7/7 at 20 AI Units instead of 45 (56% less).** This plan moves only the four safe steps. Its run is not included in the sweep PDF.

---

## Takeaways

- The smaller, read-only agent tested cleanly with no hand fixes. The larger agent with write steps needed several.
- ATLAS's recommended model plan failed validation on both apps. Always validate it before applying anything.
- No model changes were applied to either app.

## Notes

- Links inside the PDFs are shown for reference only and are not clickable.
- Results are from a demo pod and are shared as examples of ATLAS output. They are not a benchmark.
- Source: Oracle AI Studio ATLAS documentation, https://oracle.github.io/fusion-ai-studio/atlas/

