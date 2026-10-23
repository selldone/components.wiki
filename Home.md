# Selldone Components

![Selldone Components](https://raw.githubusercontent.com/selldone/components/main/_docs/images/banner-components.jpg)

**Selldone Components** (`@selldone/components-vue`) is the open-source library of pre-built **Vue 3** commerce
components behind [Selldone®](https://selldone.com) Business OS. It powers both the customer-facing
[Storefront](https://github.com/selldone/storefront) and the merchant dashboard: product cards, baskets, checkout and
payment widgets, order tracking, maps, charts, uploaders, article editors, community pages and hundreds of back-office
tools. Components are built with Vuetify 3 and talk to Selldone through the official SDKs.

## Start here

- New to the library? Read [Getting Started](Getting-Started).
- Want to know what `createComponents()` does? Read [Installation and Registration](Installation-and-Registration).
- Looking for a component? Browse [Component Families](Component-Families).
- Building a storefront or a dashboard screen? Read [Storefront vs Backoffice](Storefront-vs-Backoffice).

## Why prefixes?

Every component name starts with a letter that tells you who it is for:

| Prefix | Family | Folder |
|---|---|---|
| `S` | Storefront (customer-facing) | `storefront/` |
| `B` | Backoffice (merchant dashboard) | `backoffice/` |
| `U` | Generic UI | `ui/` |
| `C` | Community | `community/` |
| `L` | Landing / Page Builder (separate package) | [selldone/pagebuilder](https://github.com/selldone/pagebuilder) |

The prefix makes Selldone components easy to spot in templates, avoids name collisions with other libraries, and tells
you at a glance which SDK and context a component expects.

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Prerequisites, install, register and render a first component |
| [Installation and Registration](Installation-and-Registration) | Global mixin, components, directives and properties installed by `createComponents()` |
| [Component Families](Component-Families) | Folder structure, naming conventions and notable components in each family |
| [Storefront vs Backoffice](Storefront-vs-Backoffice) | Which SDKs, injections and store getters each family needs |
| [Theming and Styles](Theming-and-Styles) | Vuetify instance, theme colors, icon fonts, global SCSS |
| [Directives and Services](Directives-and-Services) | `v-copy`, `v-track`, `v-dragscroll`, `v-size`, `v-dynamic-scripts`, notifications, event bus, mixins |
| [FAQ](FAQ) | Common questions and troubleshooting |
| [Contribution Guide](contribution-guide) | How to contribute and develop locally |
| [Contact](contact) | Where to reach the Selldone team |

## Where it fits

Components is the shared UI layer of the Selldone open-source ecosystem. The
[Storefront](https://github.com/selldone/storefront) and the [Page Builder](https://github.com/selldone/pagebuilder)
are built on it; it calls Selldone APIs through the [Storefront SDK](https://github.com/selldone/storefront-sdk),
[Backoffice SDK](https://github.com/selldone/backoffice-sdk), [Vendor SDK](https://github.com/selldone/vendor-sdk) and
[Community SDK](https://github.com/selldone/community-sdk); and it uses models from [Core](https://github.com/selldone/core)
and texts from [Translate](https://github.com/selldone/translate).

[![Selldone open-source ecosystem](https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg)](https://github.com/selldone#ecosystem)

## Related projects

| Project | Documentation |
|---|---|
| [Storefront](https://github.com/selldone/storefront) | [Storefront wiki](https://github.com/selldone/storefront/wiki) |
| [Page Builder](https://github.com/selldone/pagebuilder) | [Page Builder wiki](https://github.com/selldone/pagebuilder/wiki) |
| [Storefront SDK](https://github.com/selldone/storefront-sdk) | [Storefront SDK wiki](https://github.com/selldone/storefront-sdk/wiki) |
| [Backoffice SDK](https://github.com/selldone/backoffice-sdk) | [Backoffice SDK wiki](https://github.com/selldone/backoffice-sdk/wiki) |
| [Core](https://github.com/selldone/core) | [Core wiki](https://github.com/selldone/core/wiki) |
| [Translate](https://github.com/selldone/translate) | [Translate wiki](https://github.com/selldone/translate/wiki) |

## Feedback and contributions

We are always improving the collection. Share feedback in [issues](https://github.com/selldone/components/issues),
read the [contribution guide](contribution-guide), or [contact us](contact).

## Next steps

- [Getting Started](Getting-Started)
- [Repository README](https://github.com/selldone/components#readme)
- [All Selldone repositories](https://github.com/selldone)
