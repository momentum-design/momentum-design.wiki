# Documentation Site

# Amazing Docs Sites for Design Systems

[Wanda Design System](https://design.wonderflow.ai/)

[Primitives - Radix UI](https://www.radix-ui.com/)

[Paste: The Design System for building Twilio customer experiences](https://paste.twilio.design/)

[Home](https://design-system.hpe.design/)

# Requirements

- Automatic API generation ⇒ tables with props.
  - needs to be customisable in terms of layout
  - expandable
- Accessibility table
  - what keyboard interactions are currently available
  - would be nice to be fully automated
  - would be nice to have status for each accessibility interaction (if it’s currently working/ broken etc) via test reports.
- searchable via algolia
- code + live example
  - copy paste support
  - live editable? (maybe not)
- Design + Development, single source of truth
  - Component design docs (could be merged with developer docs?)
  - Designers need an easy way to contribute (CMS?)
  - We already have all the design data as JSON format, so we can easily map all the style guides

## Tooling?

| **Name**                                | MDX                                                                                            | Gatsby                                                       | Next.js                                                 | Astro                                                                                                                                                     | Docosaurus                                              | Remix                                                                                                            |
| ----------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Details**                             | MDX is a popular technology to write documentation in Markdown enriched with React components. | Static site generators, not necessarily targeted to DOCS.    | Next.js is another very popular hybrid React framework. | Astro is a static site generator that can embed components in different frameworks. It also have great support for Markdown with components close to MDX. | Build optimized websites quickly, focus on your content | Remix is a full stack web framework that lets you focus on the user interface and work back through web standard |
| **Content Written**                     | MDX, JSX                                                                                       | MDX/React                                                    | MDX/React                                               | MDX, MD, React, web-components                                                                                                                            | MDX, React                                              | JSX                                                                                                              |
| **Supports Versioning?**                | ?                                                                                              | ?                                                            | ?                                                       | ?                                                                                                                                                         | ✅                                                     | ?                                                                                                                |
| **Learning Curve**                      | Low                                                                                            | Moderate                                                     | Moderate                                                | Moderate                                                                                                                                                  | Low                                                     | High                                                                                                             |
| Integrations                        | ❌                                                                                             | ✅                                                          | ✅                                                     | ✅                                                                                                                                                       | ✅                                                     | ❌                                                                                                               |
| **Bundler**                             | -                                                                                              | Webpack                                                      | Webpack/Turbopack                                       | Vite                                                                                                                                                      | Webpack                                                 | Esbuild                                                                                                          |
| **Internationalisation out of the box** | ❌                                                                                             | ✅                                                          | ✅                                                     | ✅                                                                                                                                                       | ✅                                                     | ❌                                                                                                               |
| **CMS**                                 | any..                                                                                          | Contentful, Strapi, Storyblock, Wordpress, ButterCMS, Sanity | Strapi, Contentful, Strapi, ButterCMS, Sanity           | Storyblock                                                                                                                                                | Netlify CMS                                             | any..                                                                                                            |
| **Styling/Templates** | custom | custom, but templates available | custom, but templates available | custom, but templates available | template first, can be customised (may be a bit restrictive on layout) | custom |
