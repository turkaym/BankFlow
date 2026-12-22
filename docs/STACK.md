# Verified Stack Baseline

Research date: **2026-12-22**. This is a compatibility baseline, not an installed-tool inventory. Exact pins marked `PIN` must be rechecked and locked when their first implementation task starts. No dependency was installed in BF-S0-01.

## Selection Policy

- Use Java 21 as the project runtime despite newer LTS releases because it is explicitly requested, broadly supported, and sufficient for the portfolio.
- Use Spring Boot dependency management; do not independently override Spring Security, Actuator, Micrometer, Flyway, JUnit, Mockito, or Testcontainers unless an incompatibility requires it.
- Select Spring Cloud by its official Boot compatibility table, then use its managed Gateway version.
- Pin all npm and test tools in lockfiles; pin container image digests for repeatable evidence after initial evaluation.
- Prefer current stable releases, but avoid a same-day major upgrade until a clean build, integration suite, and migration smoke prove compatibility.

## Compatibility Matrix

| Capability | Verified baseline / policy | Compatibility rationale | Pin status |
|---|---|---|---|
| Java | 21 LTS | Required project baseline; Spring Boot 4.2 supports Java 17-27. | 21 patch PIN |
| Spring Boot | 4.2.0 | Official stable docs support Java 21 and Maven 3.6.3+. | Candidate |
| Spring Cloud Gateway | Spring Cloud 2025.1 / Gateway 5.0.x for Boot 4.0/4.1; Boot 4.2 mapping must be rechecked | Cloud train and Boot are coupled; do not guess a 4.2 pairing. | PIN before gateway work |
| Spring Security | Boot-managed | Boot tests its dependency set; avoid independent pin. | BOM |
| PostgreSQL | 18.7 supported line | Mature supported major; choose current minor rather than new 19.0 for lower adoption risk. | 18.7 candidate |
| Flyway | Boot-managed with PostgreSQL module | Latest standalone is 13.15.0 and Java 17+; Boot compatibility wins. | BOM/PIN |
| Maven | 3.10.3 | Current recommended Maven 3 release; Boot requires 3.6.3+. | Candidate |
| React | 19.3 stable | Official stable channel; pair verification occurs in frontend lockfile. | Candidate |
| TypeScript | 7.1 | Official current npm version; project-local install and lockfile required. | Candidate |
| Vite | 8.4.2 | Official docs list React TS template and Node 20.19+/22.12+. | Candidate |
| Tailwind CSS | 4.3 | Official Vite plugin integration. | Candidate |
| React Router | 8.5.5 | Official changelog current release; use client/data APIs only initially. | Candidate |
| JUnit | Boot-managed; current 6.1.3 | JUnit 6 requires Java 17; Boot 4.2 manages the compatible generation. | BOM |
| Mockito | Boot-managed; current 5.25.0 | Current release includes JUnit 6 compatibility work; BOM first. | BOM |
| Testcontainers | Boot-managed; current Java 2.0.5 | Requires a container runtime; verify Boot integration and Docker locally. | BOM |
| REST Assured | Current Maven Central version at implementation | Official GitHub has no release objects; exact stable could not be responsibly confirmed here. | PIN |
| Playwright | 1.66.1 | Current official release; Node 20+; package and browser binaries move together. | Candidate |
| Appium | Appium 4 family | Official docs require Node `^22.22.2 || ^24.15.0 || >=26`; driver versions are separate. | PIN server+driver |
| JMeter | 5.6.3 | Official current page recommends Java 17+; compatible with Java 21. | Candidate |
| k6 | 2.3.0 | Latest official release-note entry; standalone Go binary avoids JVM coupling. | Candidate |
| WireMock | 3.13.3 | Current security-fix release; Java/JUnit support documented. | Candidate |
| Resilience4j | 2.4.0 | Release explicitly adds Spring Boot 4 / Cloud 5 support. | Candidate |
| Actuator | Boot-managed | Native production-ready endpoints and observability integration. | BOM |
| Micrometer | Boot-managed; standalone current 1.18.1 | Spring Boot integration is authoritative over standalone latest. | BOM |
| Prometheus | 3.13.7 LTS | Prefer listed LTS over 3.17.0 latest for a stable local baseline. | Candidate |
| Grafana | OSS 13.4.1 | Current download version; use OSS, not paid/cloud features. | Candidate |
| OpenTelemetry Java | 1.69.1 | Current stable traces, metrics, and logs; prefer Boot/Micrometer bridge where managed. | BOM/PIN |
| JaCoCo | 0.8.16 | Latest release (not snapshot), supports Java 27 and therefore Java 21 bytecode. | Candidate |
| SonarQube | Community Build/current compatible family; server 2026.6 docs | Local optional profile is resource-heavy; exact image digest and scanner pair pinned later. | PIN |
| Docker Compose | 5.8.1 | Current official release; BF-S0-03 must validate the local installed implementation. | Candidate |
| GitHub Actions | Service; pin actions by full commit SHA | Runner images are mutable; record image and tool versions in evidence. | PIN actions |
| Azure Pipelines | Service; current agent only | Hosted VMs are fresh and mutable; YAML is portfolio comparison, no remote run promised. | PIN tasks/images |

## Node Baseline Constraint

Vite and Playwright permit Node 20+, but current Appium 4 requires newer ranges. If Appium shares the toolchain, use an active Node 24 LTS patch that satisfies Appium and verify Vite/Playwright. Otherwise isolate Appium in its own pinned tool environment. This prevents the mobile tool from silently forcing every frontend job to upgrade.

## Primary Sources

- Java support roadmap: https://www.oracle.com/java/technologies/java-se-support-roadmap.html
- Spring Boot requirements: https://docs.spring.io/spring-boot/system-requirements.html
- Spring Cloud mapping: https://github.com/spring-cloud/spring-cloud-release/wiki/Supported-Versions
- PostgreSQL policy: https://www.postgresql.org/support/versioning/
- Flyway notes: https://documentation.red-gate.com/fd/release-notes-for-flyway-engine-179732572.html
- Maven downloads: https://maven.apache.org/download.cgi
- React versions: https://react.dev/versions
- TypeScript downloads: https://www.typescriptlang.org/download/
- Vite guide: https://vite.dev/guide/
- Tailwind Vite guide: https://tailwindcss.com/docs/installation/using-vite
- React Router changelog: https://reactrouter.com/changelog
- JUnit guide: https://docs.junit.org/current/user-guide/
- Mockito releases: https://github.com/mockito/mockito/releases/latest
- Testcontainers releases: https://github.com/testcontainers/testcontainers-java/releases/latest
- REST Assured repository: https://github.com/rest-assured/rest-assured
- Playwright releases: https://github.com/microsoft/playwright/releases/latest
- Appium requirements: https://appium.io/docs/en/latest/quickstart/requirements/
- JMeter changes: https://jmeter.apache.org/changes.html
- k6 release notes: https://grafana.com/docs/k6/latest/release-notes/
- WireMock releases: https://github.com/wiremock/wiremock/releases/latest
- Resilience4j releases: https://github.com/resilience4j/resilience4j/releases/latest
- Micrometer docs: https://docs.micrometer.io/micrometer/reference/
- Prometheus downloads: https://prometheus.io/download/
- Grafana downloads: https://grafana.com/grafana/download
- OpenTelemetry Java: https://opentelemetry.io/docs/languages/java/
- JaCoCo changes: https://www.jacoco.org/jacoco/trunk/doc/changes.html
- SonarQube requirements: https://docs.sonarsource.com/sonarqube-server/latest/setup-and-upgrade/installation-requirements/overview/
- Docker Compose releases: https://docs.docker.com/compose/releases/release-notes/
- GitHub-hosted runners: https://docs.github.com/en/actions/reference/runners/github-hosted-runners
- Azure Pipelines agents: https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/agents

## Implementation Gate

Before adding a tool: revisit its primary source, choose the exact stable pin, record license/security implications, run its version command, execute the smallest meaningful check, and update this matrix with observed compatibility. A source URL alone is not execution evidence.
