# TT · Timetable Tool

Editor for OmniTIMES timetable files (.OT7) with a map of the route and bus stops.
One file, `index.html`, served by GitHub Pages. Open timetables are kept in this browser until you close them.

## Timetable
- **Open timetable…** – choose both files of a service (Outward …O… and Inward …I…). They show Outward above Inward.
- **Bold red times** – times amended by hand, i.e. different from the time band (hover a time to see what the band gives).
- Click a trip to edit its journey/ETM code, bus working, crew duty, vehicle and publicity code, retime it, copy it or delete it. Double-click a time to change it.
- **Headway trip entry** – adds trips every N minutes with times from the bands. Journey codes: odd outward, even inward, 900+ for tendered journeys.
- **Save .OT7…** – saves both files under their original names with a new saved stamp.

## Time bands
Minutes between stops for each band. A trip takes its times from the band in force when it leaves its first stop.
**Retime all trips from bands** keeps the amended (bold) trips unless you choose ALL.

## Map & stops
- OpenStreetMap; the route line can follow roads (OSRM).
- **Load bus stops** downloads NaPTAN for an area (430 = West Midlands), or import a NaPTAN CSV.
- Click a grey stop to add it to the route (TT suggests the best place). Remove a stop or switch a timing point in the list or the stop's pop-up.
