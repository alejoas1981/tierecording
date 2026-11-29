<p align="center">
  <img src="client/public/logo.svg" width="104" alt="TIE calmly logo">
</p>

<h1 align="center">TIE calmly | TIE Recording</h1>
<p align="center">An independent appointment preparation guide for Spain's foreigner identity card (Tarjeta de Identidad de Extranjero).</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/version-1.0.0-blue" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/React-19-149eca" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178c6" alt="TypeScript 5.9">
  <a href="https://github.com/alejoas1981/tierecording/actions/workflows/ci.yml"><img src="https://github.com/alejoas1981/tierecording/actions/workflows/ci.yml/badge.svg?branch=main" alt="Repository CI"></a>
</p>
<p align="center"><a href="https://tierecording.onrender.com/"><strong>Visit the live website ↗</strong></a></p>

**TIE calmly** (Russian product name: «TIE спокойно») helps Russian-speaking residents of Spain prepare for their in-person TIE appointment after receiving a favorable residence decision. It brings practical next steps, official resources and a personal preparation checklist into one place.

**Project status:** version 1.0.0. The maintainer reports that the application has been deployed to production, functional testing has been completed and no outstanding functional defects have been identified in the tested workflows. Repository CI and security checks are separate from that report.

[Official appointment portal](https://icp.administracionelectronica.gob.es/icpplus/index.html) · [Changelog](CHANGELOG.md) · [Releases](https://github.com/alejoas1981/tierecording/releases) · [v1.0.0 release notes](docs/RELEASE_NOTES_1.0.0.md) · [Report an issue](https://github.com/alejoas1981/tierecording/issues/new/choose) · [Security](SECURITY.md)

## Features

| Feature | Description |
| --- | --- |
| Appointment preparation | Understand the steps between a favorable decision, a fingerprint appointment and the physical TIE card. |
| Document checklist | Review EX-17, fee form 790-012 and other case-specific requirements. |
| Personal appointment log | Record and remove manual appointment checks on your own device. |
| Spanish message template | Copy a neutral message to request guidance from the relevant authority. |
| Official resources | Access the official appointment portal, police information, forms and contact channels. |
| Mobile and print layouts | Use the guide on a mobile device or print the checklist. |
| Local storage | Checklist progress and journal entries are kept in the user's browser and can be removed. |

The guide does **not** search for available slots, monitor or book appointments, bypass portal restrictions, calculate legal deadlines, or guarantee an appointment or residence outcome. It is not a government service or legal advice.

## Quick start for users

Open the [live application](https://tierecording.onrender.com/) in your browser. No installation or registration is required for the guide.

1. Read the guide and identify the procedure that applies to your case.
2. Open the official appointment portal and select the appropriate province and procedure.
3. Review the document checklist and confirm the exact requirements with the relevant authority.
4. If appointments are unavailable, record manual checks and use the Spanish message template if helpful.
5. Keep the official appointment confirmation and verify the address, date and document requirements.

The application interface is intentionally Russian. Repository documentation is in English.

## Official resources

The application records 18 November 2026 as its last source review date. The links below are the references used by the project, not a new verification of current immigration requirements.

- [Official cita previa portal](https://icp.administracionelectronica.gob.es/icpplus/index.html)
- [National Police TIE information](https://sede.policia.gob.es/portalCiudadano/_es/tramites_extranjeria_tramite_tarjeta_residencia_residenciaytrabajo.php)
- [EX-17 application form](https://www.inclusion.gob.es/documents/d/migraciones/ex17-formulario-solicitud-tarjeta-de-identidad-de-extranjero)
- [Fee form 790-012](https://sede.policia.gob.es/Tasa790_012/)
- [Appointment portal contact](https://icp.administracionelectronica.gob.es/icpplus/contacto)
- [Police office locator](https://sede.policia.gob.es/portalCiudadano/_es/dependencias_localizador.php)

Requirements may change and differ by procedure. Always check the relevant official source.

## Product screenshots

Desktop and mobile previews are generated from the actual application build, with analytics disabled. The [documentation screenshots workflow](https://github.com/alejoas1981/tierecording/actions/workflows/docs-preview.yml) provides the original captures.

[Desktop preview](docs/screenshots/desktop.png) · [Mobile preview](docs/screenshots/mobile.png)

![Desktop view of the TIE appointment preparation guide](docs/screenshots/desktop.png)

<img src="docs/screenshots/mobile.png" alt="Mobile view of the TIE guide" width="320">

## Technology

React 19, TypeScript, Vite, Tailwind CSS and Vitest. The repository also contains Express, tRPC, Drizzle and MySQL integration scaffolding. The main guide does not require user registration or a database for its checklist and journal.

## Local development

Requirements: Node.js 22, pnpm 10.18.0 and Git.

```bash
git clone https://github.com/alejoas1981/tierecording.git
cd tierecording
corepack enable
corepack prepare pnpm@10.18.0 --activate
pnpm install --frozen-lockfile
pnpm dev
```

Open the URL printed by the development server (port 3000 by default).

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Development server |
| `pnpm check` | TypeScript checking |
| `pnpm test` | Vitest suite |
| `pnpm build` | Production client and server build |
| `pnpm start` | Start the production server |
| `pnpm build:static` | Static client build into `dist/public` |

## Production deployment

```bash
pnpm install --frozen-lockfile
pnpm check
pnpm test
pnpm build
pnpm start
```

Alternatively use the included Dockerfile:

```bash
docker build -t tie-recording:1.0.0 .
docker run --rm -p 127.0.0.1:3000:3000 tie-recording:1.0.0
```

The Express deployment exposes `/api/health`. For public hosting use HTTPS and appropriate infrastructure controls. See [deployment and release checks](docs/DEPLOYMENT.md).

## Privacy and analytics

The guide does not ask for passport numbers, NIE, case numbers, addresses, passwords, SMS codes or document scans. It stores checklist and journal data in localStorage. Optional Google Analytics 4 is configured via the public build-time `VITE_GA_MEASUREMENT_ID` variable. Leave it empty to disable GA.

The existing code initializes GA automatically when a valid measurement ID is supplied. Do not enable it for a public deployment without addressing applicable privacy and consent requirements. The project analytics events do not intentionally include user-entered text or journal entries. For more information see [privacy and data handling](PRIVACY.md) and [analytics configuration](docs/ANALYTICS.md).

## Project structure

- `client/src/pages/Home.tsx` — guide interface and interactions.
- `client/src/tie-data.ts` — official resource links, checklist and message template.
- `client/src/lib/analytics.ts` — optional interaction analytics.
- `client/src/index.css` — layout and styling.
- `server/` — Express server and integration scaffolding.
- `Dockerfile` — container build and startup.

## Contributing and support

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. Use [GitHub Issues](https://github.com/alejoas1981/tierecording/issues) for product feedback or outdated references and [SECURITY.md](SECURITY.md) for sensitive reports. Do not include personal immigration information in public reports.

## Author and license

Created by [Aleksey Savchenko](https://github.com/alejoas1981). Licensed under the [MIT License](LICENSE), subject to any separate terms for third-party components. This project is independent and is not affiliated with Spanish government authorities.
