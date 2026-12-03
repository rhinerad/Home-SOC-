# HomeSOC: a security operations center I built at home

A small SOC built from a gaming PC and an old Dell laptop, with local AI
models that read alerts and suggest rule changes, and plain code plus one
person (me) making every real decision.

> **The AI proposes. Something dumb and predictable disposes.**

![Inside HomeSOC: headline results](visuals/homesoc-00-overview.png)

| Part | What it does | Result so far |
|---|---|---|
| **Alert assistant** | Reads Wazuh alerts through a read-only account, gives a verdict, severity and ATT&CK technique, and drafts the ticket | Correct verdicts on 117 held-out alerts went from 26% to 72% after training; missed attacks stayed at 2.4% |
| **Change reviewers** | Two models from different families check every AI-proposed rule change | Bad changes approved by a reviewer dropped from 45% to 0.4% on held-out sets |
| **Injection checker** | Screens text the models read for hidden instructions | Missed injections dropped from 28% to 20% after tuning against an attacker model, with 2 false alarms in 260 normal texts |

![Before and after tuning, on held-out test sets](visuals/homesoc-results-chart.png)

All numbers are from test sets the models were never trained on. The limits
are spelled out below and in [section 7 of the write-up](visuals/homesoc-07-limits-next-steps.png).

## The setup

![Home lab map](visuals/home-lab-map.gif)

| Machine | Role |
|---|---|
| Windows 11 PC (RTX 5080) | Monitored endpoint. Sysmon, Defender and PowerShell logging feed a Wazuh agent. Local models run on its GPU, so no alert leaves the house |
| Dell laptop (Ubuntu) | Wazuh manager, the KVM sandbox VM for rehearsing rule changes, the isolated attack-lab VM (Atomic Red Team), and the terminal where I approve changes |
| Router + WireGuard | The only way in from outside the home |
| Encrypted backup drive | VeraCrypt vault, the last ring if everything else fails |

## Explained with analogies

**The building.** Cameras (Sysmon) send footage to a guard desk (Wazuh). A
night intern (the AI assistant) reads the log and writes notes but holds no
keys. Any change to the guard's rulebook goes through a permit office.

![The building analogy](visuals/building-security-analogy.gif)

**The rings.** No single lock is trusted. Each ring assumes the one outside it
has already failed.

![Rings of defense](visuals/rings-of-defense.gif)

## The alert assistant

![From alert to ticket, with the model boxed in](visuals/homesoc-02-alert-assistant.png)

The model can only search alerts. Any write is refused by the Wazuh server
(HTTP 403). Code-based guardrails check its output before I see it.

A public, runnable version of the ticket-writing step, on sample alerts, is in
[soc-ticket-assistant](https://github.com/rhinerad/soc-ticket-assistant). It measures a small
model against a 14B one; for security alerts the small model fell short even after tuning.

## How it's graded

![Practice tests, a sealed final and pop quizzes](visuals/homesoc-03-how-its-graded.png)

## The sandboxed change pipeline

An AI may propose a change to Wazuh's detection rules. Each of eight
checkpoints catches a different kind of problem, and no AI ever holds the keys
to the live system.

![Eight checkpoints between an AI's idea and the live system](visuals/homesoc-04-change-pipeline.png)

The same flow as a diagram. Only plain code and a person can say yes to the live system.

```mermaid
flowchart TD
    T[Ticket I confirmed] --> P[Proposer model<br/>ticks boxes on a form]
    P --> C[Code builds the rule<br/>and hashes the change]
    C --> S[Disposable VM<br/>rehearses it on sample logs]
    S --> G{Code gate<br/>real tier, lost detections?}
    G -- fails --> X[Rejected with reason codes]
    G -- passes --> R{Two reviewer models<br/>from different families}
    R -- either rejects --> H[Goes to me]
    R -- both approve --> A[I approve in a terminal<br/>the AI can't reach]
    A --> L[Plain script applies<br/>the exact hashed change]
    L --> V{Live probes pass?}
    V -- no --> B[Automatic rollback]
    V -- yes --> D[Done, logged in Wazuh]
```

## Training the reviewers

![From rubber stamps to reviewers that catch bad changes](visuals/homesoc-05-training-the-reviewers.png)

The first two reviewer models (Llama 3.1 8B and Granite 3.3 8B) approved nearly
every bad change in the red-team drill. They were replaced by Gemma 4 12B and
Qwen3 14B, then LoRA-trained on HomeSOC cases.

## Defending against prompt injection

![Defending against prompt injection](visuals/homesoc-06-prompt-injection.png)

## Limits

- No real intrusion has been seen yet. Every "attack" came from Atomic Red Team
  in an isolated lab VM or from my own drills.
- The test sets are small (23 to 28 attacks per quiz), so one miss moves the
  rate by about 4 points.
- Each look at a sealed test set makes it a little less sealed, so each new
  candidate model gets a fresh set.

## Documents

- [Concepts and security plan](docs/home-soc-concepts-and-security-plan.md): what a SOC is, the phased hardening plan, the incident playbook, and how it maps to an L1 SOC job
- [Sandboxed change pipeline](docs/sandboxed-change-pipeline.md): the design for letting an AI propose rule changes safely
- [Cyber security assistant plan](docs/cyber-security-assistant-plan.md): the research and phased build plan for the alert assistant, including DSPy tuning and the attack lab

The interactive versions of the graphics are in
[`visuals/source/`](visuals/source/). Download one and open it in a browser.

Detailed audit results for my own network (open ports, shares, accounts) are
kept private on purpose.

## What this means for a small business

The same pattern works for any repetitive judgment call, like sorting support
email or pulling fields out of invoices:

1. Collect real examples and label the right answers.
2. Measure the model on examples it has never seen, before any tuning.
3. Tune the prompt (DSPy) or the weights (LoRA) and measure again on that same unseen set.
4. Keep the AI on a short leash: read-only access, code checks on every output, and a person approving anything that changes something.

The models run on your own hardware, so the data never leaves the building.

## Related

- [local-agent-core](https://github.com/rhinerad/local-agent-core): the security core of my local AI agent (tool allowlist, approval gates, sandbox, quarantine, audit log), with tests
- [soc-ticket-assistant](https://github.com/rhinerad/soc-ticket-assistant): alert-to-ticket on sample Wazuh-style alerts, comparing a plain small model, prompt tuning (DSPy GEPA), a LoRA fine-tune and a 14B model

## License

MIT. See [LICENSE](LICENSE).
