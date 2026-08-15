# Additional Thoughts
In the below stuff I think I'm guilty of making the API match the data sources too closely. I think as a developer calling `GET /plants` I don't care whether the data comes from iNaturalist or the DNR, I just want all the info for one species in one API call — so for example the `Plant` object should include both `dnr_url` and `inaturalist_url` and the `dnr_url` can be blank if it's not on their list.

# First Thoughts
## Ideas
Here are some ideas for resources we could start with:

- Something to query the [DNR Regulated Species](https://dnr.wisconsin.gov/topic/Invasives/RegulatedSpecies) list:
- Something for plants
  - iNaturalist uses `taxa`/`taxon` for every rank but we probably want to limit to just species
  - iNaturalist distinguishes between native and non-native, but I don't think they have an `invasive` tag
    - We could limit our resource to non-native and then have flags for invasive/prohibited/restricted?
- Something for locations - either how iNaturalist does it or break it into city/county/zip code or something else
## Objects
### Regulated Species
This is the info the DNR has on their pages:
```ts
type RegulatedSpecies =
  { id: int
  , common_names: string[]
  , scientific_names: string[]
  , nr40_regulated: "restricted" | "prohibited"
  , url: string
  }
```
### Plants
This would overlap a lot with iNaturalist:
```ts
type Plant =
  { id: int // we could even reuse the iNaturalist taxon id if we want
  , common_names: string[]
  , scientific_names: string[]
  , url: string
  // todo: think of better name:
  , nonnativeness: "introduced" | "established" | "invasive" | "prohibited" | "restricted"
  }
```
### Locations
TODO
## Routes
### Plants
```
GET /plants -> Plant[]
  Parameters:
  - common_name: string (allow searching/partial name matching)
  - scientific_name: string (allow searching/partial name matching)
  - regulated: bool (is it on the DNR list?)
  - nonnativeness: "introduced" | "established" | "invasive" | "prohibited" | "restricted" (filter)

GET /plants/{id} -> Plant
```
### Regulated Species
```
GET /regulated_species -> RegulatedSpecies[]
  Parameters:
    - common_name: string (allow searching/partial name matching)
    - scientific_name: string (allow searching/partial name matching)
    - nr40_regulated: "restricted" | "prohibited" (filter)

GET /regulated_species/{id} -> RegulatedSpecies
```
### Locations
TODO
## Future Ideas
It doesn't really make sense for plants or regulated species to have PUT/POST/DELETE routes since the data comes from external sources - but if we do a dashboard, we can add resources related to that, like:
- Starred species
- Starred locations
- Saved queries, e.g. `{plants} observed in {location} during {time}`

And all of those could have the full set of GET/PUT/POST/DELETE