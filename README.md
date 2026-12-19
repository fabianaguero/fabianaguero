# Fabián A. Agüero

**Staff GenAI Engineer & Tech Lead** · Buenos Aires, Argentina

[LinkedIn](https://www.linkedin.com/in/faguero/) · [Medium](https://medium.com/@faguero) · [Modern Ash](https://github.com/Modern-Ash) · [English version](https://github.com/fabianaguero/fabianaguero/blob/main/README.en.md)

Soy **Staff GenAI Engineer & Tech Lead**, con más de 25 años construyendo software crítico en banca, fintech y el sector público. Mi base es la ingeniería de software, la arquitectura de sistemas distribuidos, Java, Spring Boot y AWS. Actualmente estoy orientando mi carrera hacia el rol de **Forward Deployed Engineer (FDE)**, trabajando directamente con clientes y equipos de negocio para transformar problemas reales en soluciones tecnológicas de punta a punta, desde el descubrimiento hasta la puesta en producción. Integro agentes de IA al ciclo de desarrollo mediante **AI-SDLC, Spec-Driven Development y Harness Engineering**, combinando gobernanza, trazabilidad y automatización. Diseño soluciones de IA generativa, capacito equipos y desarrollo frameworks open source. Sigo disfrutando de lo que me llevó a esta profesión hace más de dos décadas: entender problemas, experimentar, escribir código y construir soluciones que funcionen en el mundo real.

**Explorar** · [Flujos con agentes](#flujos-con-agentes) · [Modernización](#modernizacion) · [Productos aplicados](#productos-aplicados) · [Tecnologías](#technology-stack)

<a name="flujos-con-agentes"></a>

## Flujos con agentes

Frameworks para llevar el trabajo con IA desde el descubrimiento hasta la entrega con gobernanza.

### F.I.E.L.D. · Ingeniería de IA junto al cliente

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**¿Cuándo está una solución de IA lista para pasar al siguiente paso?** En [F.I.E.L.D.](https://github.com/Modern-Ash/F.I.E.L.D.), la decisión se apoya en evidencia y tiene un responsable humano.

La CLI prepara un workspace para trabajar con el agente elegido. Sus cinco etapas —Frame, Investigate, Engineer, Launch y Deliver— guían desde el problema operativo hasta la prueba y la entrega. Cada etapa deja artefactos y handoffs para que el equipo pueda retomar el trabajo y decidir cómo seguir.

<p align="center">
  <a href="https://github.com/Modern-Ash/F.I.E.L.D."><img width="100%" src="https://raw.githubusercontent.com/Modern-Ash/F.I.E.L.D./4f5122cb3c0a77860d5ad07a2aea41803180f89f/assets/branding/field-banner.jpg" alt="F.I.E.L.D. y sus cinco etapas de trabajo con decisiones humanas" /></a>
</p>

**[Ver el proyecto](https://github.com/Modern-Ash/F.I.E.L.D.)** · [Instalación y uso](https://github.com/Modern-Ash/F.I.E.L.D.#quickstart) · [Explorar la documentación](https://github.com/Modern-Ash/F.I.E.L.D./blob/main/docs/site/README.md)

### Agora AI-SDLC · Entrega de software con agentes

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

[Agora AI-SDLC](https://github.com/Modern-Ash/agora-ai-sdlc) instala un flujo de desarrollo gobernado en un proyecto existente. Su CLI `aisdlc` guía el trabajo desde un issue, muestra el siguiente paso y registra evidencia, responsables y aprobaciones en Agora Core.

El equipo puede usar el asistente interactivo o consultar la salida estructurada desde CI y otras herramientas. Las decisiones que requieren aprobación siguen bajo control humano.

**[Explorar Agora AI-SDLC](https://github.com/Modern-Ash/agora-ai-sdlc)** · [Instalador](https://github.com/Modern-Ash/agora-ai-sdlc/blob/main/docs/installer.md) · [Arquitectura](https://github.com/Modern-Ash/agora-ai-sdlc/blob/main/docs/architecture.md)

<a name="modernizacion"></a>

## Modernización

Herramientas para evolucionar software crítico y conservar evidencia de su comportamiento.

### Renovatio · Modernización de sistemas legacy

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![COBOL](https://img.shields.io/badge/COBOL-005CA9?style=flat-square) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) ![OpenRewrite](https://img.shields.io/badge/OpenRewrite-425CC7?style=flat-square)

**¿Cómo migrar un sistema COBOL y comprobar que conserva su comportamiento?** [Renovatio](https://github.com/Modern-Ash/renovatio) transforma COBOL y JCL hacia Java con decisiones de arquitectura registradas, refactorizaciones verificadas y asistencia de un LLM para casos que requieren criterio.

En AWS CardDemo, el proyecto reporta 44 programas COBOL procesados y compilados en Java. Ocho cuentan con pruebas de equivalencia byte a byte frente a GnuCOBOL. [Ver el informe y sus límites](https://github.com/Modern-Ash/renovatio/blob/main/docs/reports/carddemo-coverage.md).

<p align="center">
  <a href="https://github.com/Modern-Ash/renovatio"><img width="100%" src="https://raw.githubusercontent.com/Modern-Ash/renovatio/2c557541828066dbd8e9c8c55d306416b6d36e07/docs/assets/renovatio-banner.png" alt="Renovatio" /></a>
</p>

**[Explorar Renovatio](https://github.com/Modern-Ash/renovatio)** · [Pruebas de equivalencia](https://github.com/Modern-Ash/renovatio#proof-aws-carddemo)

<a name="productos-aplicados"></a>

## Productos aplicados

Ejemplos de agentes, experiencias interactivas y software operativo en acción.

Cuando diseño un sistema con agentes, empiezo por una pregunta que se entiende muy bien en una mesa de truco. **¿Quién decide si una jugada es válida?**

### Dos modelos en una mesa de truco

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-222222?style=flat-square&logo=ollama&logoColor=white)

En [Truco Agora](https://github.com/Modern-Ash/truco-agora), el modelo elige qué jugar y el motor aplica las reglas. Si el agente propone una jugada inválida, el motor tiene una alternativa válida para que la partida siga. Así puedo cambiar de modelo y comparar estrategias sin tocar las reglas del juego.

[![Mesa de Truco Agora con un jugador humano, un agente y el historial de la partida](https://raw.githubusercontent.com/Modern-Ash/truco-agora/main/docs/images/mesa-escritorio.png)](https://www.youtube.com/watch?v=xWPHvVbSNQw)

**[▶ Ver a Llama 3.1 y Mistral 7B jugar con Ollama · 57 s](https://www.youtube.com/watch?v=xWPHvVbSNQw)** · [Leer el artículo](https://www.linkedin.com/pulse/la-innovaci%C3%B3n-est%C3%A1-en-que-ia-juegue-al-truco-fabian-a-aguero-r4drf/)

### Agorix · Aprender a programar con Ori

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

**¿Cuántos pasos necesita el zorro para llegar al planeta?** En *Camino recto*, la primera misión de [Agorix](https://github.com/Modern-Ash/agorix), los chicos cuentan casillas, arman un programa con bloques y lo ejecutan paso a paso.

Ori, el asistente de IA, sugiere avanzar cuatro casillas y explica por qué. Quien programa puede cambiar ese número, probar la idea y explicar qué pasó.

<p align="center">
  <a href="https://raw.githubusercontent.com/Modern-Ash/agorix/e552e4123f90240006bffc2de14803542b5ce515/apps/web/e2e/kids-age-palette.spec.ts-snapshots/band-9-12-linux.png"><img width="36%" src="https://raw.githubusercontent.com/Modern-Ash/agorix/e552e4123f90240006bffc2de14803542b5ce515/apps/web/e2e/kids-age-palette.spec.ts-snapshots/band-9-12-linux.png" alt="Mapa de Agorix con 12 misiones en cuatro mundos" /></a>
  <a href="https://raw.githubusercontent.com/Modern-Ash/agorix/e552e4123f90240006bffc2de14803542b5ce515/docs/product/evidence/1127/prod-0e10b7bc191f-mission-proposal.png"><img width="61%" src="https://raw.githubusercontent.com/Modern-Ash/agorix/e552e4123f90240006bffc2de14803542b5ce515/docs/product/evidence/1127/prod-0e10b7bc191f-mission-proposal.png" alt="Camino recto con el zorro, la meta y la propuesta de Ori en el editor de bloques" /></a>
</p>

**[▶ Probar Agorix](https://agorix.modern-ash.com/)** · [Ver el código](https://github.com/Modern-Ash/agorix) · [Enfoque pedagógico](https://github.com/Modern-Ash/agorix/blob/main/README.es.md)

### Maia · Escuchar el estado de un sistema

![Tauri](https://img.shields.io/badge/Tauri-FFC131?style=flat-square&logo=tauri&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**¿Podés detectar un cambio en un sistema sin mirar otro dashboard?** [Maia](https://github.com/fabianaguero/maia) es una aplicación de escritorio local-first que convierte señales técnicas en una mezcla musical. Elegís una pista o playlist y Maia incorpora señales de logs, repositorios y métricas para que puedas escuchar cambios mientras trabajás.

<p align="center">
  <a href="https://github.com/fabianaguero/maia/blob/main/site/public/assets/screenshots/library-home.png"><img width="36%" src="https://raw.githubusercontent.com/fabianaguero/maia/400923a57b7239a55cd2fe5a533cca332b6ad748/site/public/assets/screenshots/library-home.png" alt="Biblioteca local de Maia" /></a>
  <a href="https://github.com/fabianaguero/maia/blob/main/site/public/assets/screenshots/live-monitor.png"><img width="61%" src="https://raw.githubusercontent.com/fabianaguero/maia/400923a57b7239a55cd2fe5a533cca332b6ad748/site/public/assets/screenshots/live-monitor.png" alt="Monitor en vivo de Maia" /></a>
</p>

**[Explorar Maia](https://github.com/fabianaguero/maia)** · [Ver el monitor](https://github.com/fabianaguero/maia/blob/main/site/public/assets/screenshots/live-monitor.png) · [Arquitectura](https://github.com/fabianaguero/maia/blob/main/docs/architecture.md)

### Maitre · La operación de un restaurante

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**¿Cómo se coordina un servicio desde la reserva hasta el cobro?** [Maitre](https://github.com/Adayala/maitre) es una plataforma modular para restaurantes argentinos que conecta salón, reservas, pedidos, cocina, cuentas y pagos. Su diseño contempla múltiples marcas y sucursales, con requisitos locales de facturación.

El proyecto usa Spec-Driven Development para definir contratos verificables y guiar la implementación de las distintas aplicaciones de la operación.

<p align="center">
  <a href="https://github.com/Adayala/maitre"><img width="55%" src="https://raw.githubusercontent.com/Adayala/maitre/c3be49431b3331175868a849b12608974165d995/docs/assets/branding/maitre-logo.png" alt="Identidad visual de Maitre" /></a>
</p>

**[Explorar Maitre](https://github.com/Adayala/maitre)** · [Aplicación para clientes](https://maitre-customer.vercel.app) · [Arquitectura](https://github.com/Adayala/maitre/blob/main/docs/foundation/18-architecture-components-design-views.md)



## Más proyectos

[**BEST**](https://github.com/fabianaguero/best) · Una API en Spring Boot para firmar y verificar documentos digitales con hashes, sellos de tiempo, códigos QR y almacenamiento en AWS.

<a name="technology-stack"></a>

## Tecnologías con las que trabajo

- **Backend** · Java 17, Spring Boot, Python, FastAPI, PostgreSQL
- **IA y agentes** · Amazon Bedrock, LangChain4j, Ollama, RAG, MCP
- **Infraestructura y calidad** · AWS, Terraform, Docker, Kubernetes, OpenShift, GitHub Actions, SonarQube
- **Blockchain empresarial** · Hyperledger Fabric
