---
noteID: ce93311e-a864-411f-9b9c-7d55ae43dee7
---
#postgres #youtube



## tasks 

- [x] fastify setup
- [x] scrap data (puppetter)
- [x] docker postgres setup
- [x] drizzle setup
- [ ] csv reader
- [x] different data types
	- [x] number (float) -> anime rating
	- [x] array -> genre
	- [x] string
		- [x] name
		- [x] description
	- [x] range
		- [x] air date
- [ ] without indexing and with indexing
	- [ ] search with rating over 8
	- [ ] search from specific genre
	- [ ] search anime by name
	- [ ] full text search in description
	- [ ] search where air date > 2024
- [ ] pagination
	- [ ] offset based pagination
	- [ ] cursor based pagination
- [ ] elastic search for better full text search
- [ ] CDC to capture the data
- [ ] vector DB
- [ ] 


## Tables and columns
movie
- name
- description
- genre
- type :  movie , tv series, ova
- aired_date
- rating
- image_url
- metadata
	- type : anime, movie, tvseries
	- poster_path : (for tmdb)
	- vote_count
	- studios
	- producers
	- episodes
	- id : tmdb_id/hianime_id
- 