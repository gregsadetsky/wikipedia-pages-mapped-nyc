# wikipedia-pages-mapped-nyc

every street address in new york city that an english wikipedia article mentions, as geojson.

map: https://nycwikipedia.greg.technology

## all five boroughs

`nyc-addresses-in-wikipedia.geojson`: 10,957 points from 10,588 articles, with a `borough` on each. manhattan 8,596, brooklyn 1,330, bronx 459, queens 404, staten island 168. `approximate` is true for 2,198.

156,619 candidates in the dump, 58,394 where the city lists the address (or a neighbour of it) in at least one borough, all of them read by the model. an address written as a range ("255-257 Pearl Street") keeps the range as its label here.

```json
{"type": "Feature",
 "geometry": {"type": "Point", "coordinates": [-73.861448, 40.754597]},
 "properties": {
   "address": "34-56 107th Street",
   "borough": "Queens",
   "approximate": false,
   "articles": [{"title": "Louis Armstrong House",
                 "url": "https://en.wikipedia.org/wiki/Louis_Armstrong_House",
                 "connection": ["someone_lived_there"]}]}}
```

what is different from the manhattan run: the same street and number often exist in several boroughs ("350 Fifth Avenue" is in manhattan and in brooklyn), so the model also answers one yes/no per borough, and a mention is kept only when one borough is clear and the city lists the address there. queens numbers ("34-56") are read as one house number.

282 random rows outside manhattan were read against the text: 2 were in the wrong place, both marked approximate. one of the two causes is fixed.

## the manhattan file (the first run, kept as it was)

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

- the map shows the five borough file.
- it has mistakes. a random sample of 200 published rows was read against the article text: 1 had the wrong address (0.5%), about 4 had a doubtful connection (2%). 200 is a small sample, so the real share of wrong addresses could be up to 2 or 3%.
- an address is missed when no number near it exists today, or when the article never names new york.
- the connection is the model's reading of one sentence.

## credits

article titles and links: wikipedia. addresses and coordinates: nyc open data (address points).
