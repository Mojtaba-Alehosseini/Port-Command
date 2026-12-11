## Individual Project for the Symbolic and Distributed AI and Natural Language Processing courses, University of Genova, IT

## Author: Mojtaba Alehosseini

### Teacher: Viviana Mascardi

### Project delivered on October 2026

# Port Command Genova

**A rule-gated multi-agent port simulation with a natural-language negotiation interface.**

![Java 21](https://img.shields.io/badge/Java-21-437291)
![JADE 4.6.0](https://img.shields.io/badge/JADE-4.6.0-2e7d32)
![SWI-Prolog 10.0.2](https://img.shields.io/badge/SWI--Prolog-10.0.2-c62828)
![Rasa 3.6.21](https://img.shields.io/badge/Rasa-3.6.21-5a17ee)
![License: MIT](https://img.shields.io/badge/License-MIT-blue)

![The game window: the port on the left, a negotiation with the Assistant's hint in the middle, the communication log of FIPA messages on the right](assets/img/overview.png)

Port Command Genova is a single-player strategy game. The player is the Harbour Master of the port
of Genova: contracted ships arrive on schedule, walk-in ships negotiate their berth fee in plain
English, tugs bid for escort work in a Contract Net auction, and a Prolog rule base has the final
say on every binding decision.

The project combines two areas:

- **Multi-agent systems (Symbolic and Distributed AI).** A JADE 4.6.0 multi-agent system whose
  agents exchange FIPA-ACL messages and whose binding decisions are checked by 30 SWI-Prolog rules
  (through JPL 7).
- **Natural language processing.** A Prolog DCG grammar for negotiation moves, a Rasa OSS 3.6.21
  intent classifier as fallback, an OWL ontology that generates the Prolog facts of the port, and a
  small local language model (Phi-4-mini) that explains the Assistant's advice under a
  hallucination validator.

## Contents

- [Highlights](#highlights)
- [Key figures](#key-figures)
- [Architecture](#architecture)
- [Technology](#technology)
- [Getting started](#getting-started)
- [Playing the game](#playing-the-game)
- [Other ways to run it](#other-ways-to-run-it)
- [Tests](#tests)
- [Troubleshooting](#troubleshooting)
- [Repository layout](#repository-layout)
- [Design notes and limitations](#design-notes-and-limitations)
- [License](#license)

## Highlights

- **Rule-gated decisions.** Every binding order is checked by the Prolog rule base first. A refusal
  cites its rule, for example `[R7]`.
- **Grammar first, classifier second.** A Prolog DCG parses negotiation moves exactly. Rasa receives
  only what the grammar refuses, and a low-confidence result becomes a clarifying question instead
  of a guess.
- **A language model that never decides.** Phi-4-mini only rephrases the Assistant's advice. A
  validator checks every figure and name, and a failed check falls back to a fixed template.
- **A complete multi-agent system.** Ten fixed JADE agents and one agent per ship exchange FIPA-ACL
  messages, and tugs are hired through a Contract Net auction.
- **Transparent by design.** The communication log shows every message with its rule ids, and
  *Help > Rules* lists all 30 rules in plain words.

The interface is text-only on purpose: there is no map, because the game is about decisions, not
about steering ships.

## Key figures

| Item | Value |
|---|---|
| Agents | 10 fixed agents (Harbour Master, 2 Terminals, 4 Tugs, Customs, Weather, Assistant) plus one agent per ship |
| Prolog rules | 30 rules in 5 modules: compatibility, escort, weather, customs, priority |
| Grammar | Prolog DCG with a regression set of 208 cases |
| Intent classifier | Rasa DIET, weighted F1 of 0.90 on 100 held-out sentences |
| Automated tests | More than 3,200 (JUnit, PLUnit, pytest), with an 85% line-coverage gate on the non-GUI code |

## Architecture

![System architecture: the player's English goes through the language layer to the Harbour Master, which asks the Prolog rule base before it acts](assets/img/arch.png)

Ten long-lived agents (Harbour Master, two Terminals, four Tugs, Customs, Weather, Assistant) plus
one short-lived agent per vessel run in a single JADE Main Container. The **Harbour Master is the
hub and the player's proxy**: every binding decision it makes queries Prolog first. Prolog is a
**library, not an agent**: 30 rules in 5 modules, consulted through JPL from inside the agents'
behaviours, plus the DCG grammar that parses negotiation moves.

Typed English goes to the grammar first. What the grammar refuses goes to Rasa, and what Rasa is
not confident about becomes a clarifying question. The language model explains only the Assistant's
advice; the decisions of the rules are shown with fixed texts and rule ids. The Swing GUI never
touches an agent directly: it publishes and subscribes on an event bus.

## Technology

| Area | Technology |
|---|---|
| Language and build | Java 21, Gradle 8.10.2 (wrapper), Swing GUI |
| Multi-agent platform | JADE 4.6.0, FIPA-ACL messages |
| Rules and grammar | SWI-Prolog 10.0.2 through JPL 7 |
| Language understanding | Rasa OSS 3.6.21 (DIET classifier) |
| Ontology | OWL, converted to Prolog facts with Owlready2 |
| Language model | Phi-4-mini (ONNX, 4-bit, CPU) behind a small Flask service |
| Testing | JUnit 5, PLUnit, pytest, JaCoCo |

## Getting started

### Prerequisites

| Tool | Version | Note |
|---|---|---|
| JDK | **Temurin 21 (LTS)** | The Gradle toolchain pins 21; the `java` on your PATH may differ. |
| SWI-Prolog | **10.0.2** | Ships `jpl.jar` and the native JPL bridge. |
| Python | **3.10 _and_ 3.11** | Two virtual environments, see step 2. Not 3.12 or later. |

Set `SWI_HOME_DIR` to the SWI-Prolog install root and put its `bin/` on `PATH`. Windows needs this
so that the loader can resolve `jpl.dll` and its dependency `libswipl.dll`.

### Setup

**1. Add the JADE jar.** JADE is not published on Maven Central. Download `JADE-bin-4.6.0.zip` from
<https://jade.tilab.com/> and copy the `jade.jar` inside it to
`port-command-genova/lib/jade-4.6.0.jar`. The file is git-ignored.

**2. Create the two Python environments.** They are not interchangeable: Rasa 3.6.21 requires
Python below 3.11, and the ONNX runtime of the language-model service is installed only in the
3.11 environment.

```bash
py -3.10 -m venv nlp-python/.venv-rasa && nlp-python/.venv-rasa/Scripts/pip install -r nlp-python/requirements-rasa.txt
```

```bash
py -3.11 -m venv nlp-python/.venv && nlp-python/.venv/Scripts/pip install -r nlp-python/requirements-llm.txt
```

**3. Train the Rasa model.** This is done once and takes about 3 minutes on a CPU. The model is
git-ignored. On Windows, run the script in Git Bash.

```bash
bash nlp-python/train_rasa.sh
```

**4. Start the game** from the repository root. The launcher starts Rasa on port 5005, then the
language-model service on port 5006, then the game. It checks the health of each service and stops
all three when the window is closed or Ctrl-C is pressed.

Windows:

```bash
start.bat
```

Linux, macOS or Git Bash:

```bash
./start.sh
```

**5. Start with the tutorial.** The window opens on the **New Game** dialog. Pick **Tutorial - Calm
Morning**, press **Start** and follow the five steps. The tutorial can also be started directly with
`start.bat -Scenario tutorial` or `./start.sh --scenario tutorial`. **Free play** is the open-ended
game. The first start after a reboot can spend a few minutes loading the Rasa model; the console
prints `still loading rasa...` meanwhile.

### Optional: the language model

The game runs without it. If the weights are not on the machine, the launcher says so, starts
without the service, and the explanations fall back to a fixed template with the same figures. To
use the model, download the Phi-4-mini ONNX CPU-INT4 weights into
`%USERPROFILE%\.cache\port-command-genova\Phi-4-mini-instruct-onnx\`. The launcher detects them.

## Playing the game

**The window** has three columns of text under the top bar.

- **Left:** *Waiting for you* (the vessels that are negotiating, the one closest to leaving first)
  and the **Port** table: who holds each berth and until when, the berth queue and the tugs. A ship
  that has a berth but is not moving yet says why, with the rule that decided it, for example
  `waiting: customs inspection [R22,R24]` or `held (weather) [R15,R19]`.
- **Middle:** one chat tab per walk-in ship, with the offers of both sides and the buttons **Send**,
  **Hint**, **Accept** and **Reject**. A small `(DCG)` or `(Rasa 0.97)` after each message shows
  which parser read it. **Hint** asks the Assistant for advice, with the expected value and the
  rules behind it. With **autopilot** on (Settings), the Assistant negotiates for the player, and
  **Take over** gives the tab back.
- **Right:** the **communication log**: every FIPA message the Harbour Master sent or received,
  with filters and clickable rule ids such as `[R7]` that show the rule in plain words.

**The day and the score.** The top bar shows the day's profit against the target and a score out
of 100 (four parts of 25: money, walk-ins handled, safety and reputation). At midnight a window
shows the report of the day. A scenario is one day long; Free play runs for up to 30 days.

**Pace.** A Free play day takes 60 real minutes at x1. Switch to x2 or x4 from the top bar or with
Ctrl+1, Ctrl+2 and Ctrl+4, and set the day length (5 minutes to 2 hours) in Settings. **Esc**
pauses the game.

## Other ways to run it

Start directly in a scenario (`tutorial`, `busy_day` or `storm`):

```bash
./start.sh --scenario storm
```

Play all three scenarios without a window and check that all 10 FIPA performatives appear. The
command prints one table per scenario and exits with an error if a performative is missing:

```bash
cd port-command-genova && ./gradlew run --args="--smoke"
```

Stop Rasa and the language-model service if a launcher window was closed by force:

```bash
./stop.sh
```

## Tests

Java unit and integration tests, the Prolog tests and the coverage gate:

```bash
cd port-command-genova && ./gradlew check
```

Python tests:

```bash
nlp-python/.venv/Scripts/python -m pytest nlp-python
```

The NLP regression suites are **skipped**, not failed, when their service is down. Run them once
with Rasa and the language-model service running before relying on the NLP figures.

## Troubleshooting

- **`UnsatisfiedLinkError` or `jpl.dll` not found:** `%SWI_HOME_DIR%\bin` must be on `PATH`. After
  changing environment variables, run `./gradlew --stop` and try again.
- **Rasa fails to install:** it needs the Python **3.10** environment (`.venv-rasa`), not the 3.11
  one.
- **Port 1099 in use:** a JADE process from an earlier run is still alive. Close the stray `java`
  processes.
- **Rasa is slow on the first start:** loading the model can take a few minutes after a reboot.

## Repository layout

| Path | Content |
|---|---|
| `port-command-genova/` | The Java and Gradle project: agents, behaviours, Prolog rules and DCG grammar, ontology, GUI and tests. See its [README](port-command-genova/README.md). |
| `nlp-python/` | The Rasa project, the ontology converter and the language-model service. See its [README](nlp-python/README.md). |
| `DESIGN.md` | Five design decisions with their trade-offs, and the planned next steps. |
| `references.md` | The kind of source behind each of the 30 Prolog rules (R1 to R30). |
| `start.*`, `stop.*` | Launchers for Windows (`.bat`, `.ps1`) and for Linux and macOS (`.sh`). |
| `assets/img/` | The screenshots and diagrams used on this page and in `DESIGN.md`. |
| `LICENSE` | The MIT licence. |

## Design notes and limitations

[`DESIGN.md`](DESIGN.md) explains the five main design decisions and what each one costs. The main
limitations are:

- **Free-form English is only partly understood.** On a test set of 129 sentences, 57% of the
  sentences that should become a message did. The language layer is built to ask rather than to
  send a wrong offer.
- **The numbers in the rules are game values.** Wind and swell limits, berth sizes and tug counts
  are plausible, but they have not been checked against official port documents.
- **Everything runs on one machine.** All agents live in a single JADE container.

## License

Released under the [MIT License](LICENSE). JADE, SWI-Prolog, Rasa and Phi-4-mini are third-party
software and keep their own licences.
