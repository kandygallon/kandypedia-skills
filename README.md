<p align="center">
  <img src="assets/banner.png" alt="Skills para trabajar con agentes de IA: planifica antes de programar, reparte el trabajo entre varios agentes sin que se pisen y revisa antes de juntar." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/idioma-español-9836d9" alt="En español">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-0f172a" alt="Licencia MIT"></a>
  <a href="https://agentskills.io"><img src="https://img.shields.io/badge/estándar-Agent%20Skills-334155" alt="Estándar Agent Skills"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cursor-✓-334155" alt="Cursor">
  <img src="https://img.shields.io/badge/Claude%20Code-✓-334155" alt="Claude Code">
  <img src="https://img.shields.io/badge/Codex-✓-334155" alt="Codex">
  <img src="https://img.shields.io/badge/VS%20Code%20(Copilot)-✓-334155" alt="VS Code con GitHub Copilot">
</p>

<p align="center">
  <a href="#instalación"><b>Instalación</b></a> ·
  <a href="#las-skills"><b>Las skills</b></a> ·
  <a href="#en-qué-orden"><b>En qué orden</b></a> ·
  <a href="#cómo-está-hecha-cada-skill"><b>Cómo están hechas</b></a> ·
  <a href="https://kandypedia.com/skills"><b>kandypedia.com/skills</b></a>
</p>

# kandypedia-skills

**Skills en español para trabajar con agentes de IA**: planificar antes de programar, repartir el trabajo entre
varios agentes en paralelo sin que se pisen, revisar antes de juntar y cerrar cada sesión sabiendo qué quedó
pendiente.

Funcionan en **Cursor**, **Claude Code**, **Codex** y **VS Code con GitHub Copilot**, porque siguen el estándar abierto
[Agent Skills](https://agentskills.io).

> 🆕 **Versión 2.1 (3 dic 2026):** lo que aprendí construyendo mi app con tres agentes a la vez. Un archivo de
> peticiones por tarea, funcionan sin repositorio remoto, reparten también el puerto y el simulador, y `/integrar`
> busca los fallos que solo aparecen al juntar las ramas.

## Por qué existen

Salen de trabajo real: del rediseño de [kandypedia.com](https://kandypedia.com) con cuatro agentes en paralelo y de
lo que me fue saliendo mal. Varias empiezan contando **de dónde salen**: lo que me pasó y me obligó a escribirla.

La idea de fondo: **antes de que un agente escriba una línea, decide qué se construye, quién toca cada archivo y
cómo se sabe que terminó.**

## Las skills

| Skill | Para qué | Produce |
|---|---|---|
| **Planificar** | | |
| [`desde-cero`](skills/desde-cero/SKILL.md) | Proyecto nuevo: las preguntas antes de programar | `docs/especificacion.md` |
| [`analizar-existente`](skills/analizar-existente/SKILL.md) | Entender código que ya existe antes de tocarlo | `docs/diagnostico.md` |
| [`extraer-reglas`](skills/extraer-reglas/SKILL.md) | Sacar las reglas de negocio de un sistema viejo (incluidos sus stored procedures) antes de migrarlo | `docs/reglas.md` |
| [`consolidar-reglas`](skills/consolidar-reglas/SKILL.md) | Agrupar reglas duplicadas, contradictorias o unibles, sin perder el rastro de las originales | `docs/reglas-consolidadas.md` |
| **Trabajar en paralelo** | | |
| [`reparto`](skills/reparto/SKILL.md) | Dividir el trabajo en tareas que no tocan los mismos archivos | `docs/reparto.md` |
| [`contrato`](skills/contrato/SKILL.md) | Fijar cómo se comunican las partes antes de separarlas | `docs/contrato.md` |
| [`worktrees`](skills/worktrees/SKILL.md) | Una copia del repo por agente, lista para trabajar | Un worktree y una rama por tarea |
| [`archivos-compartidos`](skills/archivos-compartidos/SKILL.md) | Qué hacer cuando dos tareas necesitan el mismo archivo | Un dueño por archivo |
| [`antes-del-merge`](skills/antes-del-merge/SKILL.md) | La revisión de cada tarea antes de juntarla | Una rama lista para integrar |
| [`integrar`](skills/integrar/SKILL.md) | Juntar todas las ramas sin tocar `main` hasta que apruebes | La rama `integracion` y un reporte |
| **Calidad** | | |
| [`tests-primero`](skills/tests-primero/SKILL.md) | Ejemplos y tests antes que el código | Tests y el código mínimo |
| [`revision-independiente`](skills/revision-independiente/SKILL.md) | Una revisión con ojos frescos, en un chat nuevo | Hallazgos y una decisión |
| [`verificar-equivalencia`](skills/verificar-equivalencia/SKILL.md) | Comprobar que el servicio nuevo se comporta como el viejo, regla por regla | `docs/equivalencia.md` |
| [`seguridad-con-agentes`](skills/seguridad-con-agentes/SKILL.md) | Revisar secretos, correo de los commits, permisos del agente, prompt injection y lo que instalas | `docs/seguridad.md` |
| **Cada día** | | |
| [`bitacora`](skills/bitacora/SKILL.md) | Cerrar la sesión: qué se hizo, qué queda y qué sigue mañana | Una entrada en tu bitácora (o `docs/bitacora.md` si no tienes) y los pendientes |

Las que dirigen el trabajo (todas menos `archivos-compartidos`, `antes-del-merge`, `tests-primero` y
`seguridad-con-agentes`) **solo se activan cuando tú las llamas**. Las otras cuatro el agente puede usarlas solo
cuando vienen al caso.

## En qué orden

**Proyecto nuevo:** `desde-cero` → `reparto` → `contrato` → `worktrees` → en cada worktree, `tests-primero` →
`revision-independiente` → `antes-del-merge` → `integrar`.

**Seguridad:** `seguridad-con-agentes` al empezar, antes de publicar un repo y antes de darle más permisos a un
agente.

**Código que ya existe:** igual, pero empieza con `analizar-existente`.

**Migración de un sistema viejo:** `extraer-reglas` → revisa las dudas con quien conoce el negocio →
`consolidar-reglas` (opcional) → `desde-cero` con las reglas → y sigue igual. Al terminar,
`verificar-equivalencia` contra el sistema viejo.

**Al final de cada día:** `bitacora`.

En cada punto donde decides tú (el alcance, quién es dueño de qué, el orden de integración, si algo llega a
`main`), la skill **se detiene y te pregunta**.

**Si tu equipo no commitea directo en `main`** (trabaja con pull requests o tiene `main` protegida): cuando una
skill diga «commitea en `main`», usa la rama de la que vas a crear los worktrees y lleva los cambios a `main` con
un pull request, como siempre.

## Instalación

Primero, descarga el repositorio una vez:

```bash
git clone https://github.com/kandygallon/kandypedia-skills.git ~/kandypedia-skills
```

Después, cópialas a la carpeta de tu herramienta:

### Claude Code

```bash
mkdir -p ~/.claude/skills && cp -R ~/kandypedia-skills/skills/* ~/.claude/skills/
```

Se usan con `/nombre`, por ejemplo `/reparto`.

### Codex

```bash
mkdir -p ~/.agents/skills && cp -R ~/kandypedia-skills/skills/* ~/.agents/skills/
```

Se usan con `$nombre`, por ejemplo `$reparto`, o eligiéndolas con `/skills`.

### Cursor

Cursor lee las skills de `~/.cursor/skills/`, y **también** de `~/.agents/skills/` y `~/.claude/skills/`.
**Si ya las instalaste para Claude Code o Codex, Cursor ya las ve:** no las instales otra vez, o te saldrán
repetidas. Si solo usas Cursor:

```bash
mkdir -p ~/.cursor/skills && cp -R ~/kandypedia-skills/skills/* ~/.cursor/skills/
```

Se usan con `/nombre`, por ejemplo `/reparto`.

### VS Code (GitHub Copilot)

```bash
mkdir -p ~/.copilot/skills && cp -R ~/kandypedia-skills/skills/* ~/.copilot/skills/
```

Se usan con `/nombre` en el chat de Copilot. Copilot usa su propia carpeta: **no lee `~/.claude/skills`**, así que
aunque ya las tengas para Claude Code, para Copilot hay que copiarlas aquí también.

### Solo en un proyecto

Copia `skills/*` dentro del proyecto en vez de en tu carpeta personal: `.claude/skills/` (Claude Code),
`.agents/skills/` (Codex y Cursor), `.cursor/skills/` (Cursor) o `.github/skills/` (Copilot en VS Code). Si las commiteas, tu equipo las tiene también.

### Para actualizarlas

```bash
cd ~/kandypedia-skills && git pull
```

Y vuelve a copiarlas con el mismo comando de tu herramienta.

## Cómo está hecha cada skill

Cada una es una carpeta con un `SKILL.md` corto (máximo 120 líneas), que es lo único que el agente lee al
usarla. Los ejemplos largos están aparte, en `references/ejemplo.md`, y el agente solo los abre si los
necesita. El formato completo está en [docs/formato.md](docs/formato.md).

## Inspiración

Inspirado en [Matt Pocock](https://github.com/mattpocock/skills) y su forma de entender las skills: pequeñas,
fáciles de adaptar y que se pueden combinar.

## Licencia

[MIT](LICENSE): úsalas, cámbialas y compártelas.

## Hecho por Kandy Gallón

👩‍💻 [kandypedia.com](https://kandypedia.com) · Programo desde 2006 y cuento lo que construyo con agentes,
errores incluidos.

⭐ Si te sirven, dale una estrella al repo: me ayuda a saber qué mejorar y a que lleguen a más gente.
