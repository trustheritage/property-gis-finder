# GIS Finder: Virginia, North Carolina and South Carolina

An internal Heritage Insurance Partners tool for looking up a property address in Virginia, North Carolina or South Carolina. Pick the state from the menu in the top left (Virginia is selected by default), then search an address to find:

- **Which county or city it is in.** A mailing address (like "Richmond, VA") doesn't always match the locality, and Virginia's 38 independent cities are separate from the counties around them. The tool places the address on the map and checks it against official boundaries.
- **That locality's public GIS.** One click opens the county or city GIS or parcel viewer. All 95 Virginia counties and 38 independent cities, 100 North Carolina counties and 46 South Carolina counties are included.
- **Property records,** where the locality has a separate property search or property card site. For many localities the property cards are inside the GIS viewer, and the tool says so.
- **Property details:** ground elevation, straight-line distance to the coast (the nearest ocean, bay or sound, named) and the FEMA flood zone, with base flood elevation, flood map panel and a link to FEMA's official flood map.
- **A copyable property summary** in plain text, for quoting files or AMS360 notes.

## How to use it

1. Choose the state in the top-left menu.
2. Type an address in the search bar and pick a match. You can also type a county or city name, or click any shape on the map.
3. Open the GIS or property records from the panel on the right, and use **Copy property summary** to paste the results elsewhere.

Use the layers button on the map to switch between light gray, street and aerial maps, or to show FEMA flood zones (zoom in close to see them). Recent searches are listed in the panel.

A link ending in `#nc` or `#sc` opens North Carolina or South Carolina directly.

## Data sources

- **Address search:** Virginia Geographic Information Network (VGIN); NC OneMap (AddressNC); South Carolina Revenue and Fiscal Affairs Office. Backup in all three states: Esri World Geocoding Service.
- **Boundaries:** VGIN (Virginia cities and counties); U.S. Census Bureau (North Carolina and South Carolina counties).
- **GIS and property records links:** gathered from each locality's public website, NC State University Libraries' county GIS directory and SC DNR's county parcel viewer list. Last checked December 16, 2026.
- **Flood zones:** FEMA National Flood Hazard Layer.
- **Elevation:** U.S. Geological Survey (USGS) Elevation Point Query Service.
- **Coastline:** U.S. Census Bureau water data (Atlantic Ocean, bays, sounds and harbors).
- **Background maps:** Esri.

Everything shown comes from public government sources. Addresses typed into the tool are sent to those services to look them up. Recent searches are kept only in your own browser and are not sent or stored anywhere else.

## Limits

- Boundaries are for reference, not legal or survey use.
- Flood zone results are for reference only and are not an official flood zone determination. Check FEMA's official map.
- Distance to coast is straight-line and approximate (within about half a mile). It measures to the nearest ocean, bay or sound shoreline, not tidal rivers or creeks. Carriers measure distance to coast in different ways.
- This tool shows reference information only. It does not make coverage or underwriting decisions.
- Localities sometimes move their GIS websites, and some viewers ask for a free sign-in. If a link is broken, use the "Search the web for this GIS instead" link in the tool.

## Updating

To update the tool, upload a new `index.html` to this repository. The website refreshes within a few minutes.
