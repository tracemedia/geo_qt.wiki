The toolkit provides a number of base classes that can be overridden to create custom data-processing, rendering, and user interface tools. Maps are specified using a config object which includes map layers, data sources, and styling options.

The main base classes are as follows:

**MapQt**: Main Qt map window that contains the map layers. A map is initialised with a canvas size, a projection in Proj4 format, and a geographic extent.

**Layer**: Abstract Map Layer class. Renders a map layer as an image, and can handle many millions of map features. 

**MapDialog**: User interface for manipulating the visualisation. The map parameters, and the layer styles and properties can be edited via the dialog. The layer styles are in JSON format which allows for nested data-structures.

The visualisations are generated from a composite of map layers, which means that layers can be edited and re-rendered individually. Examples of map layers types include:

**GeoJsonLayer**: Simple GeoJson parser and renderer, can be extended for custom styling. This has been used for rendering country boundaries and city level OSM data.

**PointDataLayer**: Simple point data renderer, can be extended for custom styling.

**ThematicPointLayer**: Point data renderer that maps data properties to text and point styles. The styles can be specified either globally or per feature.

**ModestMapsLayer**: [ModestMaps](https://github.com/stamen/modestmaps-py) layer renders tiles from providers including Open Street Map and Microsoft Bing. This is useful for plotting the data against city level basemaps.

**BasemapLayer**: [Matplotlib Basemap](http://matplotlib.org/basemap/) layer, used for rendering country boundaries on a wide variety of map projections that not handled by the GeoJsonLayer. The Matplotlib paths are extracted and rendered to a PySide image layer.

**Timeline**  
Each of the main base classes are overridden to create animated maps. **TimelineMap** and **TimelineDialog** include a date range for the complete dataset, and the date range of the current view. The dialog has controls for setting the current date range, playing the animation, and outputting each frame as an image.  
**TimelineDataLayer** displays the map data and can overridden to specify how the features are rendered as a function of the current date range. 