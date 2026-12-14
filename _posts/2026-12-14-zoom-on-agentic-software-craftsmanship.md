---
layout: post
title: "Zoom on agentic software craftsmanship"
date: 2026-12-14
tags : Craft Tdd Kata Dojo Ai Agentic Agent Llm Contextengineering Harness Kentbeck Emilybache Extremeprogramming Softwareengineering Learning Zoomon
---

With agentic AI, developers write less code by hand, and the skills of a software engineer move. The software craftsmanship movement, with its practices (TDD, katas, coding dojos, ensemble programming, technical coaching), worked on quality in a way I find valuable. This page follows how that movement shifts in the era of agentic AI, mainly through its precursors.

A living page: the field is only starting, I will complete it over time (see Updates at the end).

Par le menu
* The starting point : the Samman Society statement
* Precursors to follow
* Talks
* Agentic katas and dojos already published
* Ideas to explore (my own, not tested)
* Updates

## The starting point : the Samman Society statement

The Samman Society, a group of technical coaches from Europe and North America, adopted a statement on agentic AI at its general assembly in October 2026. [https://sammancoaching.org/society/agentic_ai.html](https://sammancoaching.org/society/agentic_ai.html) · [archive](https://web.archive.org/web/20261214042343/https://sammancoaching.org/society/agentic_ai.html)

Emily Bache, who chairs the society, walks through it in her article of 10 December 2026. [https://coding-is-like-cooking.info/2026/12/agentic-ai-and-technical-coaching-samman-society-statement/](https://coding-is-like-cooking.info/2026/12/agentic-ai-and-technical-coaching-samman-society-statement/) · [archive](https://web.archive.org/web/20261214042355/https://coding-is-like-cooking.info/2026/12/agentic-ai-and-technical-coaching-samman-society-statement/)

What I keep from it :
* Human engineering expertise is still needed to get high-quality software. She rejects the narrative that "coding is solved": the question becomes where the engineering part of the job moved, now that we don't write code by hand.
* Practices that work for an individual can fail for the wider system: thousands of lines of pull request dumped on colleagues for review make one person feel productive while the team suffers. The other way round, one central coding harness for everybody can streamline the system but give poorer results to individuals who cannot adapt their tools.
* The classic practices are shaken :
  * ensemble working tends to fail when AI tools are included, because of the delay and the communication overload ;
  * code katas are too small to be a meaningful challenge when AI tools are available ;
  * learning hours don't work the way they used to ;
  * TDD changes significantly when a coding agent writes both the code and the tests.
* Each coach now teaches new practices from their own experience. A body of knowledge should emerge later, as it took some years for the XP and DevOps practices to settle.

## Precursors to follow

* ⭐ **Kent Beck** : creator of Extreme Programming and pioneer of TDD, he looks at what remains of XP when producing code becomes cheap. He calls it augmented coding, as opposed to vibe coding. His newsletter : [https://newsletter.kentbeck.com/](https://newsletter.kentbeck.com/) · [archive](https://web.archive.org/web/20261208100515/https://newsletter.kentbeck.com/)
  * *Augmented Coding: Beyond the Vibes* (June 2025) : a B+ Tree library in Rust and Python built with an AI kept under TDD discipline, catching design drift and refusing shortcuts such as disabled tests. [https://kentbeck.com/summaries/augmented-coding-beyond-the-vibes/](https://kentbeck.com/summaries/augmented-coding-beyond-the-vibes/) · [archive](https://web.archive.org/web/20261022113056/https://kentbeck.com/summaries/augmented-coding-beyond-the-vibes/)
  * *Augmented Coding: Coached by the Genie* (June 2025) : the work moves from implementation to design intent and judgment. [https://kentbeck.com/summaries/augmented-coding-coached-by-the-genie/](https://kentbeck.com/summaries/augmented-coding-coached-by-the-genie/) · [archive](https://web.archive.org/web/20260609180726/https://kentbeck.com/summaries/augmented-coding-coached-by-the-genie/)
  * *Genie Sessions: TCR Skill* (April 2026) : Test && Commit || Revert, with an agent skill that automates the revert and retry loop. [https://kentbeck.com/summaries/genie-sessions-tcr-skill/](https://kentbeck.com/summaries/genie-sessions-tcr-skill/) · [archive](https://web.archive.org/web/20260609172703/https://kentbeck.com/summaries/genie-sessions-tcr-skill/)
* ⭐ **Lada Kesseler** : the Augmented Coding Patterns, a catalog of patterns, anti-patterns and obstacles to work with coding agents, whatever the tool (64 patterns, 13 anti-patterns and 15 obstacles in December 2026, open to contributions). Probably the most directly usable base to build new craft workshops. [https://ai-coding-patterns.dev/](https://ai-coding-patterns.dev/) · [archive](https://web.archive.org/web/20261126185846/https://ai-coding-patterns.dev/) · sources [https://github.com/lexler/augmented-coding-patterns](https://github.com/lexler/augmented-coding-patterns) · [archive](https://web.archive.org/web/20260520145432/https://github.com/lexler/augmented-coding-patterns)
  * a few patterns : Chain of Small Steps, Knowledge Checkpoint, Focused Agent, Semantic Zoom, Feedback Flip, Phased Delivery ;
  * her hands-on session at Craft Conference 2026 : [https://craft-conf.com/2026/talk/lada-kesselers-hands-on](https://craft-conf.com/2026/talk/lada-kesselers-hands-on) · [archive](https://web.archive.org/web/20260312111133/https://craft-conf.com/2026/talk/lada-kesselers-hands-on)
  * O11ycast episode 87, with Ken Rimple and Jessica Kerr : [https://www.honeycomb.io/resources/podcasts/ep-87-augmented-coding-patterns-with-lada-kesseler](https://www.honeycomb.io/resources/podcasts/ep-87-augmented-coding-patterns-with-lada-kesseler) · [archive](https://web.archive.org/web/20260722133344/https://www.honeycomb.io/resources/podcasts/ep-87-augmented-coding-patterns-with-lada-kesseler)
* ⭐ **Emily Bache** : technical coach, author of the Samman method, she is working out how to teach these skills.
  * *The kind of training that actually works for learning agentic AI* (February 2026) : with Dave Farley's two concerns of software engineering, optimize for learning and manage complexity, still the same. Katas still teach the TDD mindset, but agentic skills are best learned with coaching in real production code. [https://coding-is-like-cooking.info/2026/02/the-kind-of-training-that-actually-works-for-learning-agentic-ai/](https://coding-is-like-cooking.info/2026/02/the-kind-of-training-that-actually-works-for-learning-agentic-ai/) · [archive](https://web.archive.org/web/20261205075547/https://coding-is-like-cooking.info/2026/02/the-kind-of-training-that-actually-works-for-learning-agentic-ai/)
  * *How to use Test-Driven Development with AI agents (without lowering code quality)* (November 2026) : TDD seen as Example Guided Development, with an interview of Marco Emrich and Ferdinand Ade. [https://coding-is-like-cooking.info/2026/11/how-to-use-test-driven-development-with-ai-agents-without-lowering-code-quality/](https://coding-is-like-cooking.info/2026/11/how-to-use-test-driven-development-with-ai-agents-without-lowering-code-quality/) · [archive](https://web.archive.org/web/20261112065940/https://coding-is-like-cooking.info/2026/11/how-to-use-test-driven-development-with-ai-agents-without-lowering-code-quality/)
* ⭐ **Birgitta Böckeler** : Distinguished Engineer at Thoughtworks. *Harness engineering for coding agent users* (2 April 2026) : Agent = Model + Harness ; guides that steer the agent before it acts (feedforward) and sensors that check its results (feedback), computational or inferential ; harnesses for maintainability, architecture fitness and behaviour. The skill is no longer only to follow the architecture rules, but to build an environment where they are understood and checked automatically. [https://martinfowler.com/articles/harness-engineering.html](https://martinfowler.com/articles/harness-engineering.html) · [archive](https://web.archive.org/web/20261210205157/https://martinfowler.com/articles/harness-engineering.html)
* **Marco Emrich and Ferdinand Ade** : EXACT Coding, EXample-guided, AI-Collaborative and Test-driven development, and a lab that measures it (see the katas below).
* **Llewellyn Falco** : Approval Tests, process files that turn a development process into a workflow an agent can run, contributor to the Augmented Coding Patterns. [https://approvaltests.com/](https://approvaltests.com/) · [archive](https://web.archive.org/web/20260813201746/https://approvaltests.com/)
* **Ivett Ördög** : augmented coding and technical coaching, contributor to the Augmented Coding Patterns. [https://ivettordog.com/](https://ivettordog.com/) · [archive](https://web.archive.org/web/20261004064448/https://ivettordog.com/)
* **Matt Wynne** : BDD and Example Mapping, which proves to be a very good input for an agent. [https://mattwynne.net/](https://mattwynne.net/) · [archive](https://web.archive.org/web/20260807145933/https://mattwynne.net/) · Example Mapping : [https://cucumber.io/blog/bdd/example-mapping-introduction/](https://cucumber.io/blog/bdd/example-mapping-introduction/) · [archive](https://web.archive.org/web/20261205060510/https://cucumber.io/blog/bdd/example-mapping-introduction/)
* **Daniel Terhorst-North** : with Matt Wynne, suggests calling TDD Example Guided Development. [https://dannorth.net/](https://dannorth.net/) · [archive](https://web.archive.org/web/20261206092058/https://dannorth.net/)
* **Jessica Kerr** : systems thinking, feedback loops and observability. [https://jessitron.com/](https://jessitron.com/) · [archive](https://web.archive.org/web/20261010120426/https://jessitron.com/)

## Talks

* **Llewellyn Falco : Process files, blueprints for agentic AI** (Craft Conference 2025) : how to turn a development process into a repeatable workflow run by an agent. [https://www.youtube.com/watch?v=MMqahx1PRQo](https://www.youtube.com/watch?v=MMqahx1PRQo) · [archive](https://web.archive.org/web/20251104183221/https://www.youtube.com/watch?v=MMqahx1PRQo)
* **Dave Farley : How to actually succeed with AI development** (Modern Software Engineering channel) : acceptance tests, TDD and evaluations with agents. [https://www.youtube.com/watch?v=JV7Wy6V-tgI](https://www.youtube.com/watch?v=JV7Wy6V-tgI) · [archive](https://web.archive.org/web/20261214042613/https://www.youtube.com/watch?v=JV7Wy6V-tgI)

## Agentic katas and dojos already published

The common idea : a FizzBuzz is still fine to learn TDD without AI, but not to learn how to steer an agent. Classic katas are too small and too well known by the models : the effort must move to another dimension of the problem.

**Agentic Katas, Peter van Onselen**

* Article *How I learnt to stop worrying and love agentic katas* (March 2026) : [https://www.petervanonselen.com/2026/03/05/learn-to-love-agentic-coding/](https://www.petervanonselen.com/2026/03/05/learn-to-love-agentic-coding/) · [archive](https://web.archive.org/web/20260511152559/https://www.petervanonselen.com/2026/03/05/learn-to-love-agentic-coding/)
* Repository, with a participant guide and a facilitator guide for 90 minutes sessions : [https://github.com/vanonselenp/agentic-katas](https://github.com/vanonselenp/agentic-katas) · [archive](https://web.archive.org/web/20261214042558/https://github.com/vanonselenp/agentic-katas)
* Four katas : Audio Transcriber, Background Remover, Meme Generator, Thumbnail Ranker ; each with deliberate ambiguity, a privacy constraint and an extra credit.
* The same loop for each kata : Explore → Plan → Set Up Context → Build → Verify.
* The key rule : no programming language or framework chosen before a conversation with the AI about the best approach. "The thing you build doesn't matter. The process you use to build it does."

**EXACT Coding and the Agentic Coding Lab, Marco Emrich and Ferdinand Ade**

* Workshop exercises : [https://github.com/marcoemrich/EXACT-Coding](https://github.com/marcoemrich/EXACT-Coding) · [archive](https://web.archive.org/web/20261214042633/https://github.com/marcoemrich/EXACT-Coding)
* The lab, a framework that compares agentic setups (workflows from vibe coding to TDD with specialized agents, models, prompt styles) on known katas and on new ones, not in the training data, with external acceptance tests : [https://github.com/marcoemrich/agentic_coding_lab](https://github.com/marcoemrich/agentic_coding_lab) · [archive](https://web.archive.org/web/20261214042643/https://github.com/marcoemrich/agentic_coding_lab)
* An example of result, on their Claim Office kata (insurance claims, with deliberate ambiguities) : with the rules in prose, Opus 4.7 passes about 21 to 29 % of the hidden acceptance tests ; with Example Mapping, 95 to 97 % (5 to 9 runs per cell). Their own kata and setups, not a general measure, but it shows the kata turned into an engineering lab. [https://marcoemrich.github.io/agentic_coding_lab/rq/RQ-prompt-correctness/](https://marcoemrich.github.io/agentic_coding_lab/rq/RQ-prompt-correctness/) · [archive](https://web.archive.org/web/20261214042700/https://marcoemrich.github.io/agentic_coding_lab/rq/RQ-prompt-correctness/)

**Coding dojo TDD vs Property Based Testing, Marco Emrich**

* Kata Pixel Art Scaler, in two sessions on the same problem : first TDD, then Property Based Testing, the agent helping to find the tests and the properties. TypeScript/Vitest and Java/JUnit/Maven setups. [https://github.com/marcoemrich/tdd-pbtdd-coding-dojo](https://github.com/marcoemrich/tdd-pbtdd-coding-dojo) · [archive](https://web.archive.org/web/20261214042711/https://github.com/marcoemrich/tdd-pbtdd-coding-dojo)
* The skill moves from writing a test to deciding what makes a relevant proof that a program is correct.

## Ideas to explore (my own, not tested)

My reading of the sources above, and leads I would like to try. Not practices recommended by the Samman Society nor by these authors.

**From writing code to steering its production**

* Writing code → steering how it is produced ; mastering the implementation → mastering design and validation ; writing tests → defining a validation strategy ; collaborating between developers → between humans and agents.
* The individual productivity paradox calls for older tools : systems thinking, theory of constraints, Lean software development, flow efficiency. The measure is not the amount of code produced but the collective ability to deliver quality software : lead time, rework, review time, defects.

**Emerging skills**

Context engineering, harness engineering, specification-driven development, agent orchestration, automated feedback loops, human in the loop at critical points, evaluation engineering, architecture fitness functions, guardrails.

**Classic katas with new rules**

Keep Gilded Rose, Tennis, Mars Rover, Bowling or Game of Life, but change the skill trained :
* FizzBuzz → specification kata : express an intent precisely ;
* Bowling → test quality kata : judge the relevance of tests (mutation testing) ;
* Gilded Rose → agentic legacy refactoring : characterization tests, small steps, controlled changes ;
* Mars Rover → context engineering kata : give the agent the context it needs ;
* Movie Rental → harness engineering kata : automate the architecture constraints ;
* Trivia → knowledge recovery kata : rebuild the knowledge of a legacy ;
* Game of Life → workflow experiment kata : compare ways of working.

A harness engineering kata in four rounds : vibe coding (only the functional request), prompt engineering (rules and constraints in the prompt), harness engineering (checks independent of the agent ; participants may not fix the business code, only the rules, architecture tests and environment), transfer (a new feature, a fresh agent, the same harness). The last retro question : did we improve the code, or our ability to produce good code ?

**From coding dojo to engineering lab**

* One problem and one hypothesis ; several strategies compared ; Hypothesize → Experiment → Evaluate instead of Red → Green → Refactor ; evaluate the code and the process.
* Keep the same model, problem, resources and budget, change only the practice studied, and repeat the runs : agents are non-deterministic.
* Keep exercises without AI to build technical judgment, especially for juniors : you cannot supervise a result you are unable to understand.

The kata of tomorrow is not necessarily a harder problem : it is an exercise where the AI cannot replace the human skill you want to train.

## Updates

* 2026-12-14 : first version, from the Samman Society statement and the first precursors.
