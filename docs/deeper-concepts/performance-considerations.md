---
id: performance-considerations
description: Things to consider when working with large datasets or a large quantity of marks
slug: /performance
title: Performance Considerations
---

# Performance Considerations

For the majority of cases, Deneb should perform quite well, but if you're building a behemoth visual with lots of data, then you may need to think about the resulting output and the demand this can potentially create on a client machine - either while you're building a visual, or when your end users are consuming it.

Please bear in mind that while care has been taken so far to make things work nicely, we will make a concerted effort to improve the interface's performance as we iterate.

The following page offers recommendations for maintaining optimal performance.

## Selection of Renderer

You can specify the renderer to use [in the Settings panel of the Visual Editor](visual-editor#settings-pane), or in the **Rendering** group of the **Rendered visual** card in Power BI's format pane.

**SVG** is the default, which renders your specification using vector graphics. You can also select **Canvas**, which uses pixel graphics, or [**WebGPU (experimental)**](#webgpu-experimental), which draws pixel graphics with the device's graphics card.

- SVG is typically used for the lion's share of simple data visualizations and typically produces "clearer" output that scales well at a variety of sizes.

- However, much like adding multiple visuals to a report page in Power BI can have an impact on performance, using SVG with a lot of data can have similar detrimental effects on performance.

- If you want to use SVG and you're working with a lot of data, consider if you can use elements that consolidate many data points into a single item on-screen, such as a `line` rather than a `point`, as this helps reduce the number of moving parts. Other techniques, such as binning or aggregation, can also help keep mark count down.

- If you can't get around needing a lot of marks on screen, then Canvas is likely to be a better option, as it is optimized for this kind of scenario. However, bear in mind that Canvas does not scale as well as SVG and can look blurry at larger sizes.
  - The [**Scale to report zoom level**](visual-editor#settings-pane) option in the Settings pane mitigates this by adjusting the drawing resolution to match the current report zoom (and editor preview zoom). It won't match SVG crispness, but it produces noticeably sharper output at higher zoom levels. It is off by default and only applies when Canvas or WebGPU is selected.

For more details on Canvas vs. SVG, [there's a great article here at CSS-Tricks](https://css-tricks.com/when-to-use-svg-vs-when-to-use-canvas) that consolidates a lot of useful info and summarizes a number of pros and cons.

### WebGPU (Experimental)

**WebGPU (experimental)** draws pixel graphics like Canvas, but with the device's graphics card. It can help when a chart has many marks and redraws often, such as on hover, cross-highlighting, a bound slider, or pan and zoom.

- In our testing, a scatter plot with 10,000 to 30,000 points redrew about 3 times faster than with Canvas, and a heatmap 5 to 6 times faster. This was on one machine with a dedicated graphics card, and we haven't measured integrated laptop graphics yet.
- Line charts were slower than with Canvas, and a chart with a few hundred marks redraws in under a millisecond either way. For these, SVG or Canvas is the better choice.
- Where there's no graphics card available, Deneb will draw with Canvas instead. This covers browsers without WebGPU support, virtual desktops without a GPU, and Power BI rendering a report for export (which isn't done on the user's machine).
- **Scale to report zoom level** works as it does for Canvas, due to WebGPU output being rasterized in a similar way, and Power BI may be applying a non-100% zoom level to your page.
- Whenever a view is rebuilt, which by default is on every dataset update, the chart is empty for a moment (about 40ms) before it redraws. [Continuous view](dataset#continuous-view-data-patching) avoids this for the updates it can patch, as the existing view is kept. It doesn't help with the first render, or with datasets above its row threshold (5,000 rows at most), which covers many of the charts WebGPU suits best. SVG and Canvas are not affected.

:::caution
WebGPU rendering is experimental and may change between releases. Please test it with your own visuals before relying on it in a report.
:::

## Applying Changes as You Type vs. Manually

The Visual Editor has the ability to [apply changes to your output as you type them](visual-editor#auto-apply-changes-as-you-type-ctrl--shift--enter). Whilst this is pretty cool, it can really slow things down if you're making many changes to a particularly ambitious specification in a short space of time, as each change requires Vega or Vega-Lite to re-parse and render the output.

We already use some techniques to minimize unnecessary chatter if this option is enabled, such as [debouncing text input](https://css-tricks.com/debouncing-throttling-explained-examples/), but it's still recommended that you apply your changes manually when ready, if editing a complex or data-intensive specification.

## Include only Necessary Columns and Measures

Any data that you add to the visual will have performance implications, specifically:

- The DAX query required by Power BI to generate the dataset for Deneb.

- The amount of resources needed by Deneb to process the dataset and for Vega or Vega-Lite to render the resulting output as per your specification.

- Creating a row context with lower granularity than you actually need, which can make producing the desired output more challenging.

Therefore, only add the columns and measures (and filter context) that your visual needs to communicate its message.

## Continuous View Thresholds

The [continuous view](dataset#continuous-view-data-patching) option can preserve view state across dataset updates by patching data into the existing Vega view rather than recompiling from scratch. The **Row threshold for patching** gates when this is attempted, but row count alone is not always a reliable proxy for how expensive a patch actually is - the shape of your dataset (wide rows, nested values, complex transforms) can dominate.

If a patching operation is sufficiently expensive, Power BI may suspend the visual if it takes too long to respond. When you enable the continuous view, test it under realistic data volumes; if you see responsiveness issues, lower the **Row threshold for patching** so more updates fall back to a full recompile, or disable the setting entirely.
