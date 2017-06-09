## Initially...

* [x] Display mapbox-gl-js map.
* [ ] Create some GeoJSON test data, simulating what the server component will spit out from a recorded track.
* [ ] Create a track loader sidebar - shows a list of tracks from the server (or local JSON files in this case).
* [ ] Selecting a track will create a copy in one of the offline storage mechanisms.
* [ ] You're then editing that file and constantly updating the offline store, when you're done there should be an option to POST it to the server. I can figure out the exact flow for that later (overwrite previous track, create new one, version named tracks?).

## Once you've selected a track...

* [ ] Zoom map to contain track.
* [ ] Each GPS lnglat coord is a vertex with directed edges connecting them.
* [ ] Marker on each vertex, styled line between them.
* [ ] Markers can be selected (click/tap on a vertex)
* [ ] Markers can be deselected (click/tap on map or `esc` key)
* [ ] Markers can be created (`Context menu -> Add marker {after|before}` on a vertex to insert midway along the prev/next edge)
* [ ] Markers can be dragged (click/touch-drag) to correct erroneous GPS data.
* [ ] Markers can be removed (`delete` key, or `backspace` key, or `Context menu -> Remove marker`).
* [ ] Context menu can be activated by right clicking or touch-holding.
