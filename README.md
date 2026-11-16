# Homegrown SC

An interactive map of independent farms, garden and farm suppliers, farmers markets,
community growing sites, and local butchers and meat markets across South Carolina.

The whole site is `index.html` plus the photos in `img/`. It needs no build step,
loads nothing from other sites, and runs under a strict Content-Security-Policy.

## Where the information comes from

Every place was checked against its public listing: Certified SC and Find Local from
the SC Department of Agriculture, the Clemson Area Food Exchange, and each business's
own website. Street addresses were matched with the US Census Geocoder and every pin
was tested against US Census county boundaries (`cb_2025_us_county_500k`). Researched
29 September 2026.

Butchers and meat markets come from a separate research list, built 30 October 2026
from the shops' own websites, SC Department of Agriculture lists and local
directories. Their street addresses were matched with the US Census Geocoder and their
pins tested against the same county boundaries; a shop whose address could not be
matched sits near its town as a hollow ring.

A listing is not proof a place is open today. Call ahead, and please respect private
farms and homes.

## Photos

Each photo in `img/` comes from that place's own SC Department of Agriculture listing
or business website, and is credited in the place's panel on the map.

## Licenses

- Libre Franklin font: SIL Open Font License, `licenses/OFL-LibreFranklin.txt`
- Phosphor Icons: MIT License, `licenses/PHOSPHOR-LICENSE.txt`
