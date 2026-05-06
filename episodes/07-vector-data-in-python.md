---
title: "Vector data in Python"
teaching: 30
exercises: 20
questions:
---

:::questions
- How can I read, inspect, and process spatial objects, such as points, lines, and polygons?
:::

:::objectives
- Load spatial objects.
- Select the spatial objects within a bounding box.
- Perform a CRS conversion of spatial objects.
- Select features of spatial objects.
- Match objects in two datasets based on their spatial relationships.
:::

## Introduction

In the preceding episodes, we have prepared, selected and downloaded raster data from before and after the wildfire event in the summer of 2023 on the Greek island of Rhodes. To evaluate the impact of this wildfire on the vital infrastructure and built-up areas we are going to create a subset of vector data representing these assets. In this episode you will learn how to extract vector data with specific characteristics like the type of attributes or their locations. The dataset that we will generate in this episode can lateron be confronted with scorched areas which we determine by analyzing the satellite images [Episode 9: Raster Calculations in Python](09-raster-calculations.md).

We'll be examining vector datasets that represent the valuable assests of Rhodes. As mentioned in [Episode 2: Introduction to Vector Data](02-intro-vector-data.md), vector data uses points, lines, and polygons to depict specific features on the Earth's surface. These geographic elements can have one or more attributes, like 'name' and 'population' for a city. In this episode we'll use [OpenStreetMap](https://www.openstreetmap.org) data via the [`osmnx`](https://osmnx.readthedocs.io) package.

To handle the vector data in python we use the package [`geopandas`](https://geopandas.org/en/stable/). This package allows us to open, manipulate, and write vector dataset through python.

![](fig/E07/pandas_geopandas_relation.png){alt="Pandas and Geopandas"}

`geopandas` enhances the widely-used `pandas` library for data analysis by extending its functionality to geospatial applications. The primary `pandas` objects (`Series` and `DataFrame`) are extended to `geopandas` objects (`GeoSeries` and `GeoDataFrame`). This extension is achieved by incorporating geometric types, represented in Python using the `shapely` library, and by offering dedicated methods for spatial operations like `union`, `spatial joins` and `intersect`. In order to understand how geopandas works, it is good to provide a brief explanation of the relationship between `Series`, a `DataFrame`, `GeoSeries`, and a `GeoDataFrame`:

- A `Series` is a one-dimensional array with an axis that can hold any data type (integers, strings, floating-point numbers, Python objects, etc.)
- A `DataFrame` is a two-dimensional labeled data structure with columns that can potentially hold different types of data.
- A `GeoSeries` is a `Series` object designed to store shapely geometry objects.
- A `GeoDataFrame` is an extended `pandas.DataFrame` that includes a column with geometry objects, which is a `GeoSeries`.

:::callout
## Introduce the Vector Data

In this episode, we will use the downloaded vector data from the `data` directory. Please refer to the [setup page](../learners/setup.md) on where to download the data. Note that we manipulated that data a little for the purposes of
this workshop. The link to the original source can be found on the [setup page](../learners/setup.md).
:::

## Get the administration boundary of study area

The first thing we want to do is to extract a polygon representing the
boundary of the Greek island of Rhodes. We will use `osmnx` to
directly get the boundary we want from OpenStreetMap as a
`GeoDataFrame`.

```python
import osmnx
gdf_rhodes = osmnx.geocode_to_gdf("Rhodes")
```

We can print out the `gdf_rhodes` variable:

```python
gdf_rhodes
```

```output
                                            geometry  bbox_west  bbox_south  \
0  MULTIPOLYGON (((27.68357 36.15271, 27.68381 36...  27.683572   35.876662

   bbox_east  bbox_north  place_id  osm_type  osm_id       lat        lon  \
0  28.247628   36.458283  49967493  relation  452614  36.17253  27.919402

   class    type  place_rank  importance addresstype    name  \
0  place  island          17    0.657008      island  Rhodes

             display_name
0  Rhodes, Aegean, Greece
```

The data are read into the variable fields as a `GeoDataFrame`. This is an extended data format of `pandas.DataFrame`, with an extra column `geometry`. To explore the dataframe you can call this variable just like a `pandas dataframe` by using functions like `.shape`, `.head` and `.tail` etc.

To visualize the polygons we can use the [`plot()`](https://geopandas.org/en/stable/docs/user_guide/mapping.html) function to the `GeoDataFrame` we have loaded `gdf_greece`:

```python
gdf_rhodes.plot()
```

![](fig/E07/rhodes_island.png){alt="rhodes_island"}


If you want to interactively explore your data you can use the [`.explore`](https://geopandas.org/en/stable/docs/user_guide/interactive_mapping.html) function in geopandas:

```python
gdf_rhodes.explore()
```
In this interactive map you can easily zoom in and out and hover over the polygon to see which attributes are stored in your GeoDataFrame. We can also see that we have the right Rhodes! This is not guaranteed, for example should you want to study Paris, Texas, you can imagine that you will have to be more specific in your search than simply

```python
osmnx.geocode_to_gdf("Paris")
```

We can get different areas by making our search more specific. For example to get the entire Municipality of Rhodes (which includes some additional small islands) we use

```python
osmnx.geocode_to_gdf("Municipality of Rhodes")
```

and if we wanted the city of Rhodes we can use

```python
osmnx.geocode_to_gdf({"city": "Rhodes", "country": "Greece"})
```

Now that we have the area of Rhodes, we can use the `to_file()`
function save this file for future use.

```python
gdf_rhodes.to_file('rhodes.gpkg')
```

## Get the vital infrastructure and built-up areas

### Road data from Open Street Map (OSM)

Now that we have the boundary of our study area, we will make use this to select the main roads in our study area. We will make the following processing steps:

1. Select key infrastruture of study area
2. Create a 100m buffer around the rounds. This buffer will be regarded as the infrastructure region. (note that this buffer is arbitrary and can be changed afterwards if you want!)

#### Step 1: Select key infrastructure of study area

To get the roads of Rhodes using `osmnx`, we first need to identify
the OpenStreetMap tag that all roads share. In OpenStreetMap find a
road and use the "Query features" functionality. This shows us the
tags associated with that OpenStreetMap item. No matter what road you
select, you should see that it has the ["highway"
tag](https://wiki.openstreetmap.org/wiki/Key:highway). For the purpose
of this study we are going to select all "key infrastructure", that is
roads classified as primary, secondary, or tertiary (Rhodes has no
motorways). To select those roads with `osmnx`, we use

```python
gdf_roads = osmnx.features_from_place("Rhodes", tags={"highway": ["primary", "secondary", "tertiary"]})
```

This `GeoDataFrame` will contain a row for each OSM element with the
highway tag equal to "primary", "secondary", or "tertiary". The
`GeoDataFrame` will have many columns, one for each tag that is
included in the data! A lot of the data may contain `NaN` (not a
number) values, indicating that the tag isn't set for that particular
element.

We can explore it using the same commands as above:

```python
gdf_roads.plot()
```

![](fig/E07/rhodes_roads.png){alt="rhodes_roads"}


#### Step 2: Create a 100m buffer around the key infrastructure

Now that we selected the key infrastructure, we want to create a 100m buffer around them. This buffer will be regarded as the infrastructure region.

As you might have notice, the numbers on the *x* and *y* axis of our plots represent longitude--latitude coordinates, meaning that the data is not yet projected. The current data has a geographic coordinate system with measures in degrees but not meters. Creating a buffer of 100 meters is not possible. Therfore, in order to create a 100m buffer, we first need to project our data. In our case we decided to project the data as
WGS 84 / UTM zone 31N, with EPSG code 32631 ([see chapter 03 for more information about the CRS and EPSG codes](/episodes/03-crs.md).

To project our data we use [.to_crs](https://geopandas.org/en/stable/docs/reference/api/geopandas.GeoDataFrame.to_crs.html). We first define a variable with the EPSG value (in our case 32631), which we then us in the to_crs function.

```python
epsg_code = 32631
key_infra_meters = gdf_roads.to_crs(epsg_code)
```
Now that our data is projected, we can create a buffer. For this we make use of [geopandas´ .buffer function](https://geopandas.org/en/stable/docs/user_guide/geometric_manipulations.html#GeoSeries.buffer) :

```python
key_infra_meters_buffer = key_infra_meters.buffer(100)
key_infra_meters_buffer
```

```output
element  id
way      16227449      POLYGON ((2775826.171 4301093.817, 2775826.588...
         23857290      POLYGON ((2779112.985 4324354.357, 2779108.587...
         23857299      POLYGON ((2780804.183 4323999.983, 2780817.907...
         23857798      POLYGON ((2779694.118 4324442.062, 2779695.972...
         23886864      POLYGON ((2779728.512 4324504.009, 2779723.279...
                                             ...
         1421333576    POLYGON ((2779741.465 4343498.846, 2779737.51 ...
         1427367408    POLYGON ((2776193.784 4332921.211, 2776203.207...
         1427367410    POLYGON ((2776216.001 4332728.573, 2776212.604...
         1427367412    POLYGON ((2776244.303 4332939.135, 2776312.669...
         1454525058    POLYGON ((2748832.697 4299996.89, 2748832.611 ...
Length: 1449, dtype: geometry
```

Note that the type of the `key_infra_meters_buffer` is a `GeoSeries` and not a `GeoDataFrame`. This is because the `buffer()` function returns a `GeoSeries` object. You can check that by calling the type of the variable.

```python
type(key_infra_meters_buffer)
```

```output
geopandas.geoseries.GeoSeries
```

Now that we have a buffer, we can convert it back to the geographic coordinate system to keep the data consistent. Note that we are now using the crs information from the `key_infra`, instead of using the EPSG code directly (EPSG:4326):


```python
key_infra_buffer = key_infra_meters_buffer.to_crs(gdf_roads.crs)
key_infra_buffer
```

```output
45       POLYGON ((27.72826 36.12409, 27.72839 36.12426...
58       POLYGON ((27.71666 36.11678, 27.71665 36.11678...
99       POLYGON ((27.75485 35.95242, 27.75493 35.95248...
100      POLYGON ((27.76737 35.95086, 27.76733 35.95086...
108      POLYGON ((27.76706 35.95199, 27.76702 35.95201...
                               ...
18876    POLYGON ((28.22855 36.41890, 28.22861 36.41899...
18877    POLYGON ((28.22819 36.41838, 28.22825 36.41845...
18878    POLYGON ((28.22865 36.41904, 28.22871 36.41912...
18879    POLYGON ((28.23026 36.41927, 28.23034 36.41921...
18880    POLYGON ((28.23020 36.41779, 28.23007 36.41745...
Length: 1369, dtype: geometry
```

As you can see, the buffers created in `key_infra_buffer` have the `Polygon` geometry type.

To double check the EPSG code of key_infra:

```python
print(key_infra.crs)

```

```output
EPSG:4326
```

### Get built-up regions from OpenStreetMap

Now that we have a buffered dataset for the key infrastructure of
Rhodes, our next step is to create a dataset with all the built-up
areas. We can do this in the same way that we retrieved the road data,
by using the [landuse
tag](https://wiki.openstreetmap.org/wiki/Key:landuse). We assume the
built-up regions to be the union of three types of land use:
"commercial", "industrial", and "residential".

Note that for the simplicity of this course, we limit the built-up regions to these three types of land use. In reality, the built-up regions can be more complex also there is definately more high quality (e.g. local government).

Now it will be up to you to create a dataset with valueable assets. You should be able to complete this task by yourself with the knowledge you have gained from the previous steps and links to the documentation we provided.

:::challenge
## Exercise: Get the built-up regions

Create a `builtup_buffer` of land-use using the following steps:

1. Select the land use data for "commercial", "industrial", and "residential".
2. Create a 10m buffer around the land use data.
3. Visualize the results.

After completing the exercise, answer the following questions:

1. You can select all landuse types using `tags={"landuse": True}`. How many unique land use types are there?
2. After selecting the three types of land use, how many entries (rows) are there in the results?

::::solution
```python
# Define the landuses we want to select
builtup_labels = ['commercial', 'industrial', 'residential']

builtup = osmnx.features_from_place("Rhodes", tags={"landuse": builtup_labels})

# Create 10m buffer around the built-up regions in the correct CRS then convert back
builtup_buffer = builtup.to_crs(epsg_code).buffer(10).to_crs(builtup.crs)

# Get the number of entries
print(len(builtup_buffer))

# Visualize the buffer
builtup_buffer.plot()
```

![](fig/E07/rhodes_builtup_buffer.png){alt="rhodes_builtup_buffer"}

::::
:::

## Merge the infrastructure regions and built-up regions

Now that we have the infrastructure regions and built-up regions, we can merge them into a single region. We would like to keep track of the type after merging, so we will add two new columns: `type` and `code` by converting the `GeoSeries` to `GeoDataFrame`.

First we convert the buffer around key infrastructure:

```python
data = {'geometry': key_infra_buffer, 'type': 'infrastructure', 'code': 1}
gdf_infra = gpd.GeoDataFrame(data)
```

Then we convert the built-up buffer:

```python
data = {'geometry': builtup_buffer, 'type': 'builtup', 'code': 2}
gdf_builtup = gpd.GeoDataFrame(data)
```

After that, we can merge the two `GeoDataFrame` into one:

```python
import pandas as pd
gdf_assets = pd.concat([gdf_infra, gdf_builtup]).reset_index(drop=True)
```

In `gdf_assets`, we can distinguish the infrastructure regions and built-up regions by the `type` and `code` columns. We can plot the `gdf_assets` to visualize the merged regions. See the [geopandas documentation](https://geopandas.org/en/stable/docs/user_guide/mapping.html) on how to do this:

```python
gdf_assets.plot(column='type', legend=True)
```

![](fig/E07/rhodes_assets.png){alt="rhodes_assets"}


Finally, we can save the `gdf_assets` to a file for future use:

```python
gdf_assets.to_file('assets.gpkg')
```


:::keypoints
- Use `osmnx` to download OpenStreetMap data.
- Spatial objects can be plotted directly with `GeoDataFrame`'s `.plot()` method.
- Convert CRS of spatial objects with `.to_crs()`. Note that this generates a `GeoSeries` object.
- Create a buffer of spatial objects with `.buffer()`.
- Merge spatial objects with `pd.concat()`.
:::
