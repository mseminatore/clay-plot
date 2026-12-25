# Guide

[← Back to the README](../README.md)

Plot types by example. Each section's figure comes from a script in [`examples/`](../examples);
the [API reference](api.md) has every option.

- [Dashboards](#dashboards)
- [Distributions, fields and annotations](#distributions-fields-and-annotations)
- [Layout and math text](#layout-and-math-text)
- [Fields and polar axes](#fields-and-polar-axes)
- [Dates and densities](#dates-and-densities)
- [Flame graphs and icicles](#flame-graphs-and-icicles)
- [Treemaps and sunbursts](#treemaps-and-sunbursts)
- [Signals, timelines and tables](#signals-timelines-and-tables)

## Dashboards

Pies and donuts, stacked bars with their totals, stacked areas, error bars and log scales,
from [`examples/dashboard.clay`](../examples/dashboard.clay):

```clay norun
ax pie(shares, #{labels: ["Web", "Store", "Phone"], autopct: "%1.1f%%", startangle: 90})
ax pie(browsers, #{autopct: "{:.0f}%", wedgeprops: #{width: 0.4, edgecolor: "white"}})   // a donut

ax bar(months, web, #{label: "Web"})                       // stacked bars: bottom is the bars below
top = ax bar(months, store, #{bottom: web, label: "Store"})
ax barLabel(top, #{fmt: "{:,.0f}", padding: 2})

ax stackplot(days, [web, store, phone], #{labels: ["Web", "Store", "Phone"]})
ax errorbar(xs, ys, #{yerr: errs, fmt: "o", capsize: 3})
ax yscale("log")
```

![A dashboard of charts](images/dashboard.png)

For grouped bars, shift each group's positions by a bar width:
`ax bar(xs map { |x| x - 0.2 }, a, #{width: 0.4})`, `ax bar(xs map { |x| x + 0.2 }, b, #{width: 0.4})`,
then `ax xticks(xs, names)`.

## Distributions, fields and annotations

Box plots and violins, filled and labelled contours, and twin axes with an annotation, from
[`examples/statistics.clay`](../examples/statistics.clay):

```clay norun
ax boxplot(#{"v1.0": a, "v1.1": b, "v1.2": c}, #{notch: true, showmeans: true, patchArtist: true})
ax violinplot([x, y, z], #{showmedians: true, quantiles: [0.25, 0.75], labels: names})

cf = ax contourf(xs, ys, z, 10, #{cmap: "RdBu"})           // Z as rows; xs per column, ys per row
cs = ax contour(xs, ys, z, cf get("levels"), #{colors: "k", linewidths: 0.6})
ax clabel(cs, #{fmt: "%.1f"})
ax colorbar(cf, #{label: "height"})

ax plot(epochs, loss, #{label: "loss"})
acc_ax = ax twinx                                          // shares x; its own y axis on the right
acc_ax plot(epochs, acc, "s-", #{label: "accuracy"})
acc_ax annotate("best", [best, acc max], #{xytext: [-90, -45], textcoords: "offset points",
                                           arrowprops: #{arrowstyle: "->"}, bbox: #{fc: "white"}})
ax legend                                                  // lists both axes' lines
```

![Box plots, violins, contours and twin axes](images/statistics.png)

## Layout and math text

Shared axes, a mosaic of axes spanning cells, legends beside the axes or in columns, and math
in any text, from [`examples/layout.clay`](../examples/layout.clay):

```clay norun
[fig, axs] = Plot subplots(2, 2, #{sharex: "col", sharey: "row"})
axs at(0) at(0) plot(epochs, loss, #{label: "$\\eta = 10^{-1}$"})
axs at(0) at(0) ylabel("loss $\\mathcal{L}$")
fig suptitle("Learning rate $\\eta$: loss $\\mathcal{L} = -\\sum_i y_i \\log \\hat{y}_i$")
fig legend(#{loc: "outside right", title: "learning rate"})
```

![Shared axes, math text and a figure legend](images/layout_shared.png)

```clay norun
[fig, m] = Plot subplotMosaic(["AAD", "BCD"])     // A over two columns, D over two rows
m get("A") legend(#{ncol: 3})
ax legend(#{bboxToAnchor: [1.02, 1], loc: "upper left"})   // beside the axes
```

![A mosaic of axes](images/layout_mosaic.png)

Text between `$` signs is math, in TeX's notation: `^` raises and `_` lowers the next character
or `{group}`, and they nest (`$e^{-x^2}$`); `\alpha` to `\omega` and `\Gamma` to `\Omega` are
Greek letters; operators and relations (`\pm \times \cdot \neq \approx \equiv \leq \ll
\propto \perp \parallel`), big operators (`\sum \prod \int \sqrt{x}`), calculus (`\partial
\nabla \infty`), arrows (`\rightarrow \Rightarrow \Leftrightarrow \mapsto`), sets (`\in
\notin \subset \subseteq \cup \cap \emptyset`, `\mathbb{R}` and N, Z, Q, C), logic
(`\forall \exists \neg \land \lor`) and others (`\langle \rangle \hbar \ell \oplus \otimes
\circ \ldots`) are their symbols; `\sin`, `\log`, `\exp`, `\max` and their kind are written
upright; `\frac{a}{b}` reads a/b (stacked, with a bar, and `\sum` takes its limits above and
below, in `$$...$$` display math); accents sit over their letter (`\hat{y}`, `\vec{v}`,
`\bar{x}`, `\overline{AB}`, `\tilde`, `\dot`, `\ddot`, `\check`, `\acute`, `\grave`), higher
over a capital or a tall letter; font commands (`\mathrm`, `\mathcal`, `\mathbf`, `\text`...)
show their letters as they are; and `-` is a minus sign. It works in every text: titles, labels, tick labels, legends, annotations. `\$`
is a dollar sign, and a lone `$` is just text. In Clay strings a backslash is written `\\`, so
`"$\\sigma^2$"` gives σ².

![Math symbols](images/math_symbols.png)

## Fields and polar axes

Polygons, meshes of cells and vector fields, from [`examples/fields.clay`](../examples/fields.clay):

```clay norun
ax fill(xs, ys, #{alpha: 0.5})
ax pcolormesh(X, Y, C, #{cmap: "RdBu", edgecolors: "white"})    // X, Y: edges, centres or mesh grids
ax quiver(xs, ys, U, V, speed, #{cmap: "plasma"})
```

![Fills, meshes and a vector field](images/fields.png)

`streamplot` draws a field's flow as lines, as matplotlib's does: they start all over the
field, stop where they come near others (so they are about evenly spaced), and each has an
arrow at its middle. Colour and width can follow a value, such as the speed:

```clay norun
ax streamplot(xs, ys, U, V)                                       // xs, ys: one per column, row
ax streamplot(xs, ys, U, V, #{color: speed, cmap: "plasma", linewidth: widths, density: 1.5})
```

![Streamlines, plain and by speed](images/streamplot.png)

Polar axes take angles in radians and radii. Lines and fills go straight between their points
(they don't follow the circle), bars become wedges, and `xticks` names the spokes, which makes radar charts
and wind roses:

```clay norun
[fig, axs] = Plot subplots(2, 2, #{projection: "polar"})
ax setThetaZeroLocation("N")                  // 0 at the top
ax setThetaDirection(-1)                      // clockwise
ax xticks(angles, ["speed", "accuracy", "memory", "latency", "cost"])
ax fill(angles, values, #{alpha: 0.25})       // a radar chart
ax bar(directions, counts, #{width: 0.39})    // a wind rose
```

![Polar axes](images/polar.png)

| Polar axes | |
|---|---|
| `setThetaZeroLocation(loc, offset)` | Where angle 0 points: `"E"` (the default), `"N"`, `"W"`, `"S"` or between (`"NE"`), plus an offset in degrees |
| `setThetaDirection(d)` | 1: angles grow anticlockwise (the default); -1: clockwise |
| `setRmax(r)`, `ylim(0, r)`, `rlim(0, r)` | The radius at the edge (by default the data's, rounded up) |
| `setRticks(values)`, `yticks(values)` | The radii marked with circles |
| `setRlabelPosition(degrees)` | Where the radius labels sit (22.5) |
| `xticks(angles, labels)`, `setThetagrids(degrees, labels)` | The spokes: angles in radians (or degrees) and their labels |

## Dates and densities

Dates on the x axis, shaded spans, and many points as hexagons or a 2-D histogram, from
[`examples/dates_density.clay`](../examples/dates_density.clay):

```clay norun
ax plot(["2024-01-01", "2024-01-02", ...], visits)        // or Date objects
ax axvspan("2024-03-29", "2024-04-01", #{color: "orange", alpha: 0.3, label: "Easter"})
ax axhspan(105, 115, #{color: "green", alpha: 0.15})

ax hexbin(xs, ys, #{gridsize: 40, bins: "log", cmap: "inferno"})
[counts, xedges, yedges, h] = ax hist2d(xs, ys, 30, #{cmin: 1})
```

![Date axes, spans, hexbin and hist2d](images/dates_density.png)

Dates are `Date` objects or text, `"2024-03-15"`, `"2024-03-15 09:30"` or `"2024-03-15T09:30:15"`, in
`plot`, `scatter`, `step`, `fillBetween`, `errorbar`, `stackplot`, `axvline`, `axvspan`, `text`,
`annotate` and `xlim`, and as `Date` objects in `bar` (text in `bar` names categories).
Ticks go on years, months, days, hours, minutes or seconds, whichever fit, and are
labelled briefly: a month's first day shows the
month and a year's first month the year, with what the labels leave out (`2024-Feb`) under the
end of the axis. Dates are taken as their clock time, as `Date` shows them, without time zones.
On a date axis, `xlim` gives days since the first date plotted (Clay's 32-bit floats can't
hold days since 1970 finer than a few minutes); `PlotDates` has the calendar sums.

## Flame graphs and icicles

Where a program spends its time, and how any whole divides into parts, from
[`examples/flamegraph.clay`](../examples/flamegraph.clay):

```clay norun
ax flamegraph(File read("out.folded"))                     // lines of "main;serve;handle 12"
ax icicle(#{home: #{photos: 995, music: 470}, var: 250}, #{unit: "MB", root: "/"})
```

![A flame graph and an icicle chart](images/flamegraph.png)

To see where a Clay program's time goes, run it with `clay --profile` (in Clay versions that
have it), which writes `program.folded` with a sample a millisecond, and draw that:

```clay norun
Plot figure(#{figsize: [12, 9]})
Plot flamegraph(File read("program.folded"), #{unit: "ms"})
Plot savefig("program.html")
```

A flame graph takes folded stacks: a line per stack, callers first, then how many samples were
taken there. The converters in [FlameGraph](https://github.com/brendangregg/FlameGraph) write
them from many profilers' output: `perf script | stackcollapse-perf.pl > out.folded`. The width
of a frame is its share of the samples, not when it ran: siblings are in order of name. Save it
as `.html` to hover over a frame for its full name, samples and share, and to click one to zoom
in on it (click it again to zoom out); names that don't fit are
cut short, and frames too narrow to see are left out.

Frames get thinner, then lose their names, when a deep profile doesn't fit, so give it a taller
figure: `Plot figure(#{figsize: [12, 10]})`. About four and a half frames fit in an inch.

Both charts take the same data. For paths split by something else, say so:
`Plot icicle(sizes, #{sep: "/"})` with `sizes` a Dict like `#{"usr/lib": 330, "usr/bin": 110}`.

## Treemaps and sunbursts

Two more views of a hierarchy, from [`examples/treemap.clay`](../examples/treemap.clay), taking
the same data as flame graphs and icicles:

```clay norun
ax treemap(disk, #{unit: "MB", values: true})              // disk: nested Dicts, as above
ax sunburst(disk, #{unit: "MB", root: "disk"})
```

![A treemap and a sunburst](images/treemap.png)

A treemap uses all of its space, so it suits many parts and comparing their sizes; a sunburst
shows the levels more clearly. Anything a group has of its own, besides its parts, is left as
plain space in a treemap and as a gap in the next ring of a sunburst. `maxdepth: 2` stops at two
levels. Save as `.html` to hover over a part for its path, amount and share.

## Signals, timelines and tables

Five more views, from [`examples/signals.clay`](../examples/signals.clay):

```clay norun
ax ecdf(times, #{label: "before"})                         // the share of times at or below each x
ax stem(ts, samples)                                       // a marker on a line from 0
ax eventplot(#{"n1": a, "n2": b}, #{linelengths: 0.7})     // a mark per event, a row per key
ax brokenBarh(#{"compile": [[4, 9], [22, 3]], "test": [[13, 8]]})    // [start, width]
ax heatmap(corr, #{annot: true, fmt: "%.2f", center: 0, xlabels: names, ylabels: names})
```

![An ecdf, stems, events, a timeline and a heatmap](images/signals.png)

An `ecdf` compares distributions without choosing bins, and reads directly: where a curve
crosses 0.95 is the time 95% of requests beat. `center: 0` puts zero at the middle of a
heatmap's colours, so negative and positive values differ in hue.
