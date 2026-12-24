---
title: Texaryn roadmap
description: First stable release status, available capabilities, and evidence based follow ups.
---

Updated 24 December 2026

Texaryn is a framework-neutral TypeScript toolkit for schema-driven forms and standalone display documents. It turns JSON Schema into forms that can render in React, Angular, Vue, Svelte, SolidJS, or Web Components. Display documents present lists, tables, layouts, text, and actions handled by the application that uses Texaryn.

## Current status

The stable compatibility contract covers three packages. Listed versions are the npm releases at the time of this review.

1. [`@texaryn/core` 1.1.2](https://www.npmjs.com/package/@texaryn/core/v/1.1.2) provides document compilation, runtimes, and rendering infrastructure.
2. [`@texaryn/schema-json` 1.0.7](https://www.npmjs.com/package/@texaryn/schema-json/v/1.0.7) evaluates and validates JSON Schema.
3. [`@texaryn/react` 1.0.3](https://www.npmjs.com/package/@texaryn/react/v/1.0.3) provides React bindings, a renderer, and default widgets.

Nine other published packages provide optional framework, UI library, schema, and collaboration integrations. Each follows its own version. Packages below 1.0.0 remain pre-stable and may introduce breaking changes in minor releases. See the [package catalog](https://texaryn.github.io/texaryn/start/choose-packages/) for live npm versions and package purposes.

## What is available

**Forms and validation.** JSON Schema Draft 4, Draft 7, 2019-09, and 2020-12 are supported. Forms render through React, Angular, Vue, Svelte, SolidJS, and Web Components. Each renderer family has default widgets. React also has optional Bootstrap 5 and Material UI v9 widgets.

**Display documents.** Lists, tables, layouts, text, and actions handled by the application work without a form schema. Applications can update display documents as server data changes.

**Playground.** The visual form builder edits common field properties. The JSON editor remains available for advanced schemas.

**AI generation.** A versioned output format and examples help external models generate forms and display documents. Texaryn does not include an AI service or SDK.

**Array controls and collaboration.** Native drag and drop reorder includes accessible Up and Down controls. The optional Yjs integration supports shared scalar field edits.

These capabilities have shipped. Compatibility follows each package's version and support policy.

## What happens next

The [December field review](https://github.com/texaryn/texaryn/blob/main/docs/field-review-2026-12.md) puts the first priority on forms that save to an API. The priorities below are proposed and have no delivery dates.

### 1. Close the submission loop

Define how a host supplies field and form errors from a rejected save. Use the existing JSON Pointer mapping, inline errors, and accessible summary. An API example should show a field error, a form-level rejection, a network failure, and a successful retry. Exercise an array reorder and an edit made while a save is pending so a delayed response cannot attach to the wrong field or overwrite a newer draft. Preserve the existing submit callback contract.

### 2. Make renderer support verifiable

Publish a behavior matrix for the six bindings, including native form ownership, Enter to submit, summary focus, array controls, and tested browsers. Extend the existing Chromium gate with a small Firefox and WebKit submission and keyboard smoke test. Use one conditional form in React and a pre-stable binding to prove that a host can reuse the same schema and submission flow. Give Angular users a runnable example linked from the package guide.

### 3. Prove a migration and a display workflow

Add a JSON Forms migration recipe covering layout, visibility and disabled rules, custom renderers, data ownership, and cases that require application code. Use the same example to surface projection limits before implementation, especially tuples, arbitrary object keys, and unresolved unions. Pair it with a runnable settings or onboarding example that saves a form and shows the result in a display document with an application-owned action. This gives adopters a full path from schema to save to display.

### Evaluate with an adopter

Document recipes for dependent options and multi-step forms when an adopter brings a real flow. Consider runtime changes if the recipes expose a shared need. Use the existing generation contract for a runnable model-output example before considering streaming or protocol adapters. Promote an individual binding toward 1.0 when its packaged install, documented API, and browser behavior pass a consumer check.

Keep the existing decision gates. A shared plugin API needs two independent integrations with the same unmet need. Projection changes need a real schema the current boundary cannot represent. Document migration code needs a scheduled breaking change within a document family. Targeted diffing needs a measured workload over its interaction latency target. Additional widget packages and expanded visual authoring need a concrete adoption case.

## Where to start

1. [Try the playground](https://texaryn.github.io/texaryn/playground/).
2. [Follow the getting started guide](https://texaryn.github.io/texaryn/start/getting-started/).
3. [Browse packages and current npm versions](https://texaryn.github.io/texaryn/start/choose-packages/).
4. [View GitHub releases](https://github.com/texaryn/texaryn/releases).
5. [Report an issue or contribute](https://github.com/texaryn/texaryn/issues).

Read the [architecture overview](https://texaryn.github.io/texaryn/concepts/architecture/) for the current system design. The detailed research, decisions, and completed milestone record are preserved in the [engineering roadmap archive](https://github.com/texaryn/texaryn/blob/main/ROADMAP-ENGINEERING-ARCHIVE.md).
