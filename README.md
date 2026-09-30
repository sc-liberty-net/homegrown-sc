# Homegrown SC

An interactive map of 431 independent farms, garden and farm suppliers, farmers
markets and community growing sites across South Carolina.

The whole site is `index.html` plus the photos in `img/`. It needs no build step,
loads nothing from other sites, and runs under a strict Content-Security-Policy.

## Where the information comes from

Every place was checked against its public listing: Certified SC and Find Local from
the SC Department of Agriculture, the Clemson Area Food Exchange, and each business's
own website. Street addresses were matched with the US Census Geocoder and every pin
was tested against US Census county boundaries (`cb_2025_us_county_500k`). Researched
29 September 2026.

A listing is not proof a place is open today. Call ahead, and please respect private
farms and homes.

## Photos

Each photo in `img/` comes from that place's own SC Department of Agriculture listing
or business website, and is credited in the place's panel on the map.

## Licenses

- Libre Franklin font: SIL Open Font License, `licenses/OFL-LibreFranklin.txt`
- Phosphor Icons: MIT License, `licenses/PHOSPHOR-LICENSE.txt`
