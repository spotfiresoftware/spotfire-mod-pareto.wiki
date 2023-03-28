This Mod for TIBCO Spotfire® can be used to highlight the most important among a (typically large) set of factors by combining both bars and line charts, with individual values represented by bars in descending order, and the cumulative total represented by the line.

They are useful when analyzing data where many courses of action are competing for attention, for instance indicating the frequency or causes of problems, as well as their cumulative impact. Pareto charts help to find the problems to prioritize in order to observe the greatest overall improvement.

# Installation

## Opening the visualization in TIBCO Spotfire® Analyst

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-pareto/releases), locate and download the .mod file.
2. Drag the .mod file into an analysis in TIBCO Spotfire® Analyst.

For information on how to use and share visualizations mods, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_what_is_a_visualization_mod_.htm).

## Running the project in TIBCO Spotfire®

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-pareto/releases), locate and download the source code.
2. [Build the project](https://github.com/tibcoSoftware/spotfire-mod-pareto) in your preferred code editor. [Microsoft Visual Studio Code](https://code.visualstudio.com) is highly recommended.
3. Open an analysis in TIBCO Spotfire® and select Tools > Development > Create visualization mod from the menubar to connect to the project.

For information on how to get started with visualization mod development, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_how_to_use_a_visualization_mod.htm).

# Data Requirement

**Every mod handles missing, corrupted and/or inconsistent data in different ways. It is advised to always review how the data is visualized.**

To make the Pareto chart work properly, the underlying data must be formatted in a certain way. A data table with at least two columns is required. At least one column should contain categories and a second column should contain the values for each category.

Negative values are not allowed in the Pareto chart. If any are detected an error message is displayed.

# Setup

In our example dataset, we have two columns: Defects, Frequency

Defects | Frequency
-- | --
1 | 50
2 | 30
3 | 15
4 | 5
5 | 3
6 | 2
7 | 1
8 | 1
9 | 1
10 | 1

A Pareto chart can be configured with the following settings:
* Category axis: The ‘Defects’ column
* Value axis: The ‘Frequency’ column

Optionaly, another column could be used to color to split the bars with colored segments by another category.

# Interpretation

Pareto analysis is a technique used for decision-making. Pareto principle is based on the 80/20 rule (the red dotted line) which says “80% of impacts are due to 20% of causes”. It emphasizes that a major number of issues are created by a relatively smaller number of underlying causes. You can focus on a vital few root causes of the problem and ignore the trivial many.

This chart makes sense for data with counts for values of a nominal variable or category. They show the ordered frequency counts of values for the different levels of a categorical or nominal variable.

A Pareto chart is a statistical chart which orders the causes or problems in the descending order of their frequency and their cumulative impact. Histogram chart is used inside the Pareto chart to rank the causes. This is a special example of a combination chart where the bars are ordered from highest to lowest with the axis on the left and a line (the blue line) for the cumulative frequency represented as a curve with its axis on the right.

# Configuration

## Tooltip

You can customize the content of the tooltip displayed when hovering bars, from the visualization properties.

# Usage

## Marking

* Select a bar to mark it
* Select a marker on the cumulative line to mark bars within the selected cumulative value
* Select the 80/20 cut-off line to mark bars that are within the 80% cumulative value
* Hold the ctrl key to mark several bars and line markers,
* Click and drag to mark several bars and line segments and markers with a rectangle
* Clear any marking by clicking on the background

## Hover

* Hover a bar to show tooltip with customizable information
* Hover a cumulative line marker to show a tooltip with the cumulative percentage