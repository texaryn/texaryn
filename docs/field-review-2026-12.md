# Texaryn field review

24 December 2026

Texaryn fits teams that already own their data schemas and design system and need to render the same form behavior in more than one framework. The strongest product story is a shared form runtime with inspectable projection, plus standalone display documents for the same application. The biggest gap is saving a form to a real API and showing its response where the user can act on it. [Repository snapshot](https://github.com/texaryn/texaryn/tree/40938b4729f4c9ba92b2602d4257714e6b4dda35) · [Display documents guide](https://texaryn.github.io/texaryn/guides/display-documents/)

## What the field offers

| Tool | What it offers | Implication for Texaryn |
| --- | --- | --- |
| JSON Forms | Separate data and UI schemas, declarative visibility and enablement rules, external validation errors, and a published renderer matrix across React, Angular, and Vue. [Rules](https://jsonforms.io/docs/uischema/rules/) · [Validation](https://jsonforms.io/docs/validation/) · [Renderer sets](https://jsonforms.io/docs/renderer-sets/) | Closest comparison for teams sharing schemas across frameworks. A migration recipe and a tested behavior matrix would make a Texaryn evaluation concrete. |
| React JSON Schema Form | React widgets and templates, per-item UI configuration, and a documented way to merge application errors with schema errors. [Form props](https://rjsf-team.github.io/react-jsonschema-form/docs/api-reference/form-props/) · [Dynamic UI schema](https://rjsf-team.github.io/react-jsonschema-form/docs/api-reference/dynamic-ui-schema-examples/) | Texaryn has a migration guide. Server errors and custom validation are explicit gaps for React adopters. [Texaryn migration guide](https://texaryn.github.io/texaryn/guides/migrating-from-rjsf/) |
| SurveyJS | Multi-page flows, calculations, dynamic choices, and visual authoring around a SurveyJS form definition. [Form Library overview](https://surveyjs.io/form-library/documentation/overview) | Test demand for dependent choices and multi-step flows with host-owned recipes. Texaryn's playground already handles common scalar authoring, JSON editing, and schema sharing. |
| A2UI and json-render | A2UI uses catalogs that describe available components and functions. json-render documents catalog-constrained components and actions with progressive rendering. [A2UI catalogs](https://a2ui.org/concepts/catalogs/) · [json-render](https://json-render.dev/) | Texaryn has a versioned generation contract and host-owned actions. A runnable example that accepts a generated form or display document would show what teams can use today. [Texaryn generation guide](https://texaryn.github.io/texaryn/guides/ai-generation/) |

## What the checks showed

- **Published packages.** A clean npm consumer installed core 1.1.2, schema-json 1.0.7, and React binding 1.0.3. It rendered a seeded field and submitted its valid data. Returning a structured field error from the submit handler recorded success. Rejecting with that error exposed a submission exception. The field message was absent from the default rendering in both cases. [Submission guide](https://texaryn.github.io/texaryn/guides/validation-and-submission/) · [Runtime source](https://github.com/texaryn/texaryn/blob/40938b4729f4c9ba92b2602d4257714e6b4dda35/packages/core/src/runtime/runtime.ts#L664-L681)
- **Live playground in Chrome.** An invalid submission focused the error summary and associated the inline error with the input through `aria-describedby`. Switching from React to Vue kept the entered value. The renderer menu offered five binding families. Angular has a published binding and a setup guide. [Submission example](https://texaryn.github.io/texaryn/playground/runtime-submission/) · [Angular guide](https://texaryn.github.io/texaryn/guides/angular/)
- **Renderer support.** The release contract names Chromium as the browser in the release gate. Renderer setup is documented by framework. A single behavior matrix for native form ownership, Enter to submit, summary focus, and tested browsers would make those contracts easier to compare. Browser parity beyond the Chrome spot check is unverified in this review. [Stable release contract](https://github.com/texaryn/texaryn/blob/40938b4729f4c9ba92b2602d4257714e6b4dda35/docs/adr/023-first-stable-release-contract.md#L43-L49) · [Package guide](https://texaryn.github.io/texaryn/start/choose-packages/)
- **Schema portability.** Texaryn publishes validation conformance by dialect. The projection guide documents tuple arrays, arbitrary object keys, and unresolved primitive alternatives as cases that require application decisions. A migration example using those schemas would help teams catch incompatibilities before writing widgets. [Validation conformance](https://texaryn.github.io/texaryn/guides/json-schema-conformance/) · [Projection support](https://texaryn.github.io/texaryn/guides/json-schema-support/#form-generation-capabilities)

## Priority

1. Make API field and form errors part of the ordinary submit and retry flow.
2. Verify and document shared behavior across bindings, including keyboard submission and browser scope.
3. Give evaluators one migration recipe and one end-to-end example that connects a saved form to a display document.

Priorities reflect the published interfaces, documentation, and spot checks above. Demand for multi-step flows, dependent options, broader authoring, or AI protocol integration still needs input from adopters. [Product roadmap](../ROADMAP.md)
