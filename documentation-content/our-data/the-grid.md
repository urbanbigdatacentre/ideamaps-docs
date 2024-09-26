---
title: The Grid
author: andrew.c.clarke@glasgow.ac.uk
category: Understanding Our Data
tags: [data, map]  
---

# The Grid

All of the data that we generate is tied to 100m x 100m grid cells. These grid cells make up the different coloured rectangles that you see on the map.

We use the grid to divide urban areas up into regular and consistent shapes that allow us to more easily analyse different areas of the city — and present this information to you.

<img src="/docs/our-data/the-grid/the-grid-main.png" alt="the-grid-main" width="100%"/>

## Reading Grid Data

Our grid is the collection of colourful rectangles that you can see on our map. These rectangles represent 100 meter x 100 meter spaces in the real world.

You will quickly notice that these rectangles (grid cells) are coloured. These colours represent the classifications made by our models. Each dataset that you can explore on our map will change the colors of the rectangles because the classifications for each dataset are different.

<aside>
💡 For more information on changing the dataset that is presented on the Grid - take a look at the documentation on [our map](/docs/using-the-map/our-map).

</aside>

The classifications can either be Low (Blue) - Medium (Orange) - High (Red) for all of the different datasets you can explore on our map.

<img src="/docs/our-data/the-grid/grid-classifications.png" alt="grid-classifications" width="100%"/>

## Grid Boundaries

For each of the cities you can explore on our map - we set a boundary that marks the edge of the city. Beyond this boundary - you will not be able to see grid cells. Essentially this is the edge of the city.

These boundaries help us to define which areas are inside of the area that we will analyse and which are not. Areas inside the boundary are analysed by our model and assigned classifications on the grid for each dataset you can explore on our map. Areas outside the boundary are not analysed and are therefore not represented on the grid.

<img src="/docs/our-data/the-grid/grid-boundaries.png" alt="grid-boundaries" width="100%"/>

We recognise that the edges of cities are constantly shifting. We also recognise that different individuals and organisations will define the edges of a city differently. If you would like to talk more with us about our definitions of grid boundaries for a city you can see on our map - please get in touch with [**admin@ideamapsnetwork.org**](mailto:admin@ideamapsnetwork.org?subject=IDEAMAPS%20Network%3A%20Get%20In%20Touch)

## The Grid: Technical Information

The grid we present on our map is a spatial indexing system used to divide our study areas into 100x100m grid cells.

### Projection System

Our grid system is based on the Mollweide projection system. For more information on the Mollweide projection system - take a look at this page here.

To aggregate the model outputs, we use the [Global Human Settlement Layer - GHSL](https://ghsl.jrc.ec.europa.eu/ghs_fua.php). This uses the [Mollweide - ESRI:54009](https://epsg.io/54009) reference system.

<img src="/docs/our-data/the-grid/projection-system.png" alt="projection-system" width="100%"/>

### City Extents

The extent of the area captured by this spatial indexing system can be identified as the Functional Urban Area (FUA) of each city studied in the IDEAMAPS network of projects.

Our definition of a Functional Urban Area is as follows:

> **“Areas determined by actual urban sprawl and human activities, encompassing the core city and economically or socially integrated surrounding regions.”**

This diverges from administrative boundaries which are typically defined by government organisations.

<aside>
💡 If you have any further questions about the grid that we use across our map - please get in touch with [admin@ideamaps.org](mailto:admin@ideamaps.org)
</aside>
