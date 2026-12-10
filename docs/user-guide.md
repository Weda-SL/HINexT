<p><img src="brand/hinext-logo.svg" alt="HINexT" height="48"></p>

# User Guide

A printable copy of this guide is in [HINexT-User-Guide.pdf](../public/HINexT-User-Guide.pdf). The app also opens it from the ☰ menu (**User guide**).

## Getting started

HINexT is a free pinch analysis tool that runs in your web browser. It is a modern successor to HINT. You can use it for teaching and for small industrial studies.

HINexT was inspired by HINT, the free teaching software created by Ángel Martín and Fidel A. Mato at the University of Valladolid, Spain. They described it in their paper [Hint: An educational software for heat exchanger network design with the pinch method](https://doi.org/10.1016/j.ece.2007.08.001) (*Education for Chemical Engineers*, 2008). We are grateful for their work, which taught pinch analysis to many students.

You need only a computer with an up-to-date browser (Chrome, Edge, Firefox or Safari). There is nothing to install and no account to create.

1. Open the HINexT link: **[https://hinext.netlify.app](https://hinext.netlify.app/)**
2. The app opens straight away with an example. If you need a new project click on the ☰ menu and click new blank project.
3. Your work is saved automatically in your browser on your own computer. Nothing is sent anywhere else.

## Quick start (5 minutes)

The fastest way to see HINexT at work is to open a built-in example.

1. Load an example. The **four-stream problem** (Kemp, 2007; Linnhoff et al., 1982) is a good first choice.
2. Look at the stream table on the **Data** tab. The four streams are already entered.
3. Set ΔTmin to 10 K.
4. Check the results. You should see a minimum hot utility of 20 kW, a minimum cold utility of 60 kW, and a pinch at 90 °C (hot) / 80 °C (cold).
5. Open the curves and change ΔTmin. Every curve and target updates straight away.

Two more examples are included for checking: Linnhoff & Hindmarsh (1983) and the two-reactor process from Smith (2016).

## Entering streams

Enter your process streams on the **Data** tab, one row per stream. HINexT decides whether each stream is hot or cold from its temperatures.

| Field | What to enter | Required? |
| --- | --- | --- |
| Name | Any label, e.g. "Reactor feed" | Yes |
| Supply temperature | Starting temperature of the stream | Yes |
| Target temperature | Final temperature of the stream | Yes |
| CP or heat load | Enter one of the two; HINexT works out the other | Yes |
| Film coefficient (h) | Needed for area and cost targets | For area/cost only |
| Individual ΔT contribution | Overrides ΔTmin/2 for this stream only | No |

Leave the individual ΔT contribution empty unless a stream needs a different approach temperature.

## Setting up utilities

You can add as many hot and cold utilities as you need, such as LP and HP steam, hot oil, cooling water or refrigeration.

For each utility, enter:

- **Type**: constant temperature (e.g. steam) or changing temperature (e.g. hot oil, cooling water). For a changing-temperature utility, give its inlet and outlet temperatures.
- **Cost** in $/kW·yr, used for the operating cost.
- **ΔT contribution** (optional), if it should differ from ΔTmin/2.

HINexT places the utilities for you. Hot utilities are used coldest first, so the cheapest suitable level carries as much of the load as it can. Cold utilities are used warmest first. If no utility can meet part of the demand, HINexT tells you how much is left over.

## ΔTmin, the problem table and the heat cascade

Enter your ΔTmin value. All targets, tables and curves update when you change it, so you can see its effect at once.

HINexT shows the **Problem Table** and the **heat cascade** as tables, the way they are worked by hand in class:

- Hot streams are shifted down and cold streams up by their ΔT contribution (ΔTmin/2 by default). Utilities are shifted in the same way.
- Each temperature interval shows its heat surplus or deficit.
- The cascade shows the heat flow between intervals. The pinch, where the heat flow is zero, is highlighted.

## Curves and exporting them

HINexT draws four curves from your data:

| Curve | What it shows |
| --- | --- |
| Composite curves | Hot and cold composites; the gap between them gives the minimum utilities |
| Shifted composite curves | The same curves on shifted temperatures, touching at the pinch |
| Grand composite curve | Net heat flow against shifted temperature, with your utility levels placed on it |
| Balanced composite curves | Process streams plus the targeted utilities, used for the area target |

Each curve can be downloaded as an **SVG** (sharp at any size, good for papers) or a **PNG** image (high resolution, good for slides and reports).

## Targets and costs

The **Targets & costs** tab gives the main results of the study in one place:

- Minimum hot and cold utility (QH,min and QC,min), with the duty of each utility
- Pinch temperatures (hot and cold side)
- Minimum number of units, overall and for maximum energy recovery
- Heat transfer area target (Bath formula)
- Capital, operating and total annual cost

### Choosing a capital cost model

| Model | Form |
| --- | --- |
| Power law | a + b·A^c |
| Linear | a + b·A |
| Separate | Different parameters for exchangers, heaters and coolers |
| Your own | Any formula in terms of area A |

Enter an interest rate and plant life to turn the capital cost into an annual cost.

### Finding the best ΔTmin (supertargeting)

HINexT plots total annual cost against ΔTmin and marks the lowest point. Click **Use this ΔTmin** to apply that value to the whole project.

## Saving, sharing and undoing

- **Autosave**: your current project is kept in your browser, so it is still there when you come back on the same computer and browser.
- **Save to a file**: save the project as a `.pinch` file (Ctrl+S). Keep this file as your backup.
- **Share with others**: send the `.pinch` file by email or any other way. The other person opens it in HINexT, or simply drags it onto the page.
- **Undo and redo**: Ctrl+Z and Ctrl+Y. Each step is named, so you can see what you are undoing.
- **Units**: switch between °C and K, and between kW and MW, at any time. Results stay the same.

Clearing your browser data deletes the autosaved project. Save a `.pinch` file for any work you want to keep.

## Limitations

This is a test version. Please keep the following in mind:

- It covers energy, area and cost targeting, and heat exchanger network design.
- Utility temperatures, costs and film coefficients in the built-in examples are for illustration only. Their area and cost figures are not published benchmark values. The energy targets are.
- The split of area between exchangers, heaters and coolers is approximate. It is used only by the "separate" cost model.
