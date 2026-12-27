# Turalyon

[![Build and Deploy](https://github.com/kumo-docs/turalyon/actions/workflows/master.yml/badge.svg)](https://github.com/kumo-docs/turalyon/actions/workflows/master.yml)

**Turalyon** is an independently maintained documentation project by Kumo, forked from the open-source documentation project of [Casdoor](https://github.com/casdoor/website).

Documentation website: <https://turalyon.docs.kumose.cc/>

## Project Origin and Licensing Boundaries

Turalyon is an independent fork of the open-source documentation project of [Casdoor](https://github.com/casdoor/website), maintained independently by Kumo.

This project exists to support Kumo's independent development, modularization, and reuse of open-source documentation infrastructure. It is not an official Casdoor project, product, or commercial offering.

### Open-Source Scope

This repository is limited to materials covered by their applicable open-source licenses.

It does not include Casdoor Enterprise Edition (EE), proprietary components, commercially restricted source code, or any commercial licensing rights associated with Casdoor.

The existence of this repository does not grant users or contributors any rights to Casdoor Enterprise Edition, commercial features, trademarks, services, or other proprietary materials.

### Commercial Licensing and Responsibility

Turalyon is an independently maintained open-source documentation project. **It does not provide, distribute, sublicense, or replace any Casdoor commercial or enterprise offering.**

If you require Casdoor Enterprise Edition features, commercial licensing, or commercial support, you must contact Casdoor directly and obtain the appropriate license or services from Casdoor.

Users and contributors are solely responsible for ensuring that their use, modification, distribution, and commercialization of this repository comply with the applicable licenses and third-party rights.

Kumo does not represent Casdoor, act as its licensing agent, or assume responsibility for Casdoor's commercial products, licensing arrangements, or services.

### Independent Maintenance

This project is independently maintained by Kumo. Its relationship with Casdoor is limited to the open-source origins of the project and the applicable licenses governing the original materials.

Original copyright notices, attribution requirements, and license obligations remain applicable to their respective materials. Third-party dependencies are governed by their own licenses.

## Technology Stack

- [Docusaurus](https://docusaurus.io/)
- [React](https://react.dev/)
- [GitHub Actions](https://github.com/features/actions)

## Get Started

### Requirements

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) 20+ LTS
- [Yarn](https://classic.yarnpkg.com/) 1.x

### Installation

Clone the repository:

```bash
git clone https://github.com/kumo-docs/turalyon.git
cd turalyon
```

Install dependencies:

```bash
yarn install
```

Start the development server:

```bash
yarn start
```

The documentation website will be available at `http://localhost:3000`.

## Contributing

Contributions are welcome. You can help improve Turalyon in several ways:

- **Documentation Writing:** Improve existing documentation or add new content.
- **Translation:** Help maintain and improve translated documentation.
- **Website Development:** Improve the documentation website, components, and infrastructure.

Please ensure that contributions comply with the applicable open-source licenses and do not introduce proprietary or commercially restricted materials.

### Documentation Writing

Documentation pages use Markdown or MDX.

Example frontmatter:

```yaml
---
title: Page Title
description: Page description
---
```

Please follow the existing documentation structure and conventions.

### Markdown Linting

Run the Markdown linter before submitting changes:

```bash
yarn lint:md
```

### Admonitions

Docusaurus admonitions are supported:

```md
:::note
This is a note.
:::

:::tip
This is a tip.
:::

:::warning
This is a warning.
:::
```

### JSX Components

The documentation supports JSX components, including Tabs.

When translating documentation, preserve JSX component names, properties, and structural syntax. Do not translate component identifiers or modify their behavior.

### Translation

Turalyon uses the Docusaurus i18n system.

Translation contributions should preserve the original document structure, frontmatter, links, code blocks, and JSX components.

The existing Crowdin translation workflow may be used where applicable.

## Website Development

For more information about the documentation framework and development workflow, see:

- [Docusaurus Documentation](https://docusaurus.io/docs)
- [Docusaurus i18n](https://docusaurus.io/docs/i18n/introduction)
- [Docusaurus Deployment](https://docusaurus.io/docs/deployment)

## License

This project follows the applicable open-source licenses of its original materials. See [LICENSE](./LICENSE) for details.

Original copyright notices and license requirements must be preserved. Third-party dependencies remain subject to their respective licenses.
