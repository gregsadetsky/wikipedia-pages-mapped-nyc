# wikipedia-pages-mapped-nyc

every street address in manhattan that an english wikipedia article mentions, as geojson.

map: https://wikipedia-pages-mapped-nyc.srv-d794d6214e294698.ondis.co

## the file

`manhattan-addresses-in-wikipedia.geojson`: 8,176 points, from 8,923 articles. no wikipedia text, only where and which articles.

```json
{"type": "Feature",
 "geometry": {"type": "Point", "coordinates": [-74.004317, 40.736852]},
 "properties": {
   "address": "63 Bank Street",
   "approximate": false,
   "articles": [{"title": "Sid Vicious",
                 "url": "https://en.wikipedia.org/wiki/Sid_Vicious",
                 "connection": ["event_took_place_there", "someone_died_there"]}]}}
```

`approximate` is true for 1,690 points: the article gives a house number the city no longer lists (a demolished or merged building), so the point sits at the nearest number that still exists on the same side of the street, at most 6 away.

`connection` is one or more of: `someone_lived_there`, `someone_died_there`, `someone_was_born_there`, `artist_studio_or_workplace`, `business_or_organisation_based_there`, `event_took_place_there`, `building_described`, `designed_or_built_by_someone`, `appears_in_fiction`.

## how it was made

1. english wikipedia's plain text dump of 2026-12-13 (19.4 million records).
2. a rough pattern keeps passages that name new york and hold something shaped like an address: 133,103 candidates.
3. each candidate is checked against nyc open data's address points: the house number has to exist on that manhattan street, or sit next to one that does. 42,022 pass. the coordinates come from that same city file, nothing is geocoded.
4. a model (typesafe's jev) reads each of those with the text around it and answers five yes/no and multiple choice questions: is this a manhattan address, is it in a sentence or just in a list, is it a citation, does the text say what happened there, and what the connection is. code turns the answers into keep or drop. 20,393 mentions kept. rows where the model's answers land in the middle are left out.

## know before using

- manhattan only, for now.
- it has mistakes. two hand read samples of 200 at step 3 were about 3% wrong, before step 4. after step 4, about 110 rows were read where the model disagreed with earlier hand written rules, and the model was right in nearly all of them. no random sample of the final file has been counted.
- an address is missed when no number near it exists today, or when the article never names new york.
- the connection is the model's reading of one sentence.

## credits

article titles and links: wikipedia. addresses and coordinates: nyc open data (address points).
