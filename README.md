# Skills de 233 Academy · IA + Product Management

> ### 🧭 Del problema del cliente a la spec — con criterio.

[![Comunidad en WhatsApp gratis](https://img.shields.io/badge/Comunidad-WhatsApp%20gratis-25D366.svg)](https://api.whatsapp.com/send/?phone=34684724916&text=Hola%2C+quiero+unirme+a+la+comunidad&type=phone_number&app_absent=0)
[![Newsletter](https://img.shields.io/badge/Newsletter-javiergarzas.com-1a73e8.svg)](https://www.javiergarzas.com)
[![233 Academy](https://img.shields.io/badge/Formaci%C3%B3n-233%20Academy-ff6a00.svg)](https://233academy.com)
[![Skills](https://img.shields.io/badge/Skills-16-2ea44f.svg)](#skills-disponibles)
[![Método E2AD](https://img.shields.io/badge/M%C3%A9todo-E2AD-blueviolet.svg)](skills/cuando-usar-ia-metodo-e2ad/)
[![Licencia: CC BY 4.0](https://img.shields.io/badge/Licencia-CC%20BY%204.0-lightgrey.svg)](LICENSE)

Colección de **16 skills para agentes de IA** (Claude, y compatibles) creadas por **[Javier Garzás](https://www.javiergarzas.com/) — 233 Academy** y compartidas de forma abierta con la comunidad.

Cada skill encapsula una forma de trabajar probada y con criterio profesional, para que el agente no te devuelva un resultado genérico, sino uno que sigue un método real. Juntas forman **un método de producto de punta a punta: del riesgo a la spec.**

> ### 💬 Únete gratis a la comunidad
> **👉 [Entra al grupo de WhatsApp (gratis)](https://api.whatsapp.com/send/?phone=34684724916&text=Hola%2C+quiero+unirme+a+la+comunidad&type=phone_number&app_absent=0)** — la forma más directa de estar dentro.
> ✉️ Suscríbete a la **[newsletter semanal de Javier Garzás](https://www.javiergarzas.com)** · 🎓 Fórmate en **[233 Academy](https://233academy.com)**.

---

## ⭐ El método E2AD: la IA como último recurso, no el primero

El corazón de este repo es **E2AD**, el método propio de Javier Garzás (capítulo 16 de su libro *Irremplazable en la era de la IA*) para no caer en el _"IA por el simple hecho de usar IA"_:

> **Antes de llevar nada a la IA, pásalo por cuatro filtros, en orden:**
> **E**liminar · **A**gilizar · **A**utomatizar · **D**elegar

Lo que no aporta valor se elimina; lo que tiene pasos de más se agiliza; solo se automatiza (con o sin IA) lo que pasa el **semáforo** (procedimentable · se hace muchas veces · lleva tiempo, de 1 a 5); y lo que queda se delega. Automatizar un desperdicio es fabricar basura más rápido.

👉 **[Abrir la skill `cuando-usar-ia-metodo-e2ad`](skills/cuando-usar-ia-metodo-e2ad/)**

---

## Cómo encajan: del riesgo a la spec

Las skills no son piezas sueltas: cubren el recorrido completo de una decisión de producto, desde _"¿esto siquiera merece IA?"_ hasta la especificación lista para construir.

```mermaid
flowchart TD
    LC["💡 crear-lean-canvas<br/>Modelo de negocio en 1 página"]
    IN["🚀 facilitar-inception-agil<br/>Alinear el arranque del proyecto"]
    OK["📈 crear-y-revisar-okrs<br/>Fijar los resultados (OKRs)"]
    A["🚪 cuando-usar-ia-metodo-e2ad<br/>¿Toca IA? Método E2AD"]
    T["🌳 arbol-oportunidad-solucion<br/>Estructurar el discovery"]
    P["🎯 priorizar-funcionalidades<br/>¿En qué trabajar primero?"]
    B["✅ validar-idea-antes-de-construir<br/>¿Merece construirse?"]
    R["🗓️ planificacion-roadmap<br/>Secuenciar en releases"]
    C["🗺️ mapa-viaje-cliente<br/>¿Dónde duele la experiencia?"]
    D["📊 mapa-de-historias-usuario<br/>¿Qué construir y en qué orden?"]
    G["✂️ division-de-historias-usuario<br/>¿Es demasiado grande? Divídela"]
    E["📝 crear-historias-de-usuario<br/>Cada historia, lista para el sprint"]
    F["📐 crear-spec-sdd<br/>Spec para que la IA lo construya"]
    LC -.-> A
    IN -.-> A
    OK -.-> T
    OK -.-> R
    A --> T --> P --> B --> R --> C --> D --> G --> E --> F
```

**Punto de partida** (arranque): `crear-lean-canvas` — el modelo de negocio en una página · `facilitar-inception-agil` — alinear a los stakeholders al iniciar el proyecto.
**Estrategia** (metas): `crear-y-revisar-okrs` — fija los resultados que persiguen el discovery y el roadmap.
**Decidir y descubrir** (¿qué problema, debo hacerlo?): `E2AD` → `arbol-oportunidad-solucion` → `priorizar` → `validar-idea`.
**Planificar** (¿en qué orden?): `planificacion-roadmap`.
**Diseñar y especificar** (hacerlo bien): `mapa-viaje-cliente` → `mapa-de-historias-usuario` → `division-de-historias-usuario` → `crear-historias-de-usuario` → `crear-spec-sdd`.

No hace falta usarlas en orden: cada una vale por sí sola. El flujo solo muestra cómo se apoyan entre ellas.

> 🧩 **Aparte del flujo:** dos skills **complementarias** operan a nivel de **equipos y organización**, no de feature, por eso no aparecen en esta línea: [`diseno-organizacional-agil`](skills/diseno-organizacional-agil/) (estructura y topología de equipos, unFix + Team Topologies) y [`management-3-0-y-equipos-agiles`](skills/management-3-0-y-equipos-agiles/) (liderazgo y motivación, Management 3.0).

---

## ¿Qué es una skill?

Una skill es una carpeta con un fichero `SKILL.md`: instrucciones que le enseñan al agente **cómo hacer bien una tarea concreta** (con su método, sus pasos, su plantilla y sus antipatrones). Cuando la tienes instalada, el agente la activa sola en cuanto detecta que la tarea encaja con su descripción.

♻️ **Son portables — no es solo para Claude.** El `SKILL.md` es Markdown plano: su método sirve con **cualquier IA** (Claude, ChatGPT/Codex, Gemini, Cursor, Copilot…), pegándolo como contexto. Y lo que producen —por ejemplo un `spec.md`— es **agnóstico de herramienta**: lo usas con el agente de coding que quieras, hoy o dentro de un año. Nada de _lado oscuro_ del vendor lock-in.

---

## Skills disponibles

| Skill | Qué hace |
|-------|----------|
| [`crear-lean-canvas`](skills/crear-lean-canvas/) | Guía **paso a paso, en conversación**, para construir un **Lean Canvas** (Ash Maurya): rellena los 9 bloques uno a uno con preguntas y ejemplos, y entrega el lienzo completo. El punto de partida cuando arrancas un negocio o producto nuevo y quieres su modelo en una página. |
| [`facilitar-inception-agil`](skills/facilitar-inception-agil/) | Facilita un **taller de Inception Ágil** paso a paso (basado en *The Agile Samurai* con adaptaciones de Javier Garzás): 9 subtalleres —por qué estamos aquí, elevator pitch, la caja, lista de NO, concepto, los vecinos, qué nos quita el sueño, tamaño y sesión de sinceridad— para alinear a los stakeholders al arrancar un proyecto. |
| [`crear-y-revisar-okrs`](skills/crear-y-revisar-okrs/) | Asistente de **OKRs** con el método probado de Javier Garzás: **crea** un OKR (desde visión/misión/estrategia y el reto del trimestre), lo **revisa** con checklist, o **resuelve dudas**. Objetivo cualitativo + máx. 3 KR que son outcomes de impacto (no tareas ni KPIs), con 3 métodos de medición (Radical Focus, Google/Doerr, Lamorte). |
| [`cuando-usar-ia-metodo-e2ad`](skills/cuando-usar-ia-metodo-e2ad/) ⭐ | Decide **cuándo usar IA (y cuándo no)** con el método propio **E2AD** (Eliminar · Agilizar · Automatizar · Delegar): la IA como último recurso. Incluye el semáforo de automatización, lo que no se le da a la IA y los principios de estrategia de IA de referentes del sector. Contra el "IA por el simple hecho de usar IA". |
| [`arbol-oportunidad-solucion`](skills/arbol-oportunidad-solucion/) | Construye un **Árbol de Oportunidad-Solución** (OST de Teresa Torres) que conecta un resultado deseado con oportunidades del cliente, soluciones candidatas y experimentos. Para estructurar el discovery y no saltar directo a la solución. Prioriza problemas, no funcionalidades. |
| [`priorizar-funcionalidades`](skills/priorizar-funcionalidades/) | Prioriza un **backlog de ideas** por impacto, esfuerzo, riesgo y alineación estratégica, y devuelve las **5 principales** con justificación, trade-offs y qué se despriorizó. Usa marcos probados (Opportunity Score de Dan Olsen, ICE, RICE). Para decidir en qué trabajar primero con criterio, no por quién grita más. |
| [`validar-idea-antes-de-construir`](skills/validar-idea-antes-de-construir/) | Convierte una idea o iniciativa en una **hipótesis testeable** (si/entonces): acción, persona y resultado esperado, más los experimentos ligeros para validarla y las medidas de éxito **antes de construir**. Trata las iniciativas como apuestas con criterios de cierre, no como promesas. |
| [`planificacion-roadmap`](skills/planificacion-roadmap/) | Convierte la estrategia en un **roadmap orientado a resultados**: reúne entradas, define épicas como hipótesis, prioriza, secuencia en releases (Now/Next/Later) y alinea a stakeholders. Un workflow de 5 fases contra el roadmap "fábrica de funcionalidades". Orquesta `priorizar-funcionalidades` y `validar-idea-antes-de-construir`. |
| [`mapa-viaje-cliente`](skills/mapa-viaje-cliente/) | Crea un **mapa del viaje del cliente** de principio a fin: etapas, puntos de contacto, acciones, emociones, puntos de dolor y oportunidades, más los momentos críticos (momento ajá, momentos de la verdad, churn) y las mejoras priorizadas. Para encontrar dónde se rompe la experiencia y mejorar conversión y retención. |
| [`mapa-de-historias-usuario`](skills/mapa-de-historias-usuario/) | Crea un **mapa de historias de usuario** (user story mapping de Jeff Patton): columna vertebral de actividades → pasos → tareas, con líneas de release que separan el MVP de lo que viene después. Para construir entendimiento compartido y priorizar el backlog en torno al viaje del usuario. |
| [`division-de-historias-usuario`](skills/division-de-historias-usuario/) | Divide una **historia o épica demasiado grande** en historias más pequeñas, verticales y entregables de forma independiente, con los 8 patrones de división probados (flujo, reglas, datos, criterios de aceptación, esfuerzo, dependencias, DevOps y actos de descubrimiento). Para bajar el tamaño de lote, reducir riesgo y mantener el flujo. |
| [`crear-historias-de-usuario`](skills/crear-historias-de-usuario/) | Aterriza **una única historia de usuario** hasta dejarla lista para que un equipo la coja en un sprint: story statement, criterios de aceptación en Gherkin (happy path + errores), Definition of Ready, Definition of Done, scope, dependencias y validación INVEST. |
| [`crear-spec-sdd`](skills/crear-spec-sdd/) | Convierte una idea de feature en un `spec.md` completo listo para **SDD (Spec-Driven Development)**, siguiendo el estándar de GitHub Spec Kit: historias priorizadas con criterios de aceptación en Gherkin, requisitos funcionales, entidades, criterios de éxito medibles y suposiciones. |
| [`que-hemos-entregado`](skills/que-hemos-entregado/) | Lee el **repo de un periodo** (pull requests mergeados, commits en `main`, issues cerrados y versiones) y separa lo que está **en curso**, **en `main`** y **publicado**, con la **prueba** de cada punto (pull request, commit o versión). Entrega **release notes para clientes**, un **resumen para dirección** y la respuesta a **«¿esto ya está publicado?»**. Solo lee: nunca toca el repo. Contra confundir «hecho» con «lo tiene el cliente». |
| [`diseno-organizacional-agil`](skills/diseno-organizacional-agil/) 🧩 | *(Complementaria — nivel organización.)* Diseña y diagnostica tus **equipos** con **unFix + Team Topologies**: clasifica cada equipo (Value Stream, Platform, Facilitation o Capability Crew) con un workflow de preguntas y lo dibuja en Mermaid con colores, y resuelve problemas de equipos (manzana podrida, estancamiento, aislamiento, equipo demasiado grande) con Dynamic Reteaming. |
| [`management-3-0-y-equipos-agiles`](skills/management-3-0-y-equipos-agiles/) 🧩 | *(Complementaria — liderazgo.)* Asesor de **Management 3.0 y equipos ágiles** con el criterio de Javier Garzás: motivación intrínseca, delegación, empoderamiento y cultura, con prácticas concretas (Moving Motivators, Delegation Poker, Kudo Cards…) y citando las fuentes. |

**16 skills** — y la lista irá creciendo.

---

## Guías (para leer)

Además de las skills (para agentes), el repo incluye **guías para leer y aprender**:

- 📖 [**Guía BDD y Gherkin**](guias/guia-bdd-gherkin.md) — BDD, Gherkin y Cucumber, el proceso de fuera a dentro y buenas prácticas.
- 📖 [**Guía de OKRs**](guias/guia-okrs.md) — objetivos y resultados clave (es también la base de conocimiento de la skill `crear-y-revisar-okrs`).

Índice completo en [`guias/`](guias/).

---

## Cómo usar una skill

📘 **Guía completa paso a paso: [CÓMO-USAR.md](COMO-USAR.md)** (instalación en Claude Code y en la app de Claude, cómo actualizar y solución de problemas).

### 🧩 Lo más cómodo: instálalo como plugin (Claude Code)

Las 16 skills de una vez, y con actualizaciones cuando el repo mejore:

```
/plugin marketplace add javier-garzas/ia-product-management
/plugin install ia-product-management@ia-product-management
```

Para recibir las mejoras más adelante: `/plugin marketplace update ia-product-management`.

Ideal para **equipos**: todos instalan lo mismo y todos reciben las mejoras a la vez.

### Copiando las carpetas

Resumen rápido para **Claude Code**:

```bash
git clone https://github.com/javier-garzas/ia-product-management.git
mkdir -p ~/.claude/skills
cp -r ia-product-management/skills/* ~/.claude/skills/     # todas; o una sola carpeta
```
En Windows (PowerShell): `Copy-Item -Recurse ia-product-management\skills\* "$env:USERPROFILE\.claude\skills\"`

Ya instaladas, Claude **las activa solas** cuando tu petición encaja, o puedes invocarlas con `/nombre-de-la-skill`.

¿No usas Claude? También valen: pega el `SKILL.md` como contexto en **cualquier IA** (ChatGPT/Codex, Gemini, Cursor, Copilot…). Ver [uso portable](COMO-USAR.md#4-usar-las-skills-con-otras-ias-son-portables).

> ⚠️ Copia siempre la **carpeta completa** de la skill (no solo el `SKILL.md`): algunas incluyen ficheros de apoyo.

---

## 🚀 Sigue aprendiendo · únete a la comunidad

- 💬 **[Grupo de WhatsApp (gratis)](https://api.whatsapp.com/send/?phone=34684724916&text=Hola%2C+quiero+unirme+a+la+comunidad&type=phone_number&app_absent=0)** — lo más importante: entra y forma parte de la comunidad, sin coste.
- ✉️ **[Newsletter semanal](https://www.javiergarzas.com)** — el conocimiento de Javier Garzás cada semana, en javiergarzas.com.
- 🎓 **[233 Academy](https://233academy.com)** — formación en IA, producto y agilidad.

---

## Autoría y licencia

Creado por **Javier Garzás — [233 Academy](https://233academy.com)**.

Este material se publica bajo licencia **[Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE)** — la licencia abierta que más ayuda a que esto crezca:

- ✅ Puedes **usarlo, compartirlo, adaptarlo y traducirlo**, incluso con fines comerciales.
- ☝️ La **única condición**: **citar la autoría** (Javier Garzás — 233 Academy).

> 📘 La [Guía de OKRs](skills/crear-y-revisar-okrs/referencia/guia-okrs.md), al ser un **libro publicado**, conserva su licencia original **CC BY-NC-ND 4.0**. El resto del repo es CC BY 4.0.

¿Dudas o colaboración? [hello@233gradosdeti.com](mailto:hello@233gradosdeti.com).

---

_Que la IAgilidad te acompañe._
