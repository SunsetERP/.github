<p align="center">
  <a href="https://sunseterp.org/"><img src="./.assets/SunsetERP-logo.svg" alt="SunsetERP logo" width="160" height="160"></a>
</p>

<h1 align="center">SunsetERP</h1>

<p align="center">Apache OFBiz, ported to Quarkus.</p>

<p align="center">
  <a href="https://sunseterp.org/">Website</a> ·
  <a href="https://github.com/SunsetERP/SunsetERP">Code</a> ·
  <a href="https://github.com/SunsetERP/SunsetERP/discussions">Discussions</a> ·
  <a href="https://github.com/SunsetERP/SunsetERP/releases">Releases</a>
</p>

<p align="center">
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/license-Apache%202.0-b71e16" alt="License: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/status-alpha-b97a1c" alt="Status: alpha">
</p>

**SunsetERP** is an ERP built on the data model and business logic of
[Apache OFBiz](https://ofbiz.apache.org/), ported to [Quarkus](https://quarkus.io/).
It keeps the entities, services and applications that OFBiz users know. It runs them on
Java 25 as a plain jar or as a GraalVM native image. Every function is an API: REST and SOAP,
with an OpenAPI document. Keycloak handles sign-in.

## Status

Alpha. SunsetERP is not production-ready. APIs, configuration keys and module names still
change without notice. There is no stable release yet.

## Stack

- Runtime: Quarkus 3.40 on Java 25. JVM jar or GraalVM native image.
- Data and services: the Apache OFBiz entity engine and service engine, data model untouched.
- REST under `/sunseterp/v1`: HAL links, schema.org context, RFC 9457 Problem Details,
  OpenAPI 3.1. SOAP through Apache CXF, off by default.
- Authentication: Keycloak over OIDC. No login form of its own.
- Observability: OpenTelemetry traces, structured JSON logs, Micrometer metrics.
- Frontend, in progress: server-rendered on PatternFly 6 with htmx and Alpine.js through
  [quarkus-pha](https://github.com/SiteNetSoft/quarkus-pha). No React.
- Distribution: Maven Central under `org.sitenetsoft.sunseterp`, planned.

## Where things are

- Website: [sunseterp.org](https://sunseterp.org/). Documentation will be published there.
- Code: [SunsetERP/SunsetERP](https://github.com/SunsetERP/SunsetERP). The repository is
  moving to this organization. Until the move, the code lives in a private repository.
- Questions and announcements: [GitHub Discussions](https://github.com/SunsetERP/SunsetERP/discussions).
- Releases: [GitHub Releases](https://github.com/SunsetERP/SunsetERP/releases) and, later,
  Maven Central.
- License: [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).

Built by [SiteNetSoft](https://sitenetsoft.org/).
