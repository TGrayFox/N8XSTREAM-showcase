![N8XSTREAM — EKN8XT project cover](assets/preview.svg)

# N8XSTREAM

**A private media library, explained across client and server.**

[Overview](#project-overview) · [Architecture](#system-architecture) · [Screenshot](#authentic-application-screenshot) · [Validation](#testing-and-validation) · [Roadmap](#future-roadmap)

## Project overview

N8XSTREAM is a private media-library project with a Python/FastAPI server, a local catalog and web and native client sources. This showcase describes the reviewed local integration candidate; it does not imply that all client work has been merged into the private remote default branch.

This is a documentation showcase. The original application remains private; no executable application, private source history or production configuration is distributed here.

## Project vision and objectives

Make a personal media collection accessible through a consistent API and suitable clients, without exposing library contents, media files or runtime credentials in the public presentation.

## Key features

| Area | Implemented state and evidence boundary |
| --- | --- |
| Media indexing and catalog APIs | Present in the reviewed server source. |
| Sorting and pagination | Implemented behavior covered within the earlier server and JavaScript test runs. |
| Web interface | Captured with a new empty catalog; no private titles or media used. |
| Playback-related API and client code | Present in source; codec and device playback acceptance remain separate. |
| Native client sources | Present in the local integration candidate; no full native-platform acceptance is claimed. |

## Technology stack

**Python** · **FastAPI** · **SQLAlchemy** · **SQLite** · **JavaScript** · **Kotlin**

These technologies describe the reviewed project, rather than a claim of independent mastery or a list of earned qualifications.

## System architecture

Clients request catalog and playback-related data through FastAPI routes. Service and repository layers mediate access to the SQLite catalog, populated through indexing. The native-client edge identifies source-level integration work; it does not represent a completed device test.

![N8XSTREAM conceptual component overview](assets/architecture.svg)

```mermaid
flowchart LR
  WEB["Web client"] --> API["FastAPI routes"]
  NATIVE["Native client sources — acceptance pending"] -.-> API
  API --> SVC["Services and repositories"]
  SVC --> DB["SQLite catalog"]
  SCAN["Media indexing"] --> DB
```

[Architecture notes and integration boundaries](docs/architecture.md)

## Authentic application screenshot

![Original N8XSTREAM local application capture with third-party logos pixelated](assets/screenshots/application-redacted.png)

Original local web interface with a new empty catalog. Third-party logos have been pixelated in this screenshot copy at Eric’s request. All pixels outside the documented redaction rectangle are unchanged. The application design itself was not modified. This image does not establish a production deployment or an accepted live integration.

[Capture context](docs/screenshots.md)

## My role and contributions

I set the product direction and required existing platform support to be preserved during selective integration. I explicitly required private media and runtime data to stay out of public materials. The integration selection and audit checks in this preparation were carried out by Codex; scanner, API and client authorship should be explained at the level of specific changes.

The application is developed with AI assistance. This presentation does not attribute every line of code to me or infer independent authorship from a commit author name. I discuss implementation contributions through concrete changes, the reasoning behind them and the checks performed.

## AI-assisted development

I use ChatGPT and Codex for planning, implementation support, debugging and test work. The audit runs quoted below and the preparation of this documentation were carried out by Codex. My product decisions, AI-generated implementation work and independently evidenced contributions are described separately.

## Technical challenges and solutions

### Integrating client work without importing private data

Prepare a selective local integration candidate and keep catalog databases, media metadata, logs and build artifacts outside the showcase.

### Constraining client destinations

The isolated TV utility tests address server URL boundaries and bearer-header handling with synthetic inputs.

### Keeping platform claims proportional to evidence

Distinguish server and JavaScript test results from codec, TV, Android, Xbox and Windows acceptance.

## Testing and validation

The following are recorded results from earlier local reviews, **not new full-application runs for this showcase**. The private implementation is not shipped with this repository, so these results cannot be reproduced from this documentation alone.

| Check | Recorded result | Scope |
| --- | --- | --- |
| Python suite | 286 passed | Earlier cleaned local export |
| JavaScript suite | 84 passed | Earlier cleaned local export |
| TV client boundary extraction | 3 passed | Phase 3 isolated synthetic tests |

[Validation scope and limitations](docs/validation.md)

## Current development status

The application is functional and continuously developed according to Eric’s confirmed report. Technical acceptance and production readiness are separate assessments.

The default private remote repository and local integration candidate are distinct states. Native clients, codec behavior and real-device playback remain unverified in this review. Earlier test counts do not establish a streaming-service integration or rights to third-party media.



## Future roadmap

These are proposed next steps, not completed features or release commitments.

- Review the selective integration candidate before any main-branch merge.
- Accept native platforms and representative codec/playback paths separately.
- Extend client boundary cases with synthetic catalogs and error responses.
- Keep source, runtime catalog and media assets separated.

## About and links

**Eric Klauß — Aspiring Software Engineer | Full-Stack Development & AI Integration**

[Portfolio](https://ekn8xt.com) · [LinkedIn](https://www.linkedin.com/in/eric-klauss) · [GitHub](https://github.com/TGrayFox) · [WBS learning work](https://github.com/lane26independentmovies-gif)

## License and credits

No software or media license has been assigned to this showcase. Public availability alone does not grant reuse rights. Application imagery and any visible third-party marks remain subject to their respective rights. The original application interface is retained; the project cover and architecture graphics were prepared specifically for this presentation.
