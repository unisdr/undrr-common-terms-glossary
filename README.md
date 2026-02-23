# UNDRR Common Terms Glossary

A shared, multilingual glossary of disaster risk reduction (DRR) terminology maintained by UNDRR using [its Weblate instance](https://tools.undrr.org/weblate/projects/common/). It keeps translations of common concepts (hazards, disaster risk, prevention, resilience) consistent across UNDRR digital products.

Note: the glossary is currently under active pre-development as of Feb 2026 and is not yet publicly usable.

[Internal GitLab tracking issue #2638](https://gitlab.com/undrr/web-backlog/-/issues/2638)

## About

This glossary covers common DRR terms that appear across UNDRR's work. These are domain-specific concepts (hazard, vulnerability, exposure, resilience) rather than generic software interface strings (file, save, edit).

Agreed-upon translations of these terms keep UNDRR websites, publications, and tools consistent across languages.

**A note on naming:** The term "glossary" is used in two different contexts here. The [UNDRR DRR Glossary](https://www.undrr.org/drr-glossary) is the official terminology reference derived from the Sendai Framework — a narrower, curated set of definitions. This project is a Weblate-based translation management effort that draws on those terms (and others) for day-to-day multilingual content production. The Weblate project also has a component called "glossary," which refers to [Weblate's built-in glossary feature](https://docs.weblate.org/en/latest/user/glossary.html), described below.

## How it works

The work lives in three places:

1. **This GitHub repository** ([unisdr/undrr-common-terms-glossary](https://github.com/unisdr/undrr-common-terms-glossary)) — documentation, issue tracking, and project artifacts
2. **Weblate project** ([tools.undrr.org/weblate/projects/common/](https://tools.undrr.org/weblate/projects/common/)) — where the glossary content lives and gets translated
3. **GitLab web-backlog** — internal implementation tracking

## Using the Weblate components

The Weblate project has two components with different purposes.

### `glossary` — term translations

**URL:** [tools.undrr.org/weblate/projects/common/glossary/](https://tools.undrr.org/weblate/projects/common/glossary/)

This uses Weblate's [built-in glossary feature](https://docs.weblate.org/en/latest/user/glossary.html). Entries are short term-translation pairs:

> **hazard** → _peligro_ (es), _danger_ (fr)

When a translator is working on any other UNDRR content in Weblate and encounters a matching word, the glossary term and its agreed translation appear automatically in the sidebar. This helps translators use consistent terminology without having to look it up.

### `prod` — full definitions

**URL:** [tools.undrr.org/weblate/projects/common/prod/](https://tools.undrr.org/weblate/projects/common/prod/)

This is a standard Weblate translation component for full definitions and descriptions of DRR terms, the kind that appear in publications, websites, or training materials.

> **hazard**: "A process, phenomenon or human activity that may cause loss of life, injury or other health impacts, property damage, social and economic disruption or environmental degradation."

These definitions are translated as complete texts into each target language.

### When to use which

| Scenario                            | `glossary` | `prod` |
| ----------------------------------- | ---------- | ------ |
| Short term + its translation        | x          |        |
| Full definition of a term           |            | x      |
| In-context help for translators     | x          |        |
| Authoritative definitions for reuse |            | x      |
| Both aspects needed for a term      | x          | x      |

Many terms will have entries in both components: a short translation in `glossary` for translator assistance, and a full definition in `prod` for reference and publication. That overlap is fine.

## Expanding beyond the common project

Not everything belongs in `common`. As UNDRR's translation work grows, some terminology or content will need its own home. There are two ways to organize that in Weblate.

### Add a component to `common`

Add a new component within this project when the content is **shared vocabulary useful across all UNDRR translation work**. Components inside `common` automatically share the glossary sidebar and are typically maintained by the same team.

Examples:

- **Hazard types** — a standardized list of hazard names (earthquake, flood, drought, tropical cyclone, etc.) used across many UNDRR products
- **Country and region names** — agreed translations of geographic names as used in UNDRR context
- **Sendai Framework targets** — the seven global targets and their standard phrasing

### Create a separate Weblate project

Create a new project when the content is a **distinct body of work with its own translation team, timeline, or workflow**. Separate projects can still consume the `common` glossary via Weblate's [glossary sharing](https://docs.weblate.org/en/latest/user/glossary.html) settings, so translators still see the agreed DRR terms in their sidebar.

Examples:

- **GAR 2026** — a flagship report with hundreds of paragraphs to translate, its own editorial team, and a publication deadline
- **Hazard Information Profiles (HIPs)** — a large, structured content set with specialized terminology and a dedicated review process
- **PreventionWeb editorial content** — ongoing website content with its own publishing cadence

### Deciding which approach to use

| Question                                            | If yes → `common` component | If yes → separate project |
| --------------------------------------------------- | --------------------------- | ------------------------- |
| Is this shared vocabulary used across products?     | x                           |                           |
| Is it a large body of content (report, website)?    |                             | x                         |
| Does it have its own translation team?              |                             | x                         |
| Does it have a distinct deadline or release cycle?  |                             | x                         |
| Would all UNDRR translators benefit from seeing it? | x                           |                           |

## Resources

- [Weblate project: Common](https://tools.undrr.org/weblate/projects/common/)
- [Weblate glossary documentation](https://docs.weblate.org/en/latest/user/glossary.html)
- [UNDRR DRR Glossary / Sendai Framework Terminology](https://www.undrr.org/drr-glossary/terminology) (narrower scope, terms inform this work)
- [GitLab tracking issue #2638](https://gitlab.com/undrr/web-backlog/-/issues/2638)

## Roadmap

- **Phase 1** (current): Project setup — Weblate project, documentation, tracking
- **Phase 2**: Seed core terms and definitions into both components
- **Phase 3**: Begin translations in priority languages
- **Phase 4**: Integration with other UNDRR Weblate projects and governance process

## License

This project is dual-licensed:

- [Apache License 2.0](LICENSE-APACHE-2.0) — for code and configuration
- [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE-CC-BY-SA-4.0) (CC-BY-SA 4.0) — for glossary content, definitions, and documentation
