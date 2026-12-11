# Design decisions

This page explains five decisions that shape Port Command Genova: why I made each one and what it
costs.

![The architecture: the player's English goes through the language layer to the Harbour Master, which asks the Prolog rule base before it acts; the language model only explains](assets/img/arch.png)

## 1. Prolog runs inside the game, through JPL

**What.** One SWI-Prolog engine runs inside the Java process, through JPL. At start-up, before any
agent can decide, it loads seven files: the ontology facts, the negotiation grammar and the five
rule modules. Agents call it directly from their behaviours, through a small Java facade. Prolog is
a library, not an agent: it has no address and receives no messages.

**Why.** A question such as "may this ship use berth 2?" has a yes or no answer. It is not a
conversation, so a function call is simpler and faster than a message exchange. And the same
engine that parses the player's offer also checks whether the port may accept it.

**Trade-off.** The game needs a native SWI-Prolog install, and Windows must find `jpl.dll` and its
dependencies on `PATH`. All agents share one engine behind one lock, so their queries run one at a
time. A rule with a cut can also answer correctly for the way Java calls it and wrongly for another
way: `base_tugs(10000, 3)` succeeded until the last clause of R9 got its own guard.

## 2. The grammar first, Rasa second

**What.** Typed English goes to a Prolog DCG first. Only what the grammar refuses goes to Rasa. Rasa
must be at least 85% sure to route a sentence and 95% sure to accept or reject a deal; below that,
the player gets a question. An offer with a price has only one path, the grammar: a priced Rasa
intent always becomes a question.

**Why.** The grammar is strict. Its frame holds the exact numbers, and it passes all 208 cases of
its regression set, 58 of which it must refuse. Rasa covers many more ways of saying things, but it
gives only a label, some entities and a confidence that can be wrong. A wrong binding move cannot be
undone: a ship that leaves does not come back.

**Trade-off.** The game understands less free English. On the wild set (129 sentences written from
short task descriptions), 57.3% of the sentences that should become a message did, with 76.2%
precision, and 8 of the 19 unclear sentences still produced a message. Rasa alone scores a weighted
F1 of 0.904 on 100 held-out sentences. The grammar is written by hand and reads only English.

![A negotiation: each typed move is read by the grammar (DCG), and a move the rules refuse names its rule, R7](assets/img/dcg_r7.png)

## 3. The language model only rephrases, and a validator checks it

**What.** The Assistant decides with an expected-value formula over the ship's offer, the price band
and the rules. Phi-4-mini, a small model that runs locally on the CPU, only writes the "Why:" line
under the Hint. A validator checks that the text contains the decision's figures and invents no
numbers or names. If the check fails, or the model is slow or missing, the game shows a plain
template with the same figures.

**Why.** A small model can phrase an argument well, but I cannot trust it to decide or to keep its
numbers right. The game must also run without it.

**Trade-off.** The validator checks figures and names, not meaning. On the CPU an explanation takes
about 15 seconds, so the Hint shows its short line first and the model's line arrives under it.
18 of 20 hand-written recommendations and 50 of 50 recorded decisions passed the check. I tried
only one model.

## 4. One hub agent

**What.** Ten fixed JADE agents run the port, plus one agent per ship. The Harbour Master is the
hub: every game message has it as sender or receiver, and ships, tugs, terminals and customs never
write to each other. It is also the player's proxy. There is no player agent: the window publishes a
command on an event bus, and the Harbour Master turns it into a FIPA message, after Prolog agrees.

**Why.** The decisions stay in one place, so one agent asks Prolog before anything binding is sent.
The hub is also the natural place to record the communication log and to count the performatives
for the end-of-day report.

**Trade-off.** Everything waits on one agent, and the other agents cannot work out anything between
themselves. The tug auction runs through the hub too, and it is noisy when all tugs are busy: on the
busy day, 135 of the 441 messages were refusals.

![One berth request in the communication log: the hub grants the berth after R7, books the terminal, asks customs, and hires two tugs in a Contract Net](assets/img/commlog.png)

## 5. Tests as guards

**What.** The tests pin decisions, not only code. Each rule module has PLUnit tests (91 for the five
modules). The grammar has its 208-case regression set. One test asks the Prolog kernel for the
numbers that the rules' texts quote to the player. The wild set may produce at most 8 wrong binding
messages. The integration tests start real JADE agents and the real Prolog engine; in all, the
project has more than 3,200 tests.

**Why.** A multi-agent game has many moving parts and real timing. A change to one rule or one
threshold can break a negotiation far away, and a test makes that break loud.

**Trade-off.** The integration tests take about 31 minutes. The NLP tests skip when Rasa or the
model server is down, so a green run without them says less. And a test pins what I decided, not
whether it was right: the old text of R23 passed a test that checked its numbers against the
kernel, yet it promised an 80% chance of inspection for cargo that is always inspected.

## What I would do next

- Make the language layer understand more free English without binding more wrong moves: ask other
  students for a new wild set, and add Italian, the language of the port.
- Add a check of meaning to the validator, and compare Phi-4-mini with other small models on the
  same recorded decisions.
- Check the numbers in the rules (wind, swell, berth sizes, tug counts) against published sources.
- Negotiate the arrival time slot together with the price and the hours.
- Decide customs inspections from risk profiles and documents, and give each tug its own station.
- Move the agents to Jason and JaCaMo, connected through ChatBDI, so that real BDI agents replace the
  BDI-inspired behaviours, and use real ship positions from an AIS feed.
