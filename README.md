# Agent Red Customer Experience

Agent Red Customer Experience answers visitors on a website and brings in the team when a person is needed. Agent Red is live, with a free trial. Paid plans follow.

Copyright (c) 2026 Michael Palmeter
SPDX-License-Identifier: MIT

This project is licensed under the [MIT License](LICENSE).

For licensing inquiries, email support@remakerdigital.com.

Start a free trial at https://www.agentredcx.ai/.

The guide for Agent Red is at https://agentredcx.com/docs/.

This snapshot runs seven core roles in one gateway process: intent classification, knowledge retrieval, response generation, a critic, escalation, analytics, and a co-pilot for staff.

The public source repository is [Remaker-Digital/agent-red-customer-experience](https://github.com/Remaker-Digital/agent-red-customer-experience).

The public source snapshot is v2.0.24. Michael Palmeter directed the project, and AI coding agents built it.

## Module development

This repository is also a standalone workspace for independently packaged modules. Read the [module developer README](modules/README.md) before starting work, then use [PUBLIC-DEVELOPMENT.md](PUBLIC-DEVELOPMENT.md) for repository provenance and owner-relayed task and handoff templates. The current [operator console example](modules/operator-console-mcp/README.md) demonstrates independent installation and synthetic testing against the published contract.

New module work stays within its assigned module folder and uses supported interfaces. The commercial project adopts pinned packages through compatibility checks; it does not merge this entire repository. The module catalog is open to new capabilities with clear contracts and verification.

## Try visitor chat

Open the chat launcher on the [Remaker Digital Contact page](https://www.remakerdigital.com/contact/). Try **Ways to work with us** or ask a question about Remaker Digital. The live demo follows its own release schedule and may serve a different version from this snapshot.

## Read the source

- [Widget entry point](widget/src/index.ts) mounts the launcher and conversation overlay.
- [Chat endpoints](src/chat/endpoints.py) handle chat requests and responses.
- [Tenant authentication](src/multi_tenant/auth.py) resolves tenant context from the request.
- [Chat pipeline](src/chat/pipeline/orchestrator.py) coordinates intent, retrieval, reply generation, and review.

## Build and test locally

Use Python 3.12 or newer. Run the offline unit tests from the root in an environment without cloud credentials. Tests that need excluded deployment files report why they were skipped.

```sh
python -m pip install -r requirements.txt -r requirements-test.txt
python -m pytest tests/unit -q
```

With Node.js 20.19 or newer, run the widget checks and compile its browser bundle.

```sh
npm --prefix widget ci
npm --prefix widget test
npm --prefix widget run typecheck
npm --prefix widget run build
```

Configuration examples use placeholders. The hosted service uses separate deployment and tenant settings. The local container recipe builds all frontend bundles from source using public base images. Run `docker compose up --build api` for local evaluation. Configure isolated development integrations for end-to-end scenarios; the offline tests inject synthetic clients.

## Checks

GitHub Actions runs on every push to `main` and on every pull request:

- Ruff, blocking on rules E and F, for `src` and `tests`
- Bandit on `src`
- Semgrep, using the Python, security-audit, and secrets rulesets
- pip-audit, with the two recorded waivers `PYSEC-2026-3740` and `CVE-2026-137940`
- The docs site build, markdown lint, and link check

These checks do not commit corrections. Before you publish a change, run `ruff check --fix src tests` and `ruff format src tests` locally. The private release pipeline is not in this repository.

Copyright (c) 2026 Michael Palmeter
SPDX-License-Identifier: MIT
