<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
    <img alt="Marco Fediuc — .NET Backend Developer" src="./assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://www.marco.gl"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cta-portfolio-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/cta-portfolio-light.svg"><img alt="Portfolio — marco.gl" src="./assets/cta-portfolio-light.svg" height="34"></picture></a>&nbsp;&nbsp;<a href="https://www.marco.gl/cv.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cta-cv-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/cta-cv-light.svg"><img alt="CV (PDF)" src="./assets/cta-cv-light.svg" height="34"></picture></a>&nbsp;&nbsp;<a href="https://www.linkedin.com/in/marco-fediuc/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cta-linkedin-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/cta-linkedin-light.svg"><img alt="LinkedIn" src="./assets/cta-linkedin-light.svg" height="34"></picture></a>&nbsp;&nbsp;<a href="https://github.com/marcofediuc/quote-engine"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/cta-case-study-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/cta-case-study-light.svg"><img alt="AutoPreventivo Case Study — quote-engine" src="./assets/cta-case-study-light.svg" height="34"></picture></a>
</p>

## What I build

At [Edilvos](https://www.edilvos.it), a construction cooperative, I am the sole developer behind **AutoPreventivo** — a production quote engine that turns free-text Italian renovation requests into itemised quotes across six renovation types.

It uses a **neuro-symbolic architecture**: the LLM parses intent, while deterministic C# recipes and a price catalogue compute every total — unmatched lines receive a labelled estimate, never a silent guess.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/pipeline-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/pipeline-light.svg">
    <img alt="AutoPreventivo neuro-symbolic pricing pipeline" src="./assets/pipeline-light.svg" width="100%">
  </picture>
</p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/overview-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/overview-light.svg">
    <img alt="AutoPreventivo runtime specification and engineering guardrails" src="./assets/overview-light.svg" width="100%">
  </picture>
</p>

<details>
  <summary><strong>How AutoPreventivo's neuro-symbolic boundary works</strong></summary>

  <ul>
    <li><strong>Neural layer:</strong> The model parses free-text Italian renovation requests into structured intent across six renovation types.</li>
    <li><strong>Symbolic layer:</strong> Deterministic recipes and a price catalogue supply prices for matched items.</li>
    <li><strong>Labelled fallback:</strong> Unmatched lines receive a labelled model estimate, never a silent guess.</li>
    <li><strong>Deterministic totals:</strong> C# calculates every total.</li>
  </ul>
  <p>Full architecture, API contract, and thesis evaluation live in <a href="https://github.com/marcofediuc/quote-engine"><strong>quote-engine</strong></a>.</p>
</details>

## Selected work

<p align="center">
  <a href="https://github.com/marcofediuc/quote-engine"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-quote-engine-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/card-quote-engine-light.svg"><img alt="quote-engine — Sanitized neuro-symbolic quote engine case study" src="./assets/card-quote-engine-light.svg" width="262"></picture></a>&nbsp;&nbsp;<a href="https://github.com/marcofediuc/portfolio"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-portfolio-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/card-portfolio-light.svg"><img alt="portfolio — marco.gl" src="./assets/card-portfolio-light.svg" width="262"></picture></a>&nbsp;&nbsp;<a href="https://www.edilvos.it"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-edilvos-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/card-edilvos-light.svg"><img alt="edilvos.it — Live product" src="./assets/card-edilvos-light.svg" width="262"></picture></a>
</p>

## Toolbox

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/toolbox-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/toolbox-light.svg">
    <img alt="Toolbox: C#, .NET 10, ASP.NET Core, EF Core, MediatR, xUnit, Moq, SQL Server, Azure SQL, PostgreSQL, Dapper, Azure App Service, Blob Storage, GitHub Actions, Docker Compose, Heroku, Serilog, Application Insights, Next.js, React, TypeScript, Tailwind CSS" src="./assets/toolbox-light.svg" width="100%">
  </picture>
</p>
