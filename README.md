<!--lint ignore-->
<!--lint disable double-link-->

<!-- markdownlint-disable -->
<p align="center">
  <!-- github-banner-start -->
  <img src="https://github.com/litestar-org/branding/blob/main/assets/Branding%20-%20SVG%20-%20Transparent/Awesome%20-%20Banner%20-%20Inline%20-%20Light.svg#gh-light-mode-only" alt="Litestar Awesome Logo - Light" width="100%" height="auto" />
  <img src="https://github.com/litestar-org/branding/blob/main/assets/Branding%20-%20SVG%20-%20Transparent/Awesome%20-%20Banner%20-%20Inline%20-%20Dark.svg#gh-dark-mode-only" alt="Litestar Awesome Logo - Dark" width="100%" height="auto" />
  <!-- github-banner-end -->
</p>
<!-- markdownlint-restore -->

<div align="center">
<!-- prettier-ignore-start -->
<!-- markdown-link-check-disable -->

| Project   |     | Status                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| --------- | :-- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CI/CD     |     | [![CI](https://github.com/litestar-org/awesome-litestar/actions/workflows/ci.yml/badge.svg)](https://github.com/litestar-org/awesome-litestar/actions/workflows/ci.yml) [![Link Check](https://github.com/litestar-org/awesome-litestar/actions/workflows/expired-links.yml/badge.svg)](https://github.com/litestar-org/awesome-litestar/actions/workflows/expired-links.yml)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Community |     | [![Reddit](https://img.shields.io/reddit/subreddit-subscribers/litestarapi?label=r%2FLitestar&logo=reddit&labelColor=202235&color=edb641&logoColor=edb641)](https://www.reddit.com/r/litestarapi) [![Discord](https://img.shields.io/discord/919193495116337154?labelColor=202235&color=edb641&label=chat%20on%20discord&logo=discord&logoColor=edb641)](https://discord.com/invite/X3FJqy8d2j) [![Matrix](https://img.shields.io/badge/chat%20on%20Matrix-bridged-202235?labelColor=202235&color=edb641&logo=matrix&logoColor=edb641)](https://matrix.to/#/#litestar:matrix.org) [![Twitter](https://img.shields.io/twitter/follow/LitestarAPI?labelColor=202235&color=edb641&logo=twitter&logoColor=edb641&style=flat)](https://x.com/LitestarAPI) [![Blog](https://img.shields.io/badge/Blog-litestar.dev-202235?logo=blogger&labelColor=202235&color=edb641&logoColor=edb641)](https://blog.litestar.dev)       |
| Meta      |     | [![Litestar Project](https://img.shields.io/badge/Litestar%20Org-%E2%AD%90%20Litestar-202235.svg?logo=python&labelColor=202235&color=edb641&logoColor=edb641)](https://github.com/litestar-org/awesome-litestar) [![Awesome](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/litestar-org/branding/main/assets/awesome.json)](https://github.com/litestar-org/awesome-litestar) [![License - MIT](https://img.shields.io/badge/license-MIT-202235.svg?logo=python&labelColor=202235&color=edb641&logoColor=edb641)](https://spdx.org/licenses/) [![Litestar Sponsors](https://img.shields.io/badge/Sponsor-%E2%9D%A4-%23edb641.svg?&logo=github&logoColor=edb641&labelColor=202235)](https://github.com/sponsors/litestar-org)                                                                                                                                                            |

<!-- prettier-ignore-end -->
</div>

<!--lint disable no-undefined-references-->

> [!IMPORTANT]\
> [**_Starlite has been renamed to Litestar_**](https://docs.litestar.dev/latest/release-notes/whats-new-2.html#starlite-litestar)

# Awesome Litestar

> A curated list of awesome things related to Litestar.

Effortlessly build performant APIs with [Litestar](https://litestar.dev/) - The powerful, lightweight and flexible ASGI
framework

[![Litestar Plugin Architecture](https://img.shields.io/badge/Litestar%20Plugin-%E2%AD%90%20Enabled-202235.svg?logo=python&labelColor=202235&color=edb641&logoColor=edb641)](https://docs.litestar.dev/latest/usage/plugins/index.html) repositories are marked with <sup>*</sup> to indicate they extend functionality through the plugin system.

<details>
  <summary>Table of Contents</summary>

<!--lint ignore awesome-list-item-->

- [Resources](#resources)
  - [Official Resources](#official-resources)
    - [Utils](#internal-utils)
  - [Third-Party Extensions](#third-party-extensions)
    - [Admin](#admin)
    - [Auth](#auth)
    - [Databases](#databases)
    - [Developer Tools](#developer-tools)
    - [Email](#email)
    - [GraphQL](#graphql)
    - [Utils](#utils)
  - [External Resources](#external-resources)
    - [Podcasts](#podcasts)
    - [Articles](#articles)
    - [Tutorials](#tutorials)
    - [Talks](#talks)
    - [Videos](#videos)
    - [Best Practices](#best-practices)
  - [Hosting](#hosting)
    - [PaaS](#paas)
    - [IaaS](#iaas)
    - [Serverless](#serverless)
  - [Projects](#projects)
    - [Boilerplate](#boilerplate)
    - [Docker Images](#docker-images)
    - [Open Source Projects](#open-source-projects)

</details>

## Resources

<details open>
  <summary>
    <h2>Official</h2>
  </summary>

### Official Resources

<!-- markdown-link-check-disable -->
<!--lint ignore awesome-list-item-->

- [Documentation](https://docs.litestar.dev/) includes comprehensive API reference docs as well as usage guides.
- [Tutorial](https://docs.litestar.dev/latest/tutorials/) on Litestar, for people that are new to Litestar.
- [Source Code](https://github.com/litestar-org/litestar) is hosted on GitHub.
- Connect with the Litestar community on [Discord](https://discord.com/invite/X3FJqy8d2j), [Twitter](https://x.com/LitestarAPI), and [Reddit](https://www.reddit.com/r/litestarapi).
- [Litestar Blog](https://blog.litestar.dev/) - The official Litestar blog.
<!-- markdown-link-check-enable -->

#### Internal Utils

- [`litestar-asyncpg`](https://github.com/litestar-org/litestar-asyncpg) - A plugin for the AsyncPG database driver.<sup>*</sup>
- [`litestar-vite`](https://github.com/litestar-org/litestar-vite) - A Vite adapter for Litestar.<sup>*</sup>
- [`litestar-piccolo`](https://github.com/litestar-org/litestar-piccolo) - A Piccolo ORM adapter for Litestar.<sup>*</sup>
- [`litestar-htmx`](https://github.com/litestar-org/litestar-htmx) - A plugin for HTMX integration.<sup>*</sup>
- [`litestar-email`](https://github.com/litestar-org/litestar-email) - Email integration with pluggable backends (SMTP, Resend, SendGrid, Mailgun).<sup>*</sup>
- [`litestar-oracledb`](https://github.com/litestar-org/litestar-oracledb) - An Oracle Database plugin for Litestar.<sup>*</sup>
- [`litestar-django`](https://github.com/litestar-org/litestar-django) - Django model support for Litestar.<sup>*</sup>
- [`litestar-skills`](https://github.com/litestar-org/litestar-skills) - First-party agent skills, plugins, subagents, and slash commands for Litestar and its ecosystem; installs across Claude Code, Codex CLI, Cursor, Gemini CLI, and OpenCode.
- [`advanced-alchemy`](https://github.com/litestar-org/advanced-alchemy) - A carefully crafted, thoroughly tested, optimized companion library for SQLAlchemy with first-party Litestar integration.
- [`sqlspec`](https://github.com/litestar-org/sqlspec) - A query mapper for Python with first-party adapters for Litestar, FastAPI, Flask, and Starlette.
- [`polyfactory`](https://github.com/litestar-org/polyfactory) - Simple and powerful factories for mock data generation.
- [`pytest-databases`](https://github.com/litestar-org/pytest-databases) - Reusable database fixtures for any and all databases.
- [`fast-query-parsers`](https://github.com/litestar-org/fast-query-parsers) - Ultra-fast query string and url-encoded form-data parsers.
- [`type-lens`](https://github.com/litestar-org/type-lens) - Runtime type introspection utilities.

##### Built-in Extensions

This section is highlighting built-in extensions that are part of the Litestar standard library
that you would normally find as third-party extensions in other frameworks.

- [HTMX](https://docs.litestar.dev/latest/usage/htmx)
- [Websockets](https://docs.litestar.dev/latest/usage/websockets.html)
- [OpenTelemetry Instrumentation](https://docs.litestar.dev/latest/reference/plugins/opentelemetry.html)
- [Prometheus Instrumentation](https://docs.litestar.dev/latest/usage/metrics/prometheus.html)

</details>

<details open>
  <summary>
    <h2>Third-Party</h2>
  </summary>

## Third-Party Extensions

### General

- [`dishka`](https://github.com/reagento/dishka) - Cute DI framework with agreeable API and everything you need, including [Litestar integration](https://dishka.readthedocs.io/en/stable/integrations/index.html).
- [`modern-di`](https://github.com/modern-python/modern-di) - Dependency injection framework with IoC container and scopes, including [Litestar integration](https://github.com/modern-python/modern-di-litestar).
- [`litestar-faststream`](https://github.com/hasansezertasan/litestar-faststream) - Integrates FastStream deeply into Litestar applications, bringing HTTP routes and message handlers together in the same controllers.<sup>*</sup>
- [`litestar-MQTT`](https://github.com/Alurith/litestar-mqtt) - A plugin for the MQTT protocol.
- [`litestar-saq`](https://github.com/litestar-org/litestar-saq) - A plugin for the [SAQ job queuing framework](https://github.com/tobymao/saq).<sup>*</sup>
- [`litestar-taskiq`](https://github.com/taskiq-python/taskiq-litestar) - [Taskiq](https://taskiq-python.github.io/) integration for Litestar.
- [`litestar-psycopg`](https://github.com/Kumokage/litestar-psycopg) - A plugin for the [Psycopg](https://www.psycopg.org/psycopg3/docs/) database driver.
- [`litestar-aiosql`](https://github.com/cofin/litestar-aiosql) - A plugin for the [aiosql](https://github.com/nackjicholson/aiosql) database query builder.<sup>*</sup>
- [`litestar-granian`](https://github.com/cofin/litestar-granian) - A plugin for the [Granian](https://github.com/emmett-framework/granian) HTTP server, written in Rust.<sup>*</sup>
- [`litestar-svcs`](https://github.com/vkcku/litestar-svcs) - A plugin for the [SVCS](https://github.com/hynek/svcs) service locater/dependency injection library.<sup>*</sup>
- [`litestar-saq-htmx`](https://github.com/euri10/litestar_saq_htmx) - Proof of concept using SAQ, Litestar, HTMX, and Server-Sent events for a simple SAQ job monitor.
- [`litestar-mcp`](https://github.com/cofin/litestar-mcp) - A plugin exposing route handlers as Model Context Protocol (MCP) tools and resources for AI agents.<sup>*</sup>
- [`litestar-socketify`](https://github.com/cofin/litestar-socketify) - A plugin for the [Socketify](https://github.com/cirospaciari/socketify.py) HTTP server.<sup>*</sup>
- [`litestar-httpx-oauth`](https://github.com/cofin/litestar-httpx-oauth) - HTTPX OAuth integration for Litestar.<sup>*</sup>

### Admin

- [adminsite](https://github.com/nimaxin/adminsite) - Admin panel for SQLAlchemy 2.0, mounted straight into Litestar.
- [Piccolo Admin](https://github.com/piccolo-orm/piccolo_admin) - A powerful and modern admin GUI, using the Piccolo
  ORM.
- [SQLAdminPlugin](https://github.com/peterschutt/sqladmin-litestar-plugin) - Integrates SQLAdmin with a Litestar application.
- [StarletteAdminPlugin](https://github.com/noamsto/starlette-admin-litestar-plugin) - Integrates Starlette Admin with a Litestar application.

### Auth

- [`litestar-users`](https://github.com/mvbosch/litestar-users) - Authentication and user management for the
  Litestar framework.<sup>*</sup>
- [`litestar-auth`](https://github.com/ZYLVEXT/litestar-auth) - Production-ready authentication and authorization library for Litestar with JWT, password hashing, SQLAlchemy/Advanced Alchemy integration, optional Redis session storage, OAuth, and TOTP support.

### Databases

#### ORMs

- [Piccolo](https://github.com/piccolo-orm/piccolo) - An async ORM and query builder, supporting Postgres and SQLite,
  with batteries (migrations, security, etc).
  - [Litestar Docs - Piccolo](https://docs.litestar.dev/latest/usage/databases/piccolo.html) - Documentation on using
    Piccolo with Litestar.
  - [Litestar Example](https://github.com/sinisaos/litestar-piccolo) - Using Litestar withPiccolo.

#### ODMs

<!--lint disable no-undefined-references-->

> [!NOTE]
> TODO

### Monitoring

- [`apitally`](https://github.com/apitally/apitally-py) - An OpenTelemetry-based plugin for API monitoring with [Apitally](https://apitally.io/litestar), including metrics, request logs, traces and alerts.<sup>*</sup>

### Other

- [`interlock-cb`](https://github.com/bagowix/interlock) - A modern circuit breaker for Python with sync and async support and a [Litestar integration](https://github.com/bagowix/interlock/blob/main/docs/integrations/litestar.md).
- [`litestar-nano-pay`](https://github.com/dhyabi2/litestar-nano-pay) - Middleware that charges route handlers in Nano (XNO) with x402-style 402 responses, priced through handler `opt` and verified against your own Nano node.

#### Developer Tools

- [`pytest-queryguard`](https://github.com/MaciejZiel/pytest-queryguard) - A pytest plugin that fails tests sending N+1 queries through SQLAlchemy 2 and enforces per-test query budgets, with a [Litestar recipe](https://maciejziel.github.io/pytest-queryguard/recipes-litestar.html).

#### Email

#### GraphQL

- [`strawberry-graphql`](https://strawberry.rocks/docs/integrations/litestar) - A Strawberry integration for Litestar to use GraphQL in your applications.

#### Utils

- [`imgproxykit`](https://github.com/wemake-services/imgproxykit) - A typed Python toolkit for building imgproxy URLs with a Litestar plugin for client injection.<sup>*</sup>

</details>

<details open>
  <summary>
    <h2>External</h2>
  </summary>

### External Resources

### Podcasts

- [Talk Python to me #433](https://talkpython.fm/episodes/show/433/litestar-effortlessly-build-performant-apis)

### Articles

- [Create a Websocket Chat App](https://blog.litestar.dev/creating-a-websockets-chat-in-just-30-lines-with-litestar-2ca0f3767a47) - A quick post on creating a websocket chat app with Litestar in 30 lines of code.
- [Creating a universal template (Russian)](https://habr.com/ru/companies/pt/articles/820171/) - An article about template built on the principles of clean architecture using Litestar, SqlAlchemy, Pydantic, dishka, FastStream.

### Tutorials
- [Litestar video series by R3ap3rPy](https://www.youtube.com/watch?v=MCWwII_REY8&list=PLIO3UV9ODwNDYJVemuMB-obsUNON0-gpV)
- [Litestar Tutorial series by Ssali Jonathan](https://www.youtube.com/playlist?list=PLEt8Tae2spYncMXg-YJZfjk5Ls2PfQOBS)

### Talks

### Videos

- [BugBytes—Litestar for API development with Pydantic](https://www.youtube.com/watch?v=lK234IODJ9A)

### Best Practices

</details>

<details open>
  <summary>
    <h2>Hosting Litestar</h2>
  </summary>

### Hosting

#### PaaS

(Platforms-as-a-Service)

- [Railway](https://railway.com/deploy) - Search for `Litestar`.
- [Heroku](https://www.heroku.com/) - Deploy using Heroku.
- [AWS Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/) - Deploy using AWS.
- [Google App Engine](https://cloud.google.com/appengine) - Deploy using GCP.
- [Microsoft Azure App Service](https://azure.microsoft.com/en-us/products/app-service/) - Deploy using Azure.

#### IaaS

(Infrastructure-as-a-Service)

- [AWS EC2](https://aws.amazon.com/ec2/) - Deploy using AWS.
- [Google Compute Engine](https://cloud.google.com/compute) - Deploy using GCP.
- [Digital Ocean](https://www.digitalocean.com/) - Deploy using Digital Ocean.

#### Serverless

##### Frameworks

- [Chalice](https://github.com/aws/chalice) - Python Serverless Microframework for AWS.
- [Mangum](https://mangum.io/) - Adapter for running ASGI applications with AWS Lambda and API Gateway.
- [Vercel](https://vercel.com/) - Serverless Functions and Hosting.

##### Compute

- [AWS Lambda](https://aws.amazon.com/lambda/) - Serverless compute.
- [Google Cloud Functions](https://cloud.google.com/functions) - Serverless compute.
<!-- markdown-link-check-disable-next-line -->
- [Azure Functions](https://azure.microsoft.com/en-us/products/functions/) - Serverless compute.
- [Google Cloud Run](https://cloud.google.com/run) - Serverless compute.

</details>

<details open>
  <summary>
    <h2>Example and Reference Projects</h2>
  </summary>

### Projects

#### Boilerplate

<!--lint ignore awesome-list-item-->

- [Litestar Fullstack with Vite, VueJS, Redis, PostgreSQL, and more](https://github.com/litestar-org/litestar-fullstack) - Made by [@cofin](https://github.com/cofin/).
- [Example Litestar Service](https://github.com/andy-takker/example-litestar-service) - Production-ready Litestar service template with clean architecture, dishka DI, JWT auth with RBAC, NATS via FastStream, and observability.
- [Litestar + SQLAlchemy 2 + PostgreSQL Template](https://github.com/modern-python/litestar-sqlalchemy-template) - Dockerized starter with dependency injection and Alembic. Made by [@modern-python](https://github.com/modern-python).
- [Litestar Fullstack with Inertia.js](https://github.com/litestar-org/litestar-fullstack-inertia) - A fully-functional reference application using Litestar, Inertia.js, and Advanced Alchemy.
- [Litestar Hello World](https://github.com/litestar-org/litestar-hello-world) - A minimal implementation of a Litestar application.
- [Litestar Ping CRM](https://github.com/cofin/litestar-pingcrm) - Ping CRM (Inertia.js) reference implementation for Litestar.
  <!--lint ignore awesome-list-item-->
- [Basic Litestar App](https://github.com/JacobCoffee/litestar-template) - Basic Litestar app with TailwindCSS.
- [Clean Architecture Litestar Project Template](https://github.com/Peopl3s/clean-architecture-litestar-project-template)
- [Hexagonal Architecture Litestar Project Example](https://github.com/Peopl3s/litestar-hexagonal-architecture-example)

#### Docker Images

<!--lint disable no-undefined-references-->

> [!NOTE]
> Coming Soon :)

#### Open Source Projects

- [Network Information API](https://github.com/JacobCoffee/niapi) - Toy app with TailwindCSS and HTMX.
- [Litestar with OAuth2 Example](https://github.com/johnfaucette/litestar-oauth2-example) - Example of using Litestar with OAuth2.
- [Oracle DB + Vertex AI Demo](https://github.com/cofin/oracledb-vertexai-demo) - Reference application using Google ADK and Oracle Database.
- [Cloud in a Bottle](https://github.com/cloud-in-a-bottle/cloud-in-a-bottle) - Self-hosted platform for deploying Git-sourced apps on your own server, with a Litestar control plane and dashboard.
- [GeoMetrikks](https://github.com/GilbN/geometrikks) - Self-hosted reverse-proxy log analyzer and live traffic map with a Litestar API, WebSocket feeds, CLI, React UI, and TimescaleDB with PostGIS.
</details>
