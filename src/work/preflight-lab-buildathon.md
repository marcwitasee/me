---
layout: project.njk
title: "Preflight Lab: crash-testing an A/B test before you run it"
summary: "A week-long build for the Fireworks AI Ultra-fast Buildathon: a chat agent that turns a plain-English experiment idea into simulations, shows which test design survives when users affect each other, and lets a red-team agent try to break the recommendation."
type: independent
org: Fireworks AI Ultra-fast Buildathon · built with Mayarak Quintero
role: Engineering lead, building with AI coding assistants
dates: "December 2026"
order: 0.5  # newest project; sorts ahead of order 1
featured: true
highlight: "Picked the right test design in 14 of 17 scenarios, against 11 for a plain LLM and 9 for a standard power calculator."
technologies: ["Fireworks Nexus", "Multi-agent workflows", "Monte Carlo simulation", "Experiment design", "Evals", "Streamlit", "Python", "statsmodels"]
metrics:
  - { value: "82%", label: "right test design across 17 hand-labeled scenarios, vs 65% for a plain LLM" }
  - { value: "4", label: "test designs crash-tested against 4 failure modes, each across a range of severities" }
  - { value: "1 week", label: "from first commit to submission, two builders in separate shifts" }
links:
  - { label: "Try the live app", url: "https://preflightlab.streamlit.app/" }
  - { label: "Code and benchmark reports on GitHub", url: "https://github.com/marcwitasee/experiment-flight-simulator" }
---

<p class="note"><strong>A buildathon project.</strong> Built in seven days (Dec 14–20, 2026) for the Fireworks AI Ultra-fast Buildathon, Indie track, with Mayarak Quintero. She was stats lead and brought the experimentation expertise. I was engineering lead.</p>

## The problem

Standard power calculators assume your users are independent. Often they aren't. Couriers are shared across a delivery marketplace, teammates share SaaS seats, and a geo campaign reaches whole cities. When treated users affect control users, a clean-looking A/B test can return the wrong answer after weeks of traffic. Large companies have experimentation teams to catch this. Small and mid-size teams usually have no cheap way to check before they commit.

We wanted a tool that answers one question up front: **will this test design give me a trustworthy answer, and if not, which one will?**

## What we built

Preflight Lab is a "flight simulator" for experiments. You describe the test in plain English, and a chain of agents and plain code does the rest:

- **Intake:** a chat agent asks for the facts it needs (the change, the metric, traffic, what users share, the finest level the change can be assigned at) and confirms the setup. It never picks a design for you.
- **Plan:** a model picks candidate designs and likely failure modes from a validated library, with a reason for each. Plain code checks every choice and falls back to fixed rules if the model call fails.
- **Simulate:** each design runs 200 times against each failure mode, swept across a range of severities: users influencing each other (spillover), peeking at results early, effects that linger (carryover), and uneven group sizes (sample ratio mismatch). The designs are a user-level A/B test, a switchback, a geo (cluster) test and CUPED.
- **Recommend:** a plain-language card names the design that holds up, explains why with the key number, and lists the remaining risks. A second model checks the card against the same rules before you see it.
- **Red team:** an agent writes new failure scenarios as Python code, which are validated and simulated against every design. If one breaks the recommendation, the app suggests a design that survives it, or says that none does.

The guiding rule was **the model extracts, the code decides.** The LLM fills a fixed schema and writes the explanation. The statistics, validation and verdicts are ordinary, tested code. Every agent step ran through Fireworks Nexus, which routes each request to a model based on how hard it is, and a routing log shows which model ran each step and what it cost in time and tokens.

## How we worked

Our shifts never overlapped, so we coordinated in writing: a shared interface contract for the simulation engine, a handoff note at the end of every shift, and short decision records. Mayarak owned the statistics (designs, failure modes, the Monte Carlo engine and the answer keys). I owned the repo and CI, the Nexus integration, the agent layer, the Streamlit app, deployment and the evaluation harnesses. Three layers of tests ran on every push: statistical checks on each design and failure combination, the agent's answers on five golden questions, and an end-to-end run in the deployed app.

## How we tested it

We wrote 17 experiment scenarios with a labeled answer key: the right design and the main risk to flag. Each scenario ran through three approaches: a standard power calculator, which always recommends a user-level test; a plain LLM given only the question; and the full Preflight Lab pipeline. A decision counted as wrong if the design was wrong or the main risk was missed.

| Approach | Right design | Wrong decisions |
| --- | --- | --- |
| Standard power calculator | 9 of 17 (53%) | 14 of 17 |
| Plain LLM, question only | 11 of 17 (65%) | **7 of 17** |
| **Preflight Lab** | **14 of 17 (82%)** | 8 of 17 |

- **The first full run lost to the plain LLM.** On day five, Preflight Lab made 9 wrong calls to the plain LLM's 7. We spent the last two days working through the misses, and by the final run it had the most right designs of the three, though still one more wrong call than the plain LLM.
- **It picks the right design most often, but the plain LLM still names the main risk more often.** Our plan step sometimes added risks without a reason or missed a wrong metric, and one safety-net card picked the right design but dropped its key warning. We didn't close that gap before the deadline.
- **On five real published experiments we held out, it tied the plain LLM.** Mayarak locked the answer keys for cases from Airbnb, DoorDash, LinkedIn, Bing and Upworthy before any run, and we ran them once. Both approaches picked the right design in all five.

## What I'd do differently

- **Build the benchmark on day one.** We started it on day five, and it was the most useful thing we did all week.
- **Make every fallback keep the key warning.** A safety net that drops the main risk can be worse than an error.
- **Measure speed directly.** Fast models changed how quickly we could iterate, but we never ran a controlled comparison against standard speed.
