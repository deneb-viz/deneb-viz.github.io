---
id: changelog
description: Deneb Change Log - high-level details of new features and fixes for each version
---

import ReleaseStatus from "@site/src/components/ReleaseStatus";
import ReactPlayer from "react-player";

# Change Log

## 2.1.0 (Under Development)

<ReleaseStatus version="2.1.0" stage="development" />

### Bindings Pane

Until now, signals and parameters with an input `bind` were rendered by Vega as a plain HTML form below the chart. It couldn't be positioned or styled, and the chart didn't account for its size.

Deneb now renders these controls itself, in a **bindings pane** beside the chart:

- Controls match the look of Power BI: slider, checkbox, radio group, dropdown, text inputs and the browser's native color picker. Each signal is displayed on a separate row, with labels and controls lined up.
- By default, the pane sits below the chart, and the chart is sized to the space remaining above it.
- If a chart sets its own size and is smaller than the visual, a pane on the bottom or right edge sits directly after the chart, rather than at the far edge of the visual.
- A toggle collapses the pane so the chart can use the full visual area if needed.
- A bound value is now kept when the visual is resized or its data updates, whether or not continuous view is on. Before, it went back to the spec's default. Values still reset when the visual starts again, such as when a reader leaves the page and comes back.
- A spec with no bound signals gets no pane, and no change in layout.

You can place and style the pane with a new `deneb.bindings` config key, in the Config editor or in a spec's `config` object if preferred. It covers the edge it sits on, whether it floats over the chart, how much of the visual it can take, and its fonts and colors.

<ReactPlayer
controls
url="/mp4/2.1.0/bindings-changelog-demo.mp4"
style={{ margin: "0 auto var(--ifm-paragraph-margin-bottom)" }}
/>

:::info How your existing visuals migrate

- The pane is always on, with no opt-in. Existing specs with input bindings will use it as soon as the visual updates.
- If your spec reserved room for Vega's form (for example, by reducing its `height` by a fixed amount), you'll see an empty band until you remove that workaround.
- A binding that uses `element` without `input` is ignored, as there's no element in the visual for it to target.
  :::

For details on the controls, layout options and settings, see [Input Bindings](interactivity-bindings).

### Config Editor Completion

The Config editor now has schema completion. The new `deneb` key completes level by level, with each setting's default, and hovering a setting shows what it does. For Vega-Lite, completion covers the whole config. For Vega, it covers only the `deneb` key.

### Compact JSON Formatting

When we introduced commenting support in 1.7, we couldn't carry over the compact formatting because it couldn't preserve comments. As a result, everything moved onto its own line, which could make specs longer and harder to read quickly. This release brings back the more compact formatting while preserving comments, plus a couple of additional goodies:

- **Format Selection** is now in the editor's context menu, and **Ctrl + Alt + R** formats your selection if you have one.
- A new **Maximum line length when formatting** property, in **Advanced editor > JSON editor**, sets how long a line can be. The default is 80, as in the Vega Editor.
- Exported templates and imported specs use the same layout.

For example, here's the same spec formatted before and after this change:

```json title="Before"
{
  "data": {
    "name": "dataset"
  },
  // keep bars thin
  "mark": {
    "type": "bar",
    "width": 4,
    "tooltip": true
  },
  "encoding": {
    "y": {
      "field": "Product",
      "type": "nominal",
      "sort": "-x"
    },
    "x": {
      "field": "$ Sales",
      "type": "quantitative",
      "axis": {
        "format": "$,.0f"
      }
    }
  }
}
```

```json title="After"
{
  "data": { "name": "dataset" },
  // keep bars thin
  "mark": { "type": "bar", "width": 4, "tooltip": true },
  "encoding": {
    "y": { "field": "Product", "type": "nominal", "sort": "-x" },
    "x": {
      "field": "$ Sales",
      "type": "quantitative",
      "axis": { "format": "$,.0f" }
    }
  }
}
```

:::info How your existing visuals migrate
Nothing changes until you format a spec. The first time you do, expect a lot of lines to change: only the layout changes, not the content, but bear this in mind if your report is under source control.
:::

For more details, see [Formatting Your JSON](visual-editor#formatting-your-json).

### WebGPU Renderer (Experimental)

Until now, Deneb could draw your chart with either SVG or Canvas. This release adds a third render mode, **WebGPU (experimental)**, which draws with the device's graphics card using [vega-webgpu](https://github.com/vega/vega-webgpu).

It's aimed at charts with many marks that redraw often, such as on hover, cross-highlighting, a bound slider, or pan and zoom:

- Where there's no graphics card available, Deneb will draw with Canvas instead. This covers browsers without WebGPU support, virtual desktops without a GPU, and Power BI rendering a report for export (which isn't done on the user's machine).
- **Scale to report zoom level** works as it does for Canvas, due to WebGPU output being rasterized in a similar way, and Power BI may be applying a non-100% zoom level to your page.

SVG is still the default, so nothing changes for your visuals unless you select WebGPU. You'll find it under **Render mode** in the [**Project setup** pane](visual-editor#settings-pane), or in the [format pane](#interactivity-and-rendering-settings-in-the-format-pane).

:::caution This is experimental

WebGPU rendering may change between releases, as the library behind it is still new. Please test it with your own visuals before relying on it in a report.

There's one [known issue](https://github.com/vega/vega-webgpu/issues/52): whenever a view is rebuilt, which by default is on every dataset update, the chart is empty for a moment (about 40ms) before it redraws. [Continuous view](dataset#continuous-view-data-patching) avoids this for the updates it can patch, but not for the first render. SVG and Canvas are not affected.

:::

For help with choosing a renderer, see [Performance Considerations](performance#webgpu-experimental).

### Interactivity and Rendering Settings in the Format Pane

The settings for interactivity and rendering used to live only in the Visual Editor's [**Project setup** pane](visual-editor#settings-pane). You can now also change them in Power BI's format pane, without opening the editor:

- A new **Interactivity** card has the settings for tooltips, the context menu, cross-filtering and cross-highlighting.
- The **Rendered visual** card has a new **Rendering** group at the top, with **Render mode** and **Scale to report zoom level**.

Both places change the same saved properties, so a change made in one shows in the other.

:::info How your existing visuals migrate

Your existing settings are kept, and nothing moves in a saved report or template. The format pane's resets now cover these settings too:

- **Reset to default** on the **Rendered visual** card also resets the render mode and scale to report zoom level.
- **Reset all settings to default** also resets the interactivity settings.

Resetting the **Interactivity** card leaves your specification and config in place.

:::

### Cross-Highlight Comparator Changes

2.0.1 fixed `__highlightStatus`, so it reports `off` for rows outside an active cross-highlight. 2.1 makes the matching fix to `__highlightComparator`:

- For a row outside the highlight, where the `__highlight` value is `null`, the comparator is now `neq`. Before, it was `lt` if the row's original value was positive, `gt` if it was negative, and `neq` if it was zero or text.
- Rows inside the highlight are unchanged.

:::info How your existing visuals migrate
If your spec tests `__highlightComparator` for `lt` or `gt` to find rows outside the highlight, it will no longer match them. Test `__highlightStatus` for `off` instead, and turn on **Highlight status** for the measure in [supporting fields](dataset#cross-highlight-management) if it isn't already.
:::

Refer to [Cross-Highlighting](interactivity-highlight#special-__highlight-fields) for what each value means.

### Vega Updates

- Vega-Lite updated to **6.5.0** (from 6.4.3).
- [vega-webgpu](https://github.com/vega/vega-webgpu) **2.0.4** added, for the experimental [WebGPU renderer](#webgpu-renderer-experimental).

### Build Security

- Every GitHub Action in Deneb's build and release workflows is now pinned to an exact commit, and Dependabot proposes updates to them for review. A third-party action that is compromised, or whose version tag is moved, can no longer change what a release build runs [(#652)](https://github.com/deneb-viz/deneb/issues/652).

### Bug Fixes

- Turning cross-highlighting off now removes highlight fields from the dataset for every measure, including those with their own supporting-field configuration, such as from an imported template, a migrated visual, or edits in the Dataset settings. Your configuration is kept and applies again when you turn cross-highlighting back on [(#771)](https://github.com/deneb-viz/deneb/issues/771).
- If using advanced cross-filtering, the notification now displays the correct limit if setting yourself [(#817)](https://github.com/deneb-viz/deneb/issues/817).
- Hover text in the Spec editor no longer suggests a `markdownDescription` property at the root of a spec.

## 2.0.1 (2026-10-18)

<ReleaseStatus version="2.0.1" stage="" />

### Bug Fixes

- Vega specifications that position marks in `encode.enter` no longer render too tall and clip content outside the plot area (such as axis labels), and size correctly within the visual [(#773)](https://github.com/deneb-viz/deneb/issues/773)
- Date fields no longer show their UTC offset in the debug pane data/signal viewers or in tooltips that display raw values, and resolve to midnight [(#775)](https://github.com/deneb-viz/deneb/issues/775)
- Cross-highlight status fields (`__highlightStatus`) no longer report `on` for every row when another visual cross-highlights, and return `off` for rows outside the highlight [(#753)](https://github.com/deneb-viz/deneb/issues/753)

## 2.0.0 (2026-09-08)

<ReleaseStatus version="2.0.0" stage="" />

### Dataset Row Limit Changes

If using the [Override row limit](dataset/#query-row-limits) feature, Microsoft no longer guarantees support for fetching additional data beyond the initial dataset in scenarios where you wish to export a visual to PDF or PowerPoint; it is recommended for report viewing only.

To provide a better initial ceiling for authors, the initial dataset row limit has been increased to the maximum **30,000** rows that custom visuals can request.

### A New Parsing and Rendering Pipeline

From the beginning, Deneb's spec parsing and embed process was always a case of "however it could be gotten to work in Power BI," and has been somewhat of an architectural weak point. In this update, the whole process - from submission of your spec through to its embedding - has been rewritten and optimized.

In conjunction with the architectural improvements made in 1.9, this now opens the way for many features that were too hard to deliver without complicating things further. And, we're getting some of these features into this release, too! Read on for details on what else you have to enjoy.

### Field Parameters

Field parameter support has been a tricky one to solve. [We've had an idea about how to do it for a while](https://github.com/deneb-viz/deneb/issues/238#issuecomment-2190392568), but this has been dependent on some changes to the Power BI visuals API, and having the necessary data processing pre-requisites in place for Deneb. As such, folks [have had workarounds available](https://github.com/deneb-viz/deneb/issues/238#issuecomment-1501033734) for some time, which haven't been supported, but we want to try and help with this as much as we can.

- When columns or measures belonging to a field parameter are added to the **Values** data role, Deneb can consolidate them into a single array-valued column named after the parameter, with optional companion fields for names, format strings, and cross-highlight state.
  - Consolidation is controlled via the **Consolidate field parameters** toggle in the _Semantic model integration_ section of the **Project setup** pane, and is **on by default for new projects**.
  - Projects migrated from earlier versions default to **off** to preserve compatibility with existing workarounds; you can opt in at any time.

- A per-field **Treat as field parameter** override is also available for flagging a regular column or measure as a parameter.
  - This is useful for template compatibility or for testing `flatten` transforms with non-parameter data.
  - Templates are aware of the new structure: assigning a regular field to a slot exported as a parameter auto-sets this flag and enables consolidation, so your spec's transforms continue to work without manual intervention.

- Autocomplete in the JSON editor has also been extended to suggest the companion fields currently enabled for each dataset entry (for example, `__names`, `__highlight`, `__format`), making them easier to discover as you build your specification.

:::info How your existing visuals (or v1 templates) migrate
For projects migrated from earlier versions of Deneb (prior to 2.0), pass-through is the default in order to preserve backward compatibility and avoid breaking existing specifications. You will need to manually enable **Consolidate field parameters** in an upgraded visual if you want to work with them. For a brand new visual, the consolidation of fields for field parameters will be enabled by default.
:::

For full details on how to work with field parameters, [we have a dedicated page for them](field-parameters) in our documentation.

### Supporting Fields Configuration

To date, Deneb has been very eager and opinionated about adding [supporting fields](dataset#supporting-fields) to the dataset. These range from values that help manage selection state to those that support formatting and cross-highlighting.

A popular request has been to allow developers to configure these fields, particularly in advanced cases where they aren't desired and can create unnecessary noise downstream during debugging or transformation work. In this release, you are now able to configure which fields are included on a per-field basis and to enable formatting strings and values for columns, if you need them.

![supporting-fields-assignment.png](./getting-started/img/supporting-fields-settings-pane.png "The Supporting Fields: dataset section of the Project setup pane. This shows a [Product] column and a [$ Sales] measure. The [$ Sales] measure has a dot indicator, showing that it is producing at least one supporting field.")

The [main section of the dataset documentation](dataset#supporting-fields) has been updated with more details, but here's a high-level overview of what you can expect for new projects:

Supporting fields default as follows, where _Unavailable_ indicates the field type cannot carry that supporting field:

| Supporting field         | Column      | Measure     | Field parameter |
| ------------------------ | ----------- | ----------- | --------------- |
| Highlight value          | Unavailable | Enabled \*  | Disabled \*     |
| Highlight status         | Unavailable | Disabled \* | Disabled \*     |
| Highlight comparator     | Unavailable | Disabled \* | Disabled \*     |
| Format string            | Disabled    | Disabled    | Disabled        |
| Formatted value          | Disabled    | Disabled    | Disabled        |
| Field names              | Unavailable | Unavailable | Disabled        |
| Treat as field parameter | Disabled †  | Disabled †  | Unavailable     |

> \* Only visible if cross-highlight is enabled.

> † Only visible if [field parameter consolidation](#field-parameters) is enabled; used to manually flag a regular column or measure as a field parameter.

- Each supporting field is toggled **individually** from its row in the tree.
- A small accent dot on a field's header indicates the field is currently producing at least one supporting field in the dataset, whether by default or by explicit configuration.
- The **Reset** button in each field header is enabled only when you have explicitly configured that field. Clicking it removes the explicit configuration and reverts the field to the defaults above.

![supporting-fields-assignment.png](./getting-started/img/supporting-fields-assignment.png "Showing the column and measure from above, with the tree expanded. The [Product] column `Format string` option is checked; because this is not default, the `Reset` icon is enabled in the field header. The [$ Sales] measure has the default supporting fields, and the accent dot on its field header indicates it is producing at least one supporting field.")

Two warnings are surfaced via the Settings pane's message bar when supporting-field configuration drifts from cross-highlight expectations:

- If cross-highlight is **enabled** but no measure has a highlight companion selected, the visual will not receive highlight values to encode against.
- If cross-highlight is **disabled** but at least one measure has a highlight companion selected, the selection is redundant and will produce no visible effect.

:::info How your existing visuals (or v1 templates) migrate

- All fields will remain as they have been managed previously (i.e., you get all of them, except for the new format-related fields for columns, which default off).
- When you are ready (and if you want to), you can navigate to the **Supporting fields: dataset** section of the **Project setup** pane to configure them as you want. At this point, your settings will remain in place for the lifetime of your project.
- Importing a v1 template will produce the same results as an in-place migration, due to this feature not being present at the time. Again, you can tailor these after importing the template, and any subsequent export will retain the preferred supporting field assignments.
  :::

### Continuous View

To date, any changes external to Deneb on the canvas that affect the generated dataset - slicing, cross-filtering from other visuals, filter pane changes - would trigger a full re-render, effectively resetting the view back to its initial state each time. The changes to the parse and render pipeline described above have enabled a long-requested capability: a **continuous view** that stays durable across dataset updates, provided the dataset is eligible.

When enabled, Deneb patches the updated data into the existing Vega view rather than recompiling the specification. This preserves:

- **Current view state** - zoom, pan, facet page, and anything else driven by Vega signals.
- **User input values** - signals bound to form widgets (dropdowns, sliders, etc.) retain whatever the user has selected.
- **Selection state** - marks selected before the update remain selected after it, as long as their datum is still present in the new data.

Eligibility is driven by two things:

- **Row count**. Patching is intended for datasets that are not too large. By default it applies up to **500 rows**, configurable up to a hard ceiling of **5,000 rows** - beyond this point the main thread cannot safely support patching and you would notice severe performance degradation. Beyond either value, Deneb falls back to the standard recompile-and-re-init path.
- **Spec compatibility**. Some spec shapes - for example, force transforms involving aggregates - cannot be patched reliably. In those cases Deneb also falls back to a full recompile and writes a warning to the [Logs pane](visual-editor#logs-pane) so you know why.

Because this feature needs nuance in how it works and is understood, it is **off by default** and can be enabled via the **Enable patching for hosted datasets** option in the _Continuous view_ section of the [Project setup pane](visual-editor#settings-pane). That section will also tell you whether patching is currently _active_ or _inactive_ for your present dataset, so you can see at a glance whether updates are being patched or recompiled.

Refer to [Dataset](dataset#continuous-view-data-patching) for further guidance.

### Canvas Renderer: Scale to Report Zoom

The Vega canvas renderer offers many performance benefits over SVG for rendering large datasets, but it has downsides, such as not scaling with the report's zoom level due to its raster-based nature. This can make the visual appear blurry when the report is zoomed in.

In this release, there is now a **Scale to report zoom level** option when the **Canvas** renderer is selected. This is set to **off** by default:

![canvas-scale-setting.png](/img/changelog/2.0.0/canvas-scale-setting.png "When the `Canvas` renderer is selected, a new option appears to allow scaling to the report zoom level. This is turned off by default.")

When enabled, this will use the current report zoom level (or preview zoom level) to calculate the appropriate scaling when rendering your visual. While this will not provide 100% parity with SVG in terms of crispness, it provides significantly improved fidelity of a rendered visual at different zoom levels.

:::warning Why make this switchable at all?
This is currently implemented as a switchable setting, so we can identify any use cases where this may cause issues before we consider making it the default behavior in a future release. If this works well, we will likely enable it by default before general availability, but we want to give authors the option to test it in their reports and provide feedback.
:::

### View and Convert Compiled Vega

One of the most useful features of Vega Editor was that, if working with Vega-Lite, you could see the generated Vega specification directly in the UI. This was great for understanding how to 'think in Vega' and for taking the generated output and immediately using it as the basis for a Vega spec, without needing to start from scratch. This has been requested for Deneb for a long time, and thanks to the new parsing pipeline, it's exciting to finally make it available.

Much like the Vega Editor implementation, **this action is irreversible**, and will replace your current specification with the generated Vega output. It is recommended that you save a copy of your Vega-Lite specification before using this action, in case you want to revert to it.

You can read more about the feature and how to use it in the [Visual Editor documentation](visual-editor#compiled-vega-pane).

### Better Context Menu Control

Deneb now provides two-level control over the [Power BI context menu](interactivity-context-menu) (right-click). Both settings default to enabled, matching the previous default behavior:

- **Show context menu on right-click**: controls whether the Power BI context menu appears on right-click.
  - When disabled, right-click events are silently consumed, and no menu is displayed.
  - This allows authors to use right-click for their own Vega/Vega-Lite event handlers without the Power BI context menu appearing.

- **Attempt to resolve data point-specific actions**: When the context menu is enabled, this controls whether Deneb attempts to resolve the clicked data point for drill-through and other data-specific menu options.
  - This option is only available when the context menu is enabled.

Both settings are portable via templates ([see below](#what-affects-pbir-and-templating)).

Disabling the context menu will still allow context events from the Vega view to be used, so if you wanted to, for example, create a custom context menu in Vega, this will work as expected.

:::info How your existing visuals (or v1 templates) migrate
If your current project was created in an earlier version (or you import a template created in an earlier version), Deneb will automatically migrate context menu settings to the new structure. Projects that had data point resolution disabled will be migrated to: context menu shown + data point resolution off, preserving the author's original intent.
:::

### Data View Split: Source vs. Vega Datasets

In the debug pane, we previously tried to merge the source data (what Deneb processed and passed into Vega) and the Vega-produced datasets into a single view with a dropdown to select between them. It wasn't always obvious what was happening here, which made it tricky to debug inputs vs. outputs. In this release, the source data and Vega datasets have been split into separate tabs:

- **Source**: the dataset Deneb hands to Vega, _before_ any Vega-side transforms, with [supporting fields](dataset#supporting-fields) intact. This is now the default tab when the debug pane opens, since it's typically the most useful starting point for checking that fields and supporting field configuration are correct.
- **Data**: the named datasets produced by the Vega view _after_ transforms, still accessed through the existing dataset selector.

The tabs are independent: each remembers its own column sort and current page across tab switches.

A new keyboard shortcut, **[Ctrl + Alt + 6]**, activates the Source tab. Existing shortcuts for Data (**[Ctrl + Alt + 7]**), Signals (**[Ctrl + Alt + 8]**) and Logs (**[Ctrl + Alt + 9]**) are unchanged.

Alongside the split, the debug pane has had some additional polish:

- Tooltips on each tab carry definition-style copy plus the keyboard hotkey hint.
- No more "loading flicker" for quick updates to data (< 150ms).
- Accessibility improvements - suitable `aria` attributes are now exposed on each tab so the shortcut is discoverable by assistive technology, and the loading container reports `aria-busy` while a processing task is in-flight.

Refer to [Debug Pane](visual-editor#debug-pane) for the updated layout and behavior.

### Internal Signal Changes

The parsing and rendering pipeline changes have given us a chance to reflect upon the naming convention of internally-generated signals that we use to support Deneb and integration with Power BI features. These are now intended to be prefixed with their intended purpose.

The legacy `pbi`-prefixed signals are now deprecated. To ensure continuity, Deneb will re-map these signals internally when your spec is parsed. However, you will see a warning in the logs to switch to the new `deneb`-prefixed signal names, e.g.:

![denebContainer-migration-log-warning.png](/img/changelog/2.0.0/denebContainer-migration-log-warning.png "A warning message in the logs indicating that legacy signal names have been detected and re-mapped.")

It is recommended that you adjust your specifications to match the new names at the earliest possible opportunity, and the suggested migration strategy for each signal is as follows:

| Signal Name          | Migration Strategy      |
| -------------------- | ----------------------- |
| `pbiContainer`       | `denebContainer`        |
| `pbiContainerHeight` | `denebContainer.height` |
| `pbiContainerWidth`  | `denebContainer.width`  |

### $schema: Warning and Quick Fix

If you generate or find a specification elsewhere, it may (for good reasons) have the `$schema` property, which is important for validation of a Vega or Vega-Lite specification.

However, this is an overload in the context of Deneb, because if you try to use a spec with this property in the editor, it will try to resolve the schema from that URL, which will fail, because external requests are not permitted in a certified Power BI Visual. This prevents features such as auto-completion, inline documentation, and validation from working.

For consistency with the language specification, Deneb will manually add the appropriate `$schema` URL when generating an exportable template and ensure that it is stripped out when you import a template through the _Create new specification_ dialog, but doesn't make any decisions around the content you add to the JSON editor. This has been quite a sizable gap in the documentation to date, so [it has been updated](visual-editor#specification-editor-pane) to provide better guidance on this behavior.

In this release, there's also a more prominent warning for this occurrence, which can be inspected further on hover, e.g.:

![schema_warning_message.png](./getting-started/img/schema-warning-message.png "A warning message shown inline in the Specification editor for a root-level $schema property, with the Quick Fix action available to remove it.")

If you so wish, clicking the _Quick Fix..._ button will remove the affected `$schema` property from the editor for you.

### Scrollbar Configuration and Placement

Scrollbars on the report canvas and in the editor's preview area have been rebuilt. The visible improvements:

- **No more background bleed on fitted visuals.** The previous scroll container reserved a few pixels of gutter space even when the content fit exactly, causing a strip of the report background to leak along the edge of the visual. The new scrollbars overlay the content and reserve no gutter.
- There is also a new **Scrollbar width** setting in the _Scrollbars_ formatting card (default `10px`, minimum `8px`, maximum `16px`)
- The **Scrollbar radius** maximum has been widened to `8px` (previously `3px`) to complement it.

Refer to the [Scrolling and Overflow](scrolling-overflow#configuring-scrollbar-appearance) page for more details on these settings.

### Report Canvas Keyboard Focus

Power BI custom visuals don't support keyboard focus when tabbing around visuals on the canvas without some additional work. In this release, you'll be able to press [Enter] when the visual has tab focus from the canvas to set focus to the internal portion of the Deneb visual. This will then allow you to tab through any focusable elements in the editor or viewer, and interact with them using the keyboard as expected.

This will also work when using the Editor interface, but you may need to remember that if focus is set to the JSON editor, you'll need to press **[Ctrl + M]** on Windows or **[Ctrl + Shift + M]** on Mac to toggle Tab trapping and allow you to tab around Deneb's UI.

- When viewing a visual, pressing **[Esc]** will return focus to the canvas, allowing you to continue tabbing to the next visual.
- In the editor interface (if focus is outside the Monaco editor), the **[Esc]** key will set focus to Power BI's _Back to report_ action so that you can return to the canvas.

:::warning Vega views are not keyboard-tabbable
Vega and Vega-Lite don't currently surface their rendered marks, axes, or legends as focusable elements, so in view mode, the only things that can receive Tab focus inside the visual are **parameter inputs bound to HTML elements**. Everything else in your specification is reachable only via the mouse pointer and screen reader (if the marks have been set up accordingly).
:::

### Cell Inspection in Debug Pane

The **Data** and **Signals** viewers in the debug pane have been rebuilt around a click-to-inspect model. Previously, long or complex values were truncated with an ellipsis (`...`) and only partially available via a hover tooltip.

Now every cell is inspectable:

- Clicking (or pressing **Enter** / **Space** when focused) opens a read-only Monaco editor with the full value.
- Scalar values open in a compact popover using plain text; objects and arrays open in a larger popover with JSON formatting, syntax highlighting, and code folding.
- For large or complex objects, a shallow copy of the value is displayed, which should be enough to give you an idea of the structure and content without overwhelming the editor or causing performance issues.

  ![A complex value in a table cell, truncated inline and opened in the value inspector.](./getting-started/img/editor-interface-data-pane-object-inspector.png "A complex value in a table cell, truncated inline and opened in the value inspector.")

The viewer tables are also now keyboard-navigable as a grid: **arrow keys** / **Home** / **End** to move, **Enter** / **Space** to inspect, **Escape** to close, **Tab** to leave the grid.

### Template Schema v2

The template metadata schema has been updated to v2. The serialized template JSON now uses `usermeta.datasets` (a record keyed by dataset name) in place of `usermeta.dataset` (a flat array), and placeholder keys include their owning dataset name (for example, `__dataset.0__` rather than `__0__`).

- Templates produced by earlier versions of Deneb continue to import cleanly - Deneb rewrites the structure to v2 on load, so no action is required from end users.
- New templates must follow the v2 shape. Placeholder keys are validated against the pattern `__<dataset>.<index>__`; custom names like `__myField__` (valid in v1) are no longer accepted. The published [v2 JSON schema](templates#additional-considerations-for-developers) can be used to validate templates before import.
- The change applies only to the serialized template JSON. The visual's UI, PBIR capabilities, and runtime behavior are unaffected.

Refer to the [Templates](templates#datasets) page for the full structure.

### Vega Updates

- Vega updated to **6.4.0** (from 6.2.0)
- Vega-Lite updated to **6.4.3** (from 6.4.1)

### Performance and Stability

- Core row processing is **~20% faster than 1.9** after data has been received from Power BI.

- The separation of editor-specific assets and functionality, such as Monaco editor initialization and warming up of Vega JSON schemas, has been more tightly gated. This includes less 'locking' of the UI when moving between the viewer and editor states [(#581)](https://github.com/deneb-viz/deneb/issues/581).

- Only the locales [supported by MS](https://learn.microsoft.com/en-us/power-bi/developer/visuals/localization?tabs=English#supported-languages) are now included, which improves the packaged visual size [(#593)](https://github.com/deneb-viz/deneb/issues/593).

  :::warning If your locale is missing, please let us know!
  Whilst your locale may be on the unsupported list, if it previously worked for you with `pbiFormat`, please [create an issue](https://github.com/deneb-viz/deneb/issues/new), and we'll add it back in for you.
  :::

- Internal JSON schema validation dependencies have been normalized, removing duplicated code ([#595](https://github.com/deneb-viz/deneb/issues/595)).

The resulting changes have reduced the package size to **1.74 MB**: a reduction of **5%** vs. 1.9.0 and **19%** vs. 1.7.0.

### Bug Fixes

- The background for the debug pane toolbar and log viewer was incorrectly set to transparent, making them difficult to read in dark mode ([#604](https://github.com/deneb-viz/deneb/issues/604))
- Creating custom `height` and/or `width` signals will break compilation [(#417)](https://github.com/deneb-viz/deneb/issues/417).
- "View mode" viewport not being correctly used when opening visual editor from within a report page group ([#620](https://github.com/deneb-viz/deneb/issues/620)).
- Tokenization was skipping field names when they were being used as string literals in expressions ([#521](https://github.com/deneb-viz/deneb/issues/521)).

### What Affects PBIR and Templating

Many of the above changes introduce considerations for building visuals using [Power BI Enhanced Report Format (PBIR)](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-report?WT.mc_id=DP-MVP-5003712&tabs=v2%2Cdesktop#pbir-format), as well as template construction. Rather than detail this information in each feature, each documentation page has been updated accordingly, but a condensed summary of areas to check and update if you have tooling around this are as follows:

| Feature                                                             | Visual property changes                                                                                                                                                                                                         | Template changes                                                                                                                                                                                                                        |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Template schema v2](#template-schema-v2)                           | No changes to visual properties.                                                                                                                                                                                                | `usermeta.dataset` (flat array) replaced by `usermeta.datasets` (record keyed by dataset name). Placeholder key format tightened to `__<dataset>.<index>__`. V1 templates are migrated automatically on import.                         |
| [Field parameters](#field-parameters)                               | New property `objects.stateManagement.consolidateFieldParameters` (bool); controls whether field parameter components are grouped into array-valued columns.                                                                    | New `kind: 'parameter'` entries in the template's `datasets[<name>][]` metadata to track exported field parameters. Assigning a regular column or measure to a parameter slot on import auto-enables consolidation and flags the field. |
| [Supporting fields configuration](#supporting-fields-configuration) | Two new properties: `objects.stateManagement.supportFieldConfiguration` (text, JSON-serialized per-field flag map) and `objects.stateManagement.denebMetaVersion` (text, used to detect legacy projects and trigger migration). | Template `deneb.metaVersion` has been bumped to `2`. Per-field `supportFieldConfiguration` is embedded inside each `datasets[<name>][]` entry.                                                                                          |
| [Continuous view](#continuous-view)                                 | Two new properties: `objects.dataLimit.enableIncrementalDataUpdates` (toggles patching) and `objects.dataLimit.incrementalUpdateThreshold` (upper row count at which patching is attempted).                                    | No changes to template structure.                                                                                                                                                                                                       |
| [Canvas scaling](#canvas-renderer-scale-to-report-zoom)             | New property for canvas scaling: `objects.stateManagement.scaleToZoom`                                                                                                                                                          | No changes to template structure.                                                                                                                                                                                                       |
| [Context menu control](#better-context-menu-control)                | New property for context menu control: `objects.interactivity.enableContextMenuSelector`; existing `enableContextMenu` property is re-purposed to toggle context menu visibility.                                               | A new `interactivity.contextMenuSelector` property is available to track whether to use selectors in the context menu. The existing `interactivity.enableContextMenu` property is re-purposed to toggle context menu visibility.        |
