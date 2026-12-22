<div align="center">

<img src="docs/assets/banner.svg" alt="Forja · Panteras 2283" width="100%">

### Sistema de temporada propio y gratuito para el equipo FRC Panteras 2283

![Estado](https://img.shields.io/badge/estado-preview_2027-f59e0b?style=for-the-badge)
![React](https://img.shields.io/badge/React_+_Vite-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres_+_RLS-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Costo](https://img.shields.io/badge/costo-%240-2ea44f?style=for-the-badge)

</div>

---

## 📑 Índice
- [Qué es](#-qué-es)
- [Módulos](#-módulos)
- [Inicio rápido](#-inicio-rápido)
- [Estructura](#-estructura)
- [Roles](#-roles)
- [Para Claude y otras IAs](#-para-claude-y-otras-ias)
- [Licencia](#-licencia)

## 🎯 Qué es
**Forja** organiza toda la temporada del equipo en una sola web: kickoff con método, objetivos y cronograma, calendario, BOM e inventario (con importación desde Onshape), presupuesto por área, roles con titular y suplente, prácticas por área y nivel, formación e inducción de seguridad, asesorías, eventos (logística, pits, partidos, scouting), memoria del equipo y reporte para patrocinadores. Incluye guías de diseño alineadas al manual FRC vigente y láminas imprimibles.

```mermaid
flowchart LR
  U[Alumno / coach / mentor] -- Google Workspace --> A[Forja<br/>React + Vite]
  A -- supabase-js --> D[(Supabase<br/>Postgres + RLS)]
  A -- opcional --> F[Función asistente<br/>API de Anthropic]
  G[docs/guias/*.md] --> A
  A -- GitHub Actions --> P[GitHub Pages]
```

## 🧩 Módulos
| Grupo | Secciones (`src/modules/`) |
|---|---|
| Reglas de diseño | `guias` — reglamento vigente, robot, manufactura, taller, electrónica, motores, prompts |
| Temporada | `dashboard` · `temporada` (kickoff, objetivos, cronograma) · `calendario` (.ics) · `eventos` |
| Personas | `equipo` · `practicas` · `formacion` (quizzes, horas, rutas) · `asistentes` · `asesorias` |
| Recursos | `bom` (BOM, inventario, compras, presupuesto, importación) · `memoria` · `reporte` · `recursos` |

## 🚀 Inicio rápido
```bash
git clone https://github.com/Happenedspice17/panteras2283-preview-2027
cd panteras2283-preview-2027
cp .env.example .env.local   # URL y anon key de Supabase
npm install
npm run dev                  # http://localhost:5173
```
Instalación completa (Supabase, primer coach, GitHub Pages, asistentes IA, respaldos): **[docs/INSTALACION.md](docs/INSTALACION.md)**. Guía de sitios FIRST/FRC y Onshape: [docs/RECURSOS_FIRST.md](docs/RECURSOS_FIRST.md).

> Publicar: cada push a `main` corre `.github/workflows/deploy.yml`. Antes hay que activar *Settings → Pages → Source: GitHub Actions* y poner los secretos `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`.

## 🗂️ Estructura
```
src/            app React (App.tsx = rutas y menú)
src/modules/    una carpeta por sección
src/lib/        supabase, auth, db, tipos, constantes
supabase/       esquema SQL con RLS, semillas, función asistente
docs/           instalación, recursos FIRST, guias/*.md, láminas PDF
public/         ícono y laminas.html
tools/mapa.py   mapa del repo para Claude (MAPA.md)
```

## 👥 Roles
`coach` (todo) · `lider` (alumno líder de área, edita) · `alumno` · `mentor` (asesorías) · `patrocinador` (solo reporte agregado) · `pendiente` (sin acceso hasta aprobación).

## 🤖 Para Claude y otras IAs
Lee [`MAPA.md`](MAPA.md) y [`CLAUDE.md`](CLAUDE.md) antes de explorar.

## 📄 Licencia
Sin licencia publicada. © 2026 Carlos Emiliano Escamilla Garibay · Panteras 2283.
