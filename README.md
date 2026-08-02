# Interaction Portfolio Mentors

**Build the portfolio project you would be proud to defend in a graduate-school interview.**

Most design students do not need another generic portfolio template. They need a rigorous thinking partner: one that asks *why this problem*, challenges unsupported assumptions, turns research into design rationale, and stays with the project through prototype and evaluation.

`Interaction Portfolio Mentors` is an open-source collection of Codex skills for independently building evidence-driven interaction-design and HCI portfolio projects. It is designed for designers, creative technologists, and aspiring HCI researchers who want to develop a portfolio with real intellectual ownership rather than outsource the thinking to an expensive, inconsistent mentoring service.

The first release is a specialist mentor for **fingertip haptic wearables**. It guides an embodied-interaction project from an early observation to a defensible case study, without mistaking a polished prototype for a finished HCI argument.

## Why use it?

### You stay the author

This is not a prompt that writes your portfolio for you. It helps you make and defend the decisions behind it: whom you are designing for, why a particular modality is justified, what evidence is missing, and what you can honestly claim after testing.

### It thinks like an HCI reviewer

The skills enforce a research-to-design chain:

`observation -> evidence -> user need -> design opportunity -> prototype -> evaluation -> reflection`

At each stage, the mentor asks for the rationale that top HCI programs look for, not only visual polish or technical novelty.

### It is practical enough to build with

Alongside research framing, the first mentor helps evaluate actuation, sensing, wearability, latency, safety, study design, and portfolio artifacts. It treats hardware as evidence for an interaction idea, not as decoration.

## Included skill

| Skill | Best for | What it helps you do |
| --- | --- | --- |
| [`fingertip-haptic-project-mentor`](./fingertip-haptic-project-mentor/) | Wearable haptics, embodied interaction, tangible interfaces, digital-health training tools, precision manipulation | Define a defensible problem, select tactile feedback deliberately, plan research, prototype responsibly, evaluate claims, and turn the full process into a portfolio narrative. |

## Install in Codex

From a terminal with Codex installed, run the following after replacing `<your-github-handle>` with the repository owner's GitHub handle:

```bash
python3 "$CODEX_HOME/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo 3716319-dot/interaction-portfolio-mentors \
  --path fingertip-haptic-project-mentor
```

Then start a new Codex turn with a prompt such as:

```text
Use $fingertip-haptic-project-mentor to help me turn my wearable haptics prototype into a rigorous HCI portfolio case study.
```

The skill becomes available in the next turn after installation.

## What this skill will push you to answer

- Why this user group, rather than a convenient or fashionable audience?
- Why fingertip touch, rather than a screen cue, audio alert, or wrist vibration?
- What research supports this decision, and what assumption still needs testing?
- Which hardware capability is necessary for the interaction claim?
- What task and measure can verify the mechanism without overstating clinical or product impact?
- Which drafts, failures, calibration data, and user feedback should become portfolio evidence?

## What it deliberately does not do

- Promise admission to a program.
- Invent interviews, study results, literature citations, or clinical outcomes.
- Turn a speculative digital-health prototype into an unsupported medical claim.
- Prescribe the same aesthetic or project topic to every designer.

Good portfolios have a point of view. This toolkit exists to help you develop your own.

## Roadmap

The collection begins with a high-stakes physical-computing workflow. Future mentors may support additional HCI portfolio contexts, including AI interaction, accessibility, digital wellness, speculative interfaces, and product case studies.

## Contributing

Issues and pull requests are welcome, especially from students and mentors who can contribute tested workflows, evaluation methods, or clearer trigger language. Please avoid adding generic advice: every addition should help an agent make a better design decision or run a more credible process.

## License

MIT. See [LICENSE](./LICENSE).
