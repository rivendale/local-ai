# local-ai

> **Consolidated (2026-12-17):** Active maintenance of our AI-agent hygiene and data-boundary guidance has moved to **[rivendale/overbuilt](https://github.com/rivendale/overbuilt)** (see [`SECURITY-AUDIT.md`](https://github.com/rivendale/overbuilt/blob/main/SECURITY-AUDIT.md)) and **[resourcehub.net](https://resourcehub.net/)** for vetted open-source tools. This repository is preserved as a read-only reference (including its offline synthetic PII detector bake-off).

> Part of a set of public repos maintained separately. Start at
> [hsi-operator](https://github.com/rivendale/hsi-operator): it says what each one is for and
> when to read it.

Run AI on your own hardware so private information never leaves the machine: open models and
the runtimes that serve them, a small local classifier for routing and triage, private document
search, and tools for finding and removing personal information before anything reaches a hosted
model.

**The rule this repository is built around:** if data may never reach a third party, the model,
the search index and every tool that touches it run locally, with telemetry off, and you can show
that nothing left the machine. Recommending a local tool is not enough; its phone-home defaults are
stated next to it.

Contents are being added through reviewed pull requests. Every version, license and default is
dated and linked to the source it was read from.

- [`models/`](models/README.md): runtimes and open models by hardware (CPU only, NVIDIA, AMD, integrated graphics),
  what an AMD card without CUDA can and cannot run, and how to prove the GPU did the work. It also
  says how the maintainer chose the one model in its private lane.
- [`classifiers/`](classifiers/README.md): a small local model that picks one option from a list, for routing and triage.
- [`search/`](search/README.md): private document search and question answering over your own files.
- [`pii/`](pii/README.md): detecting, redacting and pseudonymizing personal information, with an offline
  [bake-off](pii/bakeoff/README.md) of detectors on synthetic data; local speech and OCR.
- [`advisers.md`](advisers.md): notes for regulated firms (for example SEC-registered investment advisers) on what
  a local-first setup helps with and what it does not. Not legal advice.

## Continuing work with an agent

Read [AGENTS.md](AGENTS.md) for this repository's working rules. Use the current
checkout and the linked source dates, rather than a summary from an older session.
Keep project-specific state and tool readiness in the project that uses this
guidance; this repository does not certify an installation or a deployed service.

CI: [`pii-bakeoff.yml`](.github/workflows/pii-bakeoff.yml) runs the bake-off's offline checks, and
[`hygiene.yml`](.github/workflows/hygiene.yml) runs the shared rivendale hygiene check, configured in [`.hygiene.json`](.hygiene.json).

MIT licensed. Third-party projects keep their own licenses; read each one before you use it.
