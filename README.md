<h1 align="center">José Alcántara</h1>

<p align="center">
  <b>Ingeniero de software full-stack · Desarrollo con Claude Code y agentes de IA</b><br>
  Santiago, Chile · Ingeniería en Computación e Informática, Universidad Andrés Bello
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jose-alcantara-dev"><img src="https://img.shields.io/badge/LinkedIn-jose--alcantara--dev-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Claude_Code-uso_diario-D97757" alt="Claude Code">
  <img src="https://img.shields.io/badge/PRs_mergeados-780%2B-2EA44F?logo=github" alt="PRs">
</p>

---

### Sobre mí

Construyo software que reemplaza procesos manuales y lo llevo a producción. Trabajo con **Claude Code todo el día**, con un flujo que armé yo:

- **Skills propias** para revisar PRs, hacer QA, investigar incidentes y redactar.
- **Agentes en paralelo** que escriben, prueban y revisan.
- **Un hook que impide abrir un PR** sin revisión aprobada y CI en verde.

La IA escribe rápido. Yo defino el problema, reviso lo que sale y mido el resultado.

```mermaid
flowchart LR
    A[Levantar el proceso<br/>con los usuarios] --> B[Definir alcance]
    B --> C[Claude Code<br/>skills + agentes]
    C --> D[Pull request]
    D --> E{Revisión automática<br/>+ pruebas + CI}
    E -- rojo --> C
    E -- verde --> F[Producción]
    F --> G[Medir resultado]
```

### Lo que he construido en producción

En el área de Operaciones de pagos de un SaaS de agenda y pagos (desde mayo de 2026):

| Proyecto | Resultado |
|---|---|
| **CRM operacional** que reemplazó una planilla: venta, alta con el adquirente, bodega, despacho y seguimiento. | Activar un terminal: **de ~10 min a menos de 30 s** |
| **Agente de IA para contracargos:** recibe cada caso por webhook, arma la defensa y la publica en la pasarela, con validación humana final. | Lote diario: **de ~3 h a ~10 min** |
| **Revisión antifraude** en una sola vista, con los pasos repetitivos automatizados. | **De ~1 h a menos de 10 min** al día |
| **Integraciones** por API y webhooks con adquirentes, pasarelas de pago, CRM, correo y courier. | Servicios Node.js en AWS, desplegados con GitHub Actions |

### Proyectos públicos

<table>
<tr>
<td width="50%" valign="top">

**[Nexo](https://github.com/jalcantaraf03/nexo)** · proyecto de título, nota 7,0

Portal de documentos de incorporación. Un agente con la API de Claude revisa cada documento al subirlo y bloquea los que no corresponden (otra persona, vencido, ilegible), explicando el motivo.

26/26 decisiones correctas · ~US$0,006 por documento · 154 pruebas

`React` `Node.js` `PostgreSQL` `Claude API` `GitHub Actions`

</td>
<td width="50%" valign="top">
<a href="https://github.com/jalcantaraf03/nexo"><img src="https://raw.githubusercontent.com/jalcantaraf03/nexo/main/docs/img/panel-control.png" alt="Nexo"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">

**[MF Tour](https://github.com/jalcantaraf03/mf-tour-web)** · sitio para una empresa de traslados

Sitio de traslados privados y tours desde Santiago, construido a partir de un prototipo aprobado. El cotizador guarda la cotización en la API y abre WhatsApp con el mensaje listo. Incluye un panel de administración mobile-first para el dueño.

Monorepo con tipos y validaciones compartidos entre web y API · 23 pruebas

`Next.js 15` `Fastify` `Prisma` `PostgreSQL` `TypeScript` `Zod`

</td>
<td width="50%" valign="top">
<a href="https://github.com/jalcantaraf03/mf-tour-web"><img src="https://raw.githubusercontent.com/jalcantaraf03/mf-tour-web/main/docs/hero.png" alt="MF Tour"></a>
</td>
</tr>
</table>

### Con qué trabajo

**IA**
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=anthropic&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-191919?logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?logo=openai&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?logo=cursor&logoColor=white)

**Web**
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)

**Datos y entrega**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?logo=fastify&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)

---

<p align="center">Contacto: <a href="https://www.linkedin.com/in/jose-alcantara-dev">LinkedIn</a></p>
