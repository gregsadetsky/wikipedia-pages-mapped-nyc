# wikipedia-pages-mapped-nyc

every street address in new york city (all five boroughs) that an english wikipedia article mentions, as geojson.

map: https://nycwikipedia.greg.technology

## the file

`nyc-addresses-in-wikipedia.geojson`: 10,957 points from 10,588 articles. manhattan 8,596, brooklyn 1,330, bronx 459, queens 404, staten island 168. no wikipedia text, only where and which articles.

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

`approximate` is true for 2,198 points: the article gives a house number the city no longer lists (a demolished or merged building), so the point sits at the nearest number that still exists on the same side of the street, at most 6 away.

`connection` is one or more of: `someone_lived_there`, `someone_died_there`, `someone_was_born_there`, `artist_studio_or_workplace`, `business_or_organisation_based_there`, `event_took_place_there`, `building_described`, `designed_or_built_by_someone`, `appears_in_fiction`.

an address written as a range ("255-257 Pearl Street") keeps the range as its label.

## how it was made

1. english wikipedia's plain text dump of 2026-12-13 (19.4 million records).
2. a rough pattern keeps passages that name new york and hold something shaped like an address: 156,619 candidates.
3. each candidate is checked against the city's address points: the house number has to exist on that street in at least one borough, or sit next to one that does. 58,394 pass. the coordinates come from that same city file, nothing is geocoded. queens numbers ("34-56") are read as one house number.
4. a model (typesafe's jev) reads each of those with the text around it and answers yes/no and multiple choice questions: is this a new york city address, is it in a sentence or just in a list, is it a citation, does the text say what happened there, what the connection is, and one yes/no per borough, since the same street and number often exist in several ("350 Fifth Avenue" is in manhattan and in brooklyn). code turns the answers into keep or drop. a mention is kept only when one borough is clear and the city lists the address there. rows where the model's answers land in the middle are left out.

## know before using

- it has mistakes. 282 random rows outside manhattan were read against the article text: 2 were in the wrong place, both marked approximate. manhattan rows of this run have not been sampled the same way yet.
- an address is missed when no number near it exists today, or when the article never names new york.
- the connection is the model's reading of one sentence.

## credits

article titles and links: [wikipedia](https://en.wikipedia.org). addresses and coordinates: nyc open data, [AddressPoint](https://data.cityofnewyork.us/City-Government/AddressPoint/uf93-f8nk).
