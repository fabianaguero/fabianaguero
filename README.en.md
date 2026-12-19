# Fabián A. Agüero

**Staff GenAI Engineer & Tech Lead** · Buenos Aires, Argentina

[LinkedIn](https://www.linkedin.com/in/faguero/) · [Medium](https://medium.com/@faguero) · [Modern Ash](https://github.com/Modern-Ash) · [Versión en español](https://github.com/fabianaguero)

I'm a **Staff GenAI Engineer & Tech Lead** with more than 25 years of experience building mission-critical software in banking, fintech and the public sector. My foundation is software engineering, distributed systems architecture, Java, Spring Boot and AWS. I'm now directing my career toward the **Forward Deployed Engineer (FDE)** role, working directly with clients and business teams to turn real problems into end-to-end technology solutions, from discovery through production deployment. I integrate AI agents into the software development lifecycle through **AI-SDLC, Spec-Driven Development and Harness Engineering**, combining governance, traceability and automation. I design generative AI solutions, train teams and develop open-source frameworks. I still enjoy what drew me to this profession more than two decades ago: understanding problems, experimenting, writing code and building solutions that work in the real world.

**Explore** · [Agent workflows](#agent-workflows) · [Modernization](#modernization) · [Applied products](#applied-products) · [Technology stack](#technology-stack)

<a name="agent-workflows"></a>

## Agent workflows

Frameworks for taking AI-assisted work from discovery to governed delivery.

### F.I.E.L.D. · Forward-deployed AI engineering

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**When is an AI solution ready to move forward?** In [F.I.E.L.D.](https://github.com/Modern-Ash/F.I.E.L.D.), evidence informs the decision and a named person owns it.

The CLI sets up a workspace for the agent you choose. Five stages —Frame, Investigate, Engineer, Launch and Deliver— guide the work from the operational problem through testing and delivery. Each stage records artifacts and handoffs so the team can pick up the work and decide what comes next.

<p align="center">
  <a href="https://github.com/Modern-Ash/F.I.E.L.D."><img width="100%" src="https://raw.githubusercontent.com/Modern-Ash/F.I.E.L.D./4f5122cb3c0a77860d5ad07a2aea41803180f89f/assets/branding/field-banner.jpg" alt="F.I.E.L.D. and its five stages with human decision gates" /></a>
</p>

**[Explore the project](https://github.com/Modern-Ash/F.I.E.L.D.)** · [Install and use](https://github.com/Modern-Ash/F.I.E.L.D.#quickstart) · [Explore the documentation](https://github.com/Modern-Ash/F.I.E.L.D./blob/main/docs/site/README.md)

### Agora AI-SDLC · Software delivery with agents

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

[Agora AI-SDLC](https://github.com/Modern-Ash/agora-ai-sdlc) installs a governed development workflow in an existing project. Its `aisdlc` CLI guides work from an issue, shows the next step and records evidence, owners and approvals in Agora Core.

Teams can use the interactive wizard or consume structured output from CI and other tools. Decisions requiring approval remain under human control.

**[Explore Agora AI-SDLC](https://github.com/Modern-Ash/agora-ai-sdlc)** · [Installer](https://github.com/Modern-Ash/agora-ai-sdlc/blob/main/docs/installer.md) · [Architecture](https://github.com/Modern-Ash/agora-ai-sdlc/blob/main/docs/architecture.md)

<a name="modernization"></a>

## Modernization

Tools for evolving critical software while preserving evidence of its behavior.

### Renovatio · Legacy modernization

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![COBOL](https://img.shields.io/badge/COBOL-005CA9?style=flat-square) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) ![OpenRewrite](https://img.shields.io/badge/OpenRewrite-425CC7?style=flat-square)

**How do you migrate a COBOL system and check that it preserves its behavior?** [Renovatio](https://github.com/Modern-Ash/renovatio) transforms COBOL and JCL toward Java with recorded architecture decisions, verified refactoring and LLM assistance for cases that need judgment.

On AWS CardDemo, the project reports 44 COBOL programs processed and compiled in Java. Eight have byte-for-byte equivalence tests against GnuCOBOL. [Read the report and its limitations](https://github.com/Modern-Ash/renovatio/blob/main/docs/reports/carddemo-coverage.md).

<p align="center">
  <a href="https://github.com/Modern-Ash/renovatio"><img width="100%" src="https://raw.githubusercontent.com/Modern-Ash/renovatio/2c557541828066dbd8e9c8c55d306416b6d36e07/docs/assets/renovatio-banner.png" alt="Renovatio" /></a>
</p>

**[Explore Renovatio](https://github.com/Modern-Ash/renovatio)** · [Equivalence testing](https://github.com/Modern-Ash/renovatio#proof-aws-carddemo)

<a name="applied-products"></a>

## Applied products

Examples of agents, interactive experiences and operational software in practice.

When I design a system with agents, I start with a question that's easy to illustrate with Truco, an Argentine card game. **Who decides whether a move is legal?**

### Two language models at the card table

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-222222?style=flat-square&logo=ollama&logoColor=white)

In [Truco Agora](https://github.com/Modern-Ash/truco-agora), the model picks a move and the game engine enforces the rules. If the agent proposes an illegal move, the engine has a legal fallback. That lets me swap models and compare strategies while keeping the rules fixed.

[![Truco Agora showing a human player, an AI opponent and the match history](https://raw.githubusercontent.com/Modern-Ash/truco-agora/main/docs/images/mesa-escritorio.png)](https://www.youtube.com/watch?v=xWPHvVbSNQw)

**[▶ Watch Llama 3.1 and Mistral 7B play locally with Ollama · 57 s](https://www.youtube.com/watch?v=xWPHvVbSNQw)** · [Read the article in Spanish](https://www.linkedin.com/pulse/la-innovaci%C3%B3n-est%C3%A1-en-que-ia-juegue-al-truco-fabian-a-aguero-r4drf/)

### Agorix · Learning to code with Ori

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

**How many steps does the fox need to reach the planet?** In *Camino recto* (Straight Ahead), the first [Agorix](https://github.com/Modern-Ash/agorix) mission, kids count squares, build a program with blocks and run it one step at a time.

Ori, the AI assistant, suggests moving four squares and explains why. Kids can change that number, test the idea and explain what happened.

<p align="center">
  <a href="https://raw.githubusercontent.com/Modern-Ash/agorix/e552e4123f90240006bffc2de14803542b5ce515/apps/web/e2e/kids-age-palette.spec.ts-snapshots/band-9-12-linux.png"><img width="36%" src="https://raw.githubusercontent.com/Modern-Ash/agorix/e552e4123f90240006bffc2de14803542b5ce515/apps/web/e2e/kids-age-palette.spec.ts-snapshots/band-9-12-linux.png" alt="Agorix map with 12 missions across four worlds" /></a>
  <a href="https://raw.githubusercontent.com/Modern-Ash/agorix/e552e4123f90240006bffc2de14803542b5ce515/docs/product/evidence/1127/prod-0e10b7bc191f-mission-proposal.png"><img width="61%" src="https://raw.githubusercontent.com/Modern-Ash/agorix/e552e4123f90240006bffc2de14803542b5ce515/docs/product/evidence/1127/prod-0e10b7bc191f-mission-proposal.png" alt="The fox, the target and Ori’s suggested change in the block editor" /></a>
</p>

**[▶ Try Agorix](https://agorix.modern-ash.com/)** · [Explore the code](https://github.com/Modern-Ash/agorix) · [Learning approach](https://github.com/Modern-Ash/agorix/blob/main/README.md)

### Maia · Hear what your systems are doing

![Tauri](https://img.shields.io/badge/Tauri-FFC131?style=flat-square&logo=tauri&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Can you notice a change in a system without opening another dashboard?** [Maia](https://github.com/fabianaguero/maia) is a local-first desktop app that turns technical signals into a musical mix. Choose a track or playlist and Maia adds signals from logs, repositories and metrics so you can hear changes while you work.

<p align="center">
  <a href="https://github.com/fabianaguero/maia/blob/main/site/public/assets/screenshots/library-home.png"><img width="36%" src="https://raw.githubusercontent.com/fabianaguero/maia/400923a57b7239a55cd2fe5a533cca332b6ad748/site/public/assets/screenshots/library-home.png" alt="Maia's local library" /></a>
  <a href="https://github.com/fabianaguero/maia/blob/main/site/public/assets/screenshots/live-monitor.png"><img width="61%" src="https://raw.githubusercontent.com/fabianaguero/maia/400923a57b7239a55cd2fe5a533cca332b6ad748/site/public/assets/screenshots/live-monitor.png" alt="Maia's live monitor" /></a>
</p>

**[Explore Maia](https://github.com/fabianaguero/maia)** · [View the live monitor](https://github.com/fabianaguero/maia/blob/main/site/public/assets/screenshots/live-monitor.png) · [Architecture](https://github.com/fabianaguero/maia/blob/main/docs/architecture.md)

### Maitre · Restaurant operations

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**How do you coordinate service from reservation to payment?** [Maitre](https://github.com/Adayala/maitre) is a modular platform for Argentine restaurants that connects front-of-house, reservations, orders, kitchen, bills and payments. Its design supports multiple brands and locations, including local invoicing requirements.

The project uses Spec-Driven Development to define verifiable contracts and guide implementation across the operational apps.

<p align="center">
  <a href="https://github.com/Adayala/maitre"><img width="55%" src="https://raw.githubusercontent.com/Adayala/maitre/c3be49431b3331175868a849b12608974165d995/docs/assets/branding/maitre-logo.png" alt="Maitre brand logo" /></a>
</p>

**[Explore Maitre](https://github.com/Adayala/maitre)** · [Customer app](https://maitre-customer.vercel.app) · [Architecture](https://github.com/Adayala/maitre/blob/main/docs/foundation/18-architecture-components-design-views.md)



## More projects

[**BEST**](https://github.com/fabianaguero/best) · A Spring Boot API for signing and verifying digital documents using hashes, timestamps, QR codes and AWS storage.

<a name="technology-stack"></a>

## Technologies I work with

- **Backend** · Java 17, Spring Boot, Python, FastAPI, PostgreSQL
- **AI and agents** · Amazon Bedrock, LangChain4j, Ollama, RAG, MCP
- **Infrastructure and quality** · AWS, Terraform, Docker, Kubernetes, OpenShift, GitHub Actions, SonarQube
- **Enterprise blockchain** · Hyperledger Fabric
