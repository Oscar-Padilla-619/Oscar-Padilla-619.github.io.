[Home](index.html) | [About](about.html) | [Resume](resume.html) |
[kilauea Displacement](kilauea.html) | [New York Covid-19](NYCovid19.html) |
[United States Wildfires](USwildfire.html) | [Lake District National Park](Lake.html)

---

# Lake District National Park and Fells locations
**Tools:** ArcGIS Online
**Completed:** November 2026
![This map shows the location and relative height of each fell within the Lake District National Park ](images/Lake_District_Fells_Map.png)
*Interactive version, live as of November 2026: [public link](https://storymaps.arcgis.com/stories/9859ca55a64f46119f4a5a0ac83daa4d)*
## The question
The geographic question that this map answers is that of the location of each fell within the national park and information regarding the fell. this was published onto a web story board for a international audience to interact with to bring tourism to the park.
## Data
Basemap: [GB Light Grey](https://tiles.arcgis.com/tiles/qHLhLQrcvEnxjtPr/arcgis/rest/services/GB_Basemap_v1/VectorTileServer), [GB Hillshade](https://tiles.arcgis.com/tiles/qHLhLQrcvEnxjtPr/arcgis/rest/services/GB_Hillshade/MapServer), and [GB Cartographic](https://tiles.arcgis.com/tiles/qHLhLQrcvEnxjtPr/arcgis/rest/services/GB_Basemap_v1/VectorTileServer): Contains OS data © Crown Copyright and database right 2023 Contains data from OS Zoomstack, all are hyperlinked to the data sites

Fells: Adapted from The Database of British and Irish Hills v18

Lakes: Open Government License v3 (OGL) © Contains data supplied by UK Centre for Ecology &Hydrology. © Contains Ordnance Survey Data. Acknowledgement: Taylor, P.J. (2021). Spatial inventory of UK waterbodies. NERC EDS Environmental Information Data Centre(Dataset). https://doi.org/10.5285/b6b92ce3-dcd7-4f0b-8e43-e937ddf1d4eb [link for ArcGIS Online](https://services3.arcgis.com/Bb8lfThdhugyc4G3/arcgis/rest/services/UK_Lakes/FeatureServer)

Nation Parks: © Natural England copyright. Contains Ordnance Survey data © Crown copyright and database right 2024. [Link for National Parks data](https://services.arcgis.com/JJzESW51TqeY9uat/arcgis/rest/services/National_Parks_England/FeatureServer)

Rivers: Contains OS data © Crown Copyright and database right 2024 [Link to Rivers data](https://services.arcgis.com/qHLhLQrcvEnxjtPr/arcgis/rest/services/OS_OpenRivers/FeatureServer)

## Method
This map was built from the base layer and up to ensure that the map was designed around the parameters that were set for it. Building the base layer from scratch enable me to control the layering of the map to have specific  cut offs for each layer. From this I built a system of popups that included information regarding each fell within the popup panel that would link to a photo of the fells peak along with the height of the fell's peak. With everything in place, I was able to make the map story board by using the layers that I had made along with the popups to give a seamless experience using the web story board.
## A design choice I made and why
A design choice that I made was the way layers where ordered within the project. Having the layering I have allowed for me to perfectly creeat the cutoffs and parameters that each layer needed to be "seen" from when zooming in and out of the map. This gave a dynamic map that would show diffrent infmoation at different zoom/scale levels providing more infomration then a static map interface.
## A limitation of this map
One limitation on this map has is that at different zoom levels only gives so much information. When one zooms out, there is information that is "lost" as the map begins to cluster with the peaks creating a mesh of triangles. To combat the visual clutter, the name tags of specific fells are lost, so when the user is at that zoom scale; it would be difficult to find the fell they are looking for.
## What I would do differently
One thing that I would like to do differently is the the way the different layers transition from one to another, mitigating the visual clutter that happens when zooming out. For isntance, find a way where instead of the triangles all clustering together, I would further refine how the opacity changes. this would allow for the larger fells to stay in view providing a sense of dircation, but also including the names of those fells at the higher zoom level while the smaller fells would blend into the background.

---

[Back to all projects](index.html)
