# Virginia Locality GIS Finder

A one-page map tool for looking up a Virginia property address and finding:

- **Which locality it is in.** Virginia's 38 independent cities are separate from the counties around them, and a mailing address (like "Richmond, VA") doesn't always match the locality. The tool places the address on the map and checks it against the state's official city and county boundaries.
- **That locality's public GIS.** One click opens the county or city GIS or parcel viewer. All 95 counties and 38 independent cities are included.
- **The FEMA flood zone at the address,** with the flood map panel and a link to FEMA's official flood map.

## How to use it

Type an address in the search bar and pick a match. You can also type a county or city name, or click any shape on the map. Use the layers button on the map to switch to aerial photos or show FEMA flood zones (zoom in close to see them).

## Data sources

- Address search and city/county boundaries: Virginia Geographic Information Network (VGIN). Backup address search: Esri World Geocoding Service.
- Flood zones: FEMA National Flood Hazard Layer.
- Background maps: Esri.
- GIS links: gathered from each locality's public website, last checked December 16, 2026.

Everything shown comes from public government sources. Addresses typed into the tool are sent to those services to look them up and are not saved anywhere.

## Limits

- Boundaries are for reference, not legal or survey use.
- Flood zone results are for reference only and are not an official flood zone determination. Check FEMA's official map.
- Localities sometimes move their GIS websites. If a link is broken, use the "Search the web for this GIS" link in the tool.

## Updating

To update the tool, upload a new `index.html` to this repository. The website refreshes within a few minutes.
