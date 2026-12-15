


# lib_Leaflet

This is the Leaflet Interactive maps for OpenStreatMap for Convertigo



For more technical informations : [documentation](./project.md)

- [Installation](#installation)
- [Mobile Library](#mobile-library)
    - [Shared Components](#shared-components)
        - [LeafletMap](#leafletmap)


## Installation

1. In your Convertigo Studio click on ![](https://github.com/convertigo/convertigo/blob/develop/eclipse-plugin-studio/icons/studio/project_import.gif?raw=true "Import a project in treeview") to import a project in the treeview
2. In the import wizard

   ![](https://github.com/convertigo/convertigo/blob/develop/eclipse-plugin-studio/tomcat/webapps/convertigo/templates/ftl/project_import_wzd.png?raw=true "Import Project")
   
   paste the text below into the `Project remote URL` field:
   <table>
     <tr><td>Usage</td><td>Click the copy button at the end of the line</td></tr>
     <tr><td>To contribute</td><td>

     ```
     lib_Leaflet=https://github.com/convertigo/c8oprj-lib-leaflet.git:branch=8.4.0.0
     ```
     </td></tr>
     <tr><td>To simply use</td><td>

     ```
     lib_Leaflet=https://github.com/convertigo/c8oprj-lib-leaflet/archive/8.4.0.0.zip
     ```
     </td></tr>
    </table>
3. Click the `Finish` button. This will automatically import the __lib_Leaflet__ project


## Mobile Library

Describes the mobile application global properties

### Shared Components

#### LeafletMap

The Leaflet Shared Component. Use this component to add OpenStreetMaps maps to you applications.

**variables**

<table>
<tr>
<th>name</th><th>comment</th>
</tr>
<tr>
<td>autoCenter</td><td>Automatically centers map on current GPS position when enabled. A position that comes late (a fix slower than 5 s, a permission granted after the map shows) centers it too, unless the user moved the view meanwhile.
Example value:


```
true
```


</td>
</tr>
<tr>
<td>center</td><td>Map center coordinates used to initialize or recenter the map: a center that changes moves the view, also on a map shown again (viewKey). With autoCenter, a center given once the view follows the GPS position, or once the points were fitted because the GPS was refused, unavailable or too slow, does not move it; with fitPointsFirst, only while there is no point to fit. A map shown again (viewKey) goes to a center given at its opening that is not the one kept with its view, whatever autoCenter.
Example value:


```
{ lat: 48.8566, lng: 2.3522 }
```


</td>
</tr>
<tr>
<td>circles</td><td>Circle overlays rendered on the map.
Example value:


```
[{ lat: 48.8566, lng: 2.3522, radius: 1800, tooltip: 'Center', popup: 'Circle example' }]
```


</td>
</tr>
<tr>
<td>disabled</td><td>Disables map interactions (drag/zoom) when enabled.
Example value:


```
false
```


</td>
</tr>
<tr>
<td>fitBounds</td><td>The points the view fits (fitBounds, a margin around them, its zoom at most zoom): a list of { lat, lng } or [lat, lng], null for none. Fitted again when they change, not when the same points are given again; while autoCenter follows the GPS, only when the GPS failed, unless fitPointsFirst.
Example value:


```
[{ lat: 48.8566, lng: 2.3522 }, { lat: 45.764, lng: 4.8357 }]
```


</td>
</tr>
<tr>
<td>fitPointsFirst</td><td>true: the points of fitBounds come first. The view fits them whenever there are some, whatever autoCenter (the position of the GPS does not move it away from them) and center (a center that changes does not either). With no point to fit (none given, or a search that finds none), the view goes to the position of the GPS of autoCenter once it came, else to center, and follows center when it changes. false (default): as before, autoCenter first.
Example value:


```
true
```



</td>
</tr>
<tr>
<td>geoCodeSearchAddress</td><td>Displays a geocoding search bar on top of the map when enabled.
Example value:


```
true
```


</td>
</tr>
<tr>
<td>layers</td><td>Tile layer definitions rendered as base layers.
Example value:


```
[{ name: 'OpenStreetMap', source: 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', options: { maxZoom: 19, attribution: '© OpenStreetMap contributors' } }]
```


</td>
</tr>
<tr>
<td>markers</td><td>Marker overlays rendered on top of base layers.
Example value:


```
[{ lat: 48.85837, lng: 2.294481, options: { title: 'Eiffel Tower' }, tooltip: 'Eiffel Tower', popup: 'Paris preset: Eiffel Tower' }]
```
className (optional): classes added to the icon of the marker.
icon (optional): the icon of the marker instead of the default pin, { url, size, anchor } an image or { html, className, size, anchor } an HTML icon; size in pixels or [width, height] (32 by default), anchor [x, y] the point of the icon on the position (the middle of its bottom by default).


</td>
</tr>
<tr>
<td>minHeight</td><td>Minimum CSS height applied to the map container.
Example value:


```
'72vh'
```

 or 

```
'480px'
```


</td>
</tr>
<tr>
<td>polygons</td><td>Polygon overlays rendered on the map.
Example value:


```
[{ coord: [[48.8622, 2.3222], [48.8704, 2.3449], [48.8586, 2.3655]], tooltip: 'Area', popup: 'Polygon example' }]
```


</td>
</tr>
<tr>
<td>searchLabel</td><td>Label displayed inside the geosearch input.
Example value:


```
'Search address'
```


</td>
</tr>
<tr>
<td>selectedMarker</td><td>Index (in markers) of the marker shown as chosen, null for none: its icon gets the class leaflet-marker-selected, another color, and stands above the other markers. Changing it alone keeps the layers (an open popup stays).
Example value:


```
0
```


</td>
</tr>
<tr>
<td>viewKey</td><td>A key of the map, kept while the application runs: a map created again with the key of a map shown before (its page shown again) opens on its last view (center and zoom), without fitting its points again nor following the GPS of autoCenter again once it was centered on it. A map shown again whose center is not the one kept with its view (a center computed before it shows or within a second of its opening, a center where there was none) goes to it instead, also once autoCenter centered it, and a later position of the GPS leaves it there. Empty: the map opens on center and zoom each time.
Example value:


```
'orders-map'
```


</td>
</tr>
<tr>
<td>waitForCenter</td><td>true: the center is still to come (computed, read from a source): the map is created on it, instead of showing the example center first and moving to it then; at most 2 seconds, after which it is created without it. A map shown again on its last view (viewKey) does not wait. false (default): the map is created at once.
Example value:


```
true
```


</td>
</tr>
<tr>
<td>zoom</td><td>Initial zoom level.
Example value:


```
13
```


</td>
</tr>
</table>

**events**

<table>
<tr>
<th>name</th><th>comment</th>
</tr>
<tr>
<td>GpsCentered</td><td>This event will be emitted when the GPS has be acquired and the map centered on the current GPS position. The parent.out will hold a 


```

{
	lat: nnn,
	lng: mmm
}

```


Object holding the acquired GPS position.

</td>
</tr>
<tr>
<td>GpsError</td><td>This event will be emitted when the GPS position of autoCenter is refused, unavailable or too slow. The parent.out will hold


```

{
	code: n,		// 1 refused, 2 unavailable, 3 timeout
	message: '...'
}

```


The view then fits the points of fitBounds, else the markers.

</td>
</tr>
<tr>
<td>MapClick</td><td>This event will be emitted when the map itself is tapped (not a marker nor a control), to pick a position. The parent.out will hold


```

{
	lat: nnn,
	lng: mmm
}

```


</td>
</tr>
<tr>
<td>MapReady</td><td>This event will be emitted when the map is ready and displayed. The (map) will hold a reference to the underlying leaflet map object so you can use the leaflet Api to interact with it.

</td>
</tr>
<tr>
<td>MarkerClick</td><td>This event will be emitted when a marker is tapped. The parent.out will hold


```

{
	index: n,		// index of the marker in markers
	marker: {...},	// the entry of markers
	latlng: { lat: nnn, lng: mmm }
}

```


A marker may carry data of its own (an id, a row): it is given back in marker.

</td>
</tr>
</table>



