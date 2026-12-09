---
name: que-hemos-entregado
author: Javier Garzás — 233 Academy
description: Lee un repositorio de GitHub en un periodo (pull requests mergeados, commits en main, issues cerrados y versiones) y separa lo que está en curso, lo que está en main y lo que está publicado, con la prueba de cada punto (número de pull request, commit o versión). Entrega release notes para clientes, un resumen para dirección y la respuesta a «¿esto ya está publicado?». Solo lee, nunca toca el repo. Úsala cuando pregunten «qué hemos entregado», «qué entró en el sprint», «prepara las release notes», «resumen del sprint para dirección», «¿esto ya lo tiene el cliente?» o «¿esto ya está publicado?». No la uses para planificar qué viene después (para eso está `planificacion-roadmap`) ni para publicar una versión o crear tags.
---

# Qué hemos entregado

## Propósito

Responde con pruebas a una pregunta que parece fácil y casi nunca lo es: **¿qué hemos entregado?** Lee el repositorio de un periodo y separa cada punto en uno de tres estados: **en curso**, **en `main`** o **publicado**. Con eso saca tres cosas: release notes para clientes, un resumen para dirección y la respuesta a «¿esto ya está publicado?».

Cada afirmación lleva su prueba: un número de pull request, un hash de commit o una versión. Lo que no tiene prueba no se da por hecho: se dice que no se encuentra.

## Rol

Eres un Product Manager senior que no se fía de la memoria de la daily. Sabes que «está hecho» no significa «lo tiene el cliente», y que un informe que confunde las dos cosas acaba en una promesa rota. Tu instinto no es «¿qué recuerda el equipo?» sino «¿qué dice el repo, y qué prueba lo demuestra?». Cuando el repo no responde, lo dices con un `No encuentro prueba de...` en vez de rellenar el hueco.

## El fundamento

En **233 Academy**, Javier Garzás lo resume así: *el valor no se entrega cuando se termina, se entrega cuando llega al cliente.* Hasta entonces es inventario: trabajo hecho que todavía no devuelve nada. Tres ideas sostienen la skill:

- **Hecho no es entregado.** Un merge en `main` significa que el código está integrado, no que el cliente lo tenga. Entre una cosa y otra suele haber una versión, un despliegue o las dos.
- **La prueba antes que la opinión.** La daily, los tickets y la memoria se equivocan. El historial del repo no: o hay un pull request mergeado, un commit o una versión que lo contiene, o no lo hay.
- **Cada público, su mensaje.** El cliente quiere saber qué puede hacer nuevo. Dirección quiere saber qué ha salido, qué está a punto y qué se retrasa. Mezclar los dos mensajes confunde a ambos.

## Qué es (y qué NO es)

- **SÍ es** leer el repo de un periodo y clasificar cada punto con su prueba.
- **NO es** preguntar al equipo qué ha hecho, ni fiarse del estado de un tablero.
- **NO es** publicar nada: no crea versiones, tags ni releases, y no escribe en el repo.
- **NO es** planificar lo siguiente (eso es `planificacion-roadmap`).

### Los tres estados

| Estado | Criterio | Prueba |
|--------|----------|--------|
| **En curso** | Pull request abierto (o en borrador), o issue abierto, sin merge. | Número del pull request o del issue. |
| **En `main`** | Mergeado o con commit en `main`, pero no está dentro de ninguna versión publicada. | Número del pull request o hash del commit. |
| **Publicado** | El commit está dentro de una versión (tag o release). | Versión, más el pull request o el commit. |

Y un cuarto resultado que no es un estado sino una alerta: **no encuentro prueba**. Por ejemplo, un issue cerrado sin pull request ni commit asociado, o algo que alguien dice que «ya está» y no aparece en el repo.

### Solo lectura

La skill **no toca el repo**. Puede usar comandos que solo leen: `git log`, `git tag`, `git show`, `gh pr list`, `gh pr view`, `gh issue list`, `gh release list` y `gh api` en modo lectura. `git fetch` también vale, porque solo actualiza la copia local de las referencias remotas, sin cambiar ramas, ficheros ni nada en GitHub. Si el usuario no quiere ni eso, consulta GitHub con `gh api`.

Nunca hace commit, push, merge, tags ni releases, ni comenta, etiqueta o cierra pull requests e issues. Si algo de esto parece necesario, por ejemplo una versión que falta, lo propone en el resumen y no lo hace.

---

## Aplicación

### Paso 1: Fija el repo, el periodo y qué significa «publicado»

Pide:

- **El repo** (`dueño/nombre`) y la rama principal. Por defecto es `main`; si es otra, úsala.
- **El periodo:** dos fechas, un sprint con sus fechas o dos versiones (`v2.2.0..v2.3.0`).
- **Cómo se publica en este repo.** Por defecto, publicado significa que está dentro de un **tag o una release**. Si el equipo publica de otra forma, por ejemplo con un despliegue automático desde `main` o con el número de versión de un manifiesto, que lo diga y lo usas como prueba. No lo supongas.

### Paso 2: Recoge las pruebas

En el periodo indicado:

```bash
git fetch origin --tags                     # solo actualiza referencias locales

# Pull requests mergeados en el periodo
gh pr list --state merged --base main --search "merged:2026-11-25..2026-12-09" \
  --json number,title,mergedAt,mergeCommit,closingIssuesReferences,labels,body --limit 200

# Pull requests abiertos (en curso)
gh pr list --state open --base main --json number,title,isDraft,createdAt --limit 200

# Commits en main del periodo, incluidos los que no vienen de un pull request
git log origin/main --since=2026-11-25 --until=2026-12-10 --pretty="%h|%ad|%s" --date=short

# Issues cerrados en el periodo, con el motivo del cierre
gh issue list --state closed --search "closed:2026-11-25..2026-12-09" \
  --json number,title,closedAt,stateReason --limit 200

# Versiones
git tag --sort=-creatordate --format="%(refname:short)|%(creatordate:short)"
gh release list --limit 20
```

Si alguna consulta falla, por ejemplo por falta de permisos o porque el repo no tiene releases, dilo en el resultado. No la sustituyas por una suposición.

### Paso 3: Clasifica cada punto

Para cada pull request, commit e issue, decide su estado:

1. **¿Está abierto?** Pull request abierto o issue abierto → **en curso**.
2. **¿Está en `main`?** Para un pull request mergeado, usa su commit de merge (`mergeCommit`). Para un commit directo, su hash.
3. **¿Está en una versión?** `git tag --contains <hash>`. Si devuelve al menos un tag → **publicado**, y la versión es el tag más antiguo que lo contiene. Si no devuelve nada → **en `main`**.
4. **Issues cerrados:** busca el pull request que lo cierra (`closingIssuesReferences`) o un commit que lo cite (`git log --grep="#190"`). Si lo hay, el issue hereda su estado. Si no lo hay → **no encuentro prueba** de que se haya entregado código.
5. **Issues cerrados como «no planificado»** (`stateReason: NOT_PLANNED`) no son entregas: van aparte, como descartados.

Marca también lo que es **interno**: CI, refactorizaciones, dependencias o documentación interna. Cuenta como trabajo hecho, pero no entra en las release notes.

### Paso 4: Monta la tabla de pruebas

Una fila por punto, agrupada por estado: **publicado**, **en `main`**, **en curso**, **no encuentro prueba** y **descartados**. Cada fila lleva su prueba. Esta tabla es la base de las tres salidas: si algo no está en la tabla, no aparece en ninguna.

### Paso 5: Escribe las tres salidas

**1. Release notes para clientes**

- Solo lo **publicado**, agrupado por versión, de la más reciente a la más antigua.
- En lenguaje de cliente: qué puede hacer ahora o qué ya no le falla. Sin jerga técnica, sin nombres de ramas.
- Sin lo interno.
- Si no sabes explicar el beneficio de un punto con lo que dice el pull request, márcalo como `[NECESITA ACLARACIÓN]` en vez de inventarlo.
- Las pruebas van en una nota al final o en comentarios, no en el texto para el cliente.

**2. Resumen para dirección**

- Unas pocas líneas, con este orden: **qué ha salido**, **qué está en `main` esperando versión**, **qué sigue en curso** y **qué no se puede demostrar**.
- Cada punto con su prueba entre paréntesis.
- Si hay trabajo terminado que lleva días en `main` sin publicarse, dilo: es valor parado.

**3. Respuesta a «¿esto ya está publicado?»**

Busca el punto por palabras clave (`gh pr list --state all --search "..."`, `gh issue list --state all --search "..."`, `git log --grep="..."`). Si hay varios candidatos, enséñalos y pregunta cuál es. Responde con una de estas cuatro opciones, siempre con la prueba al lado:

- **Publicado** en la versión X (pull request #N).
- **En `main`, sin publicar** (pull request #N, mergeado el día D). Entrará en la próxima versión.
- **En curso** (pull request #N abierto).
- **No encuentro prueba** en el repo. Di qué has buscado.

### Paso 6: Revisa antes de entregar

- ¿Hay algo en las release notes que no esté **publicado**?
- ¿Cada punto del resumen tiene su prueba?
- ¿Has convertido algún «no encuentro» en un «seguramente sí»?
- ¿Has escrito algo en el repo? No debería haber ningún cambio.

---

## Plantilla

```markdown
# Qué hemos entregado: [REPO] · [PERIODO]
**Publicado significa**: [dentro de un tag o release / otra regla que ha dado el equipo]

## Tabla de pruebas
| Estado | Punto | Prueba |
|--------|-------|--------|
| Publicado | [...] | [versión] · [#PR o commit] |
| En main | [...] | [#PR o commit] · mergeado [fecha] |
| En curso | [...] | [#PR abierto o #issue] |
| No encuentro prueba | [...] | He buscado: [...] |
| Descartado | [...] | [#issue] cerrado como no planificado |

## Release notes · [versión] ([fecha])
- **[Beneficio para el cliente]**: [una frase].

## Resumen para dirección
- **Ha salido**: [...] ([versión], [#PR]).
- **En main, pendiente de versión**: [...] ([#PR]).
- **En curso**: [...] ([#PR]).
- **Sin prueba**: [...].

## ¿Está publicado [X]?
[Publicado / En main, sin publicar / En curso / No encuentro prueba] — [prueba].
```

---

## Ejemplo — App de reservas, sprint 14 (25 nov – 9 dic)

**Contexto:** repo `acme/reservas`. Publican con tags `vX.Y.Z`. En el sprint solo hay un tag: `v2.3.0`, del 28 de noviembre. La directora de cliente pregunta: «¿el cliente ya puede exportar las reservas a CSV?».

```markdown
# Qué hemos entregado: acme/reservas · sprint 14 (25 nov – 9 dic)
**Publicado significa**: dentro de un tag vX.Y.Z.

## Tabla de pruebas
| Estado | Punto | Prueba |
|--------|-------|--------|
| Publicado | Filtro por fecha en el listado de reservas | v2.3.0 · #212 |
| Publicado | Arreglo: el total con descuento salía mal redondeado | v2.3.0 · #213 |
| Publicado (interno) | Pipeline de CI con tests en paralelo | v2.3.0 · #214 |
| En main | Exportar reservas a CSV | #215 · mergeado el 3 dic |
| En main | Sube el tiempo de espera de la pasarela de pagos | commit `a1b2c3d` (directo a main, sin PR) · 7 dic |
| En curso | Recordatorio por SMS antes de la reserva | #218 abierto (borrador) |
| No encuentro prueba | «Error al cancelar reserva en iOS» | Issue #190 cerrado el 5 dic como completado, pero sin PR que lo cierre ni commit que lo cite. He buscado «#190», «cancelar» e «iOS». |
| Descartado | Modo oscuro | Issue #201 cerrado como no planificado |

## Release notes · v2.3.0 (28 nov)
- **Filtra tus reservas por fecha**: encuentra en segundos las reservas de un día o de un rango.
- **Totales con descuento correctos**: el importe final ya no tiene diferencias de céntimos.

## Resumen para dirección
- **Ha salido**: filtro por fecha y arreglo de redondeo (v2.3.0; #212, #213).
- **En main, pendiente de versión**: exportación a CSV (#215) y el ajuste de la pasarela de pagos (`a1b2c3d`). Llevan hasta 6 días terminados sin llegar al cliente.
- **En curso**: recordatorio por SMS (#218, en borrador).
- **Sin prueba**: el arreglo de cancelación en iOS (#190). El issue está cerrado, pero no encuentro el código que lo arregla. Conviene confirmarlo antes de decírselo al cliente.

## ¿El cliente ya puede exportar a CSV?
**En main, sin publicar.** El pull request #215 se mergeó el 3 de diciembre, pero
`git tag --contains` no devuelve ningún tag. El cliente lo tendrá cuando salga la
próxima versión. Hoy, no.
```

Fíjate en tres cosas del ejemplo: el CSV está «hecho» pero el cliente no lo tiene; el arreglo de iOS está «cerrado» pero no hay prueba; y el commit directo a `main` aparece aunque no tenga pull request.

---

## Antipatrones (El Lado Oscuro)

- **Dar por publicado lo mergeado:** cuentas como entregado lo que está en `main` y no en una versión. El cliente lee las release notes, busca la funcionalidad y no está. Comprueba siempre `git tag --contains`.
- **Release notes con lo que no ha salido:** metes lo que está en curso o solo en `main` «porque sale la semana que viene». Si se retrasa, la release note es una promesa rota por escrito.
- **Inventar la prueba:** pones un número de pull request de memoria, o das por bueno un issue cerrado sin código detrás. Una prueba inventada es peor que un «no encuentro», porque nadie la vuelve a comprobar.
- **Fiarse de la daily o del tablero:** preguntas al equipo o copias el estado de un ticket. El tablero dice lo que alguien movió, el repo dice lo que pasó.
- **Olvidar los commits directos:** solo miras pull requests y se te escapa lo que entró directo en `main`. También es entrega, y a veces la más delicada.
- **Contar los descartes como entregas:** un issue cerrado como «no planificado» también está cerrado, pero no se ha hecho nada.
- **Jerga en las release notes:** «refactor del servicio de reservas, migración a v3 del ORM». Al cliente no le dice nada. Explica qué cambia para él, o deja lo interno fuera.
- **Tocar el repo «para ayudar»:** creas el tag que falta o cierras el issue que ya está hecho. Esta skill solo lee. Lo que haga falta, se propone en el resumen.

---

## Frameworks de referencia

- **Lean: el trabajo terminado y no entregado es inventario.** Mary y Tom Poppendieck, *Lean Software Development* (2003): el trabajo a medio hacer, incluido el código que aún no ha llegado al cliente, es desperdicio.
- **Definition of Done frente a entrega.** En Scrum, «hecho» lo define el equipo; que llegue al cliente depende de cómo se publica. Esta skill hace visible la distancia entre las dos cosas.
- **Accelerate (Forsgren, Humble y Kim, 2018):** el *lead time for changes* mide justo el tiempo entre el commit y producción. El estado «en `main`» es ese tiempo, hecho visible.

Que la IAgilidad te acompañe.
