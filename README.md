# wikipedia-pages-mapped-nyc

every street address in manhattan that an english wikipedia article mentions, as geojson.

map: https://wikipedia-pages-mapped-nyc.srv-d794d6214e294698.ondis.co

## the file

`manhattan-addresses-in-wikipedia.geojson`: 5,986 points. no wikipedia text, only where and which articles.

```json
{"type": "Feature",
 "geometry": {"type": "Point", "coordinates": [-74.004317, 40.736852]},
 "properties": {
   "address": "63 Bank Street",
   "articles": [{"title": "Sid Vicious",
                 "url": "https://en.wikipedia.org/wiki/Sid_Vicious",
                 "connection": ["event_took_place_there", "someone_died_there"]}]}}
```

`connection` is one or more of: `someone_lived_there`, `someone_died_there`, `someone_was_born_there`, `artist_studio_or_workplace`, `business_or_organisation_based_there`, `event_took_place_there`, `building_described`, `designed_or_built_by_someone`, `appears_in_fiction`.

## how it was made

1. english wikipedia's plain text dump of 2026-12-13 (19.4 million records).
2. a rough pattern keeps passages that name new york and hold something shaped like an address: 133,514 candidates.
3. each candidate is checked against nyc open data's address points: the house number has to exist on that manhattan street. 27,951 do. the coordinates come from that same city file, nothing is geocoded.
4. a model (typesafe's jev) reads each remaining sentence and answers five yes/no and multiple choice questions: is this a manhattan address, is it in a sentence or just in a list, is it a citation, does the text say what happened there, and what the connection is. code turns the answers into keep or drop. 13,581 sentences kept, on 5,986 addresses, from 7,114 articles.

## know before using

- manhattan only, for now.
- it has mistakes. two hand read samples of 200 at step 3 were about 3% wrong, before step 4. nobody has measured it after step 4.
- an address is missed when the article writes it in lower case, or when the building is gone and the number no longer exists.
- the connection is the model's reading of one sentence.

## credits

article titles and links: wikipedia. addresses and coordinates: nyc open data (address points).
