This is a high-level description for library changes and planned work.
For detailed list of changes see [Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md).

# Future

## Potential features
* "Snaplines" canvas widget to align elements in respect to each other
* Entity/relation info panel
* Background fetching status widget for links
* "Highlighter" canvas widget to highlight connected elements on selection or hover
* Hierarchical layout algorithm (e.g. Eclipse ELK)
* In/out ports on elements
* Separate package for a scalable/pannable canvas

# Versions

## v0.36 (Unreleased)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#unreleased)
* [x] AST-based lookup patterns in `DataProvider` with customizable entity search pattern builder UI
* [x] Improved SPARQL provider compatibility with Virtuoso endpoints

## v0.35 (2026-06-21)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0350---2026-06-21)
* [x] Make build-in components more accessible, including keyboard navigation for `ClassTree`, `InstancesSearch`, etc
* [x] Standalone workspace state (context) to allow for more control over workspace lifecycle

## v0.34 (2025-03-25)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0340---2026-03-25)
* [x] Preparations to extract scalable/pannable canvas into a separate package
* [x] Proper graph manipulation on touchscreen devices
* [x] Customize resource anchors and resolve asset URLs
* [x] Customize default dialog sizes for dialogs and persist user-changed sizes
* [x] Extend built-in form inputs: select and file inputs
* [x] Extract build-in form support into a separate entry point

## v0.33 (2025-03-16)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0330---2026-03-16)
* [x] Align basic metadata for editing an entity or relation properties with [SHACL](https://www.w3.org/TR/shacl/)
* [x] Maintenance and upkeep for the library: fixes and non-breaking API improvements

## v0.32 (2026-03-10)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0320---2026-03-10)
* [x] Maintenance and upkeep for the library: fixes and non-breaking API improvements

## v0.31 (2025-11-15)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0310---2025-11-15)
* [x] Simplify canvas widgets placement at one or multiple layers with `CanvasPlaceAt` component
* [x] Custom JSON-serializable cell types derived from `Element` or `Link`
* [x] Diagram-only annotation elements and links
* [x] User-resizable elements
* [x] Customize link template separately for each link instead of only by the link type IRI
* [x] Keyboard hotkeys for `LinkAction` components
* [x] Configurable `DropOnCanvas` to customize whether a drop operation is allowed and what to place on the canvas

## v0.30 (2025-06-15)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0300---2025-06-15)
* [x] Compatibility with [React v19](https://react.dev/blog/2024/12/05/react-19)
* [x] Support relation properties editing
* [x] Gradual inputs customization for the built-in properties editor
* [x] Additional decorations for canvas elements
* [x] Customizable keyboard hotkeys for various canvas actions


## v0.29 (2025-03-24)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0290---2025-03-24)
* [x] Round (elliptical-shaped) elements
* [x] Smooth-curved links (via cubic Bézier curves)
* [x] Improve keyboard focus handling (e.g. pressing `Delete` only performs when the canvas is focused)
* [x] Extract core utilities into [`@reactodia/hashmap`](https://github.com/reactodia/hashmap) and [`@reactodia/worker-proxy`](https://github.com/reactodia/worker-proxy) packages

## v0.28 (2025-02-26)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0270---2025-02-26)
* [x] I18n and localization support
* [x] Basic theming support (dark mode, canvas background style, design system elements)
* [x] Add, remove or modify simple literal property values in the "Edit entity" dialog

## v0.27 (2024-12-05)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0270---2024-12-05)
* [x] Search-centric default workspace layout via `UnifiedSearch`
* [x] Improve default look for the overlay dialogs
* [x] Ability to dock canvas viewport widgets to any side/corner without style overrides
* [x] Improve `MetadataProvider` and `ValidationProvider` contracts for the graph authoring

## v0.26 (2024-11-17)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0260---2024-11-17)
* [x] Reference API documentation for all exported components and services
* [x] Incremental links fetching from `DataProvider` only for added elements
* [x] Request chunking in `SparqlDataProvider` to avoid large queries
* [x] Link caching in `IndexedDbCachedProvider` to perfectly mirror sub-graphs from another data provider

## v0.25 (2024-08-31)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0250---2024-08-31)
* [x] Entity and relation grouping on canvas
* [x] Allow to restrict fetched labels and property values by specified languages in `SparqlDataProvider`
* [x] Move element type and property observers into hooks
* [x] Keep failed fetch operation reason always available for display even after re-renders
* [x] Foreground task system for canvas (e.g. computing layout in worker)

## v0.24 (2024-03-27)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0240---2024-03-27)
* [x] Track and display fetching state for the graph data
* [x] Support React component lifecycle for Link templates
* [x] Compute graph layout using web workers
* [x] Use React hooks to access workspace and canvas context
* [x] Support React 18 `StrictMode` workspace loading

## v0.23 (2023-12-11)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0230---2023-12-11)
* [x] Support customizable `Toolbar` widget with its actions decomposed into separate components
* [x] Add `Selection` canvas widget with rectangular element selection
* [x] Make `Halo`, `HaloLink` and `Selection` widgets customizable via action components
* [x] Multi-navigation when multiple elements are selected
* [x] Customizable stroke and fill styles in Navigator and improve default colors
* [x] Improved accessibility attribute placement

## v0.22 (2023-11-24)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0220---2023-11-24)
* [x] Support resources represented by blank nodes in `RdfDataProvider`
* [x] Native scroll and pan in `PaperArea` using mouse wheel or touch input
* [x] Improved touch input: native pan scroll and custom pinch zoom
* [x] Improve default toolbar UI with the dropdown menu
* [x] Optimize canvas rendering, reducing unnecessary React updates and DOM reflows

## v0.21 (2023-11-21)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0210---2023-11-21)
* [x] Minor release with fixes

## v0.20 (2023-11-16)
[See in Changelog](https://github.com/reactodia/reactodia-workspace/blob/master/CHANGELOG.md#0200---2023-11-16)
* [x] Forked from Ontodia project, change branding and CSS class prefixes
* [x] Customizable workspace structure via separate components for overall layout, canvas and its widgets
* [x] Use in-memory `CommandHistory` implementation by default
* [x] Bundle subset of [Codicons](https://github.com/microsoft/vscode-codicons) for icons instead of Font Awesome
* [x] Major technical upgrades (compiler, supported React version, RDF/JS-compatible terms)
