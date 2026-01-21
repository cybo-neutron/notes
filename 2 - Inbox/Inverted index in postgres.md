---
noteID: ea5cda38-e0ec-4518-a9f1-3b8f456cbd38
---
#sql #backend #postgres
### References
- https://www.cockroachlabs.com/docs/stable/trigram-indexes
- https://pganalyze.com/blog/gin-index
- 

`trigram index` is a type of inverted index created on `STRING` column.

### How do trigrams work?
- **trigram** of a word will be the combination of and 3 continuous letters of the word
	- eg. `word` -> `wor`,`ord` , `  w`,` wo`,`rd `
- 


#### Difference b/w `pg_trgm` and `tsvector`
**pg_trgm**
- Evaluate similarity b/w strings
- suitable for 
	- FUZZY matching ( LIKE, ILIKE )
	- Search suggestions OR autocomplete functionality
- Typically uses a **GIN** or **GiST** index with trigrams
- `pg_trgm` splits text into **overlapping trigrams** (sets of 3 characters).
	- `"hello"` -> `{"  h", " he", "hel", "ell", "llo", "lo "}`
- **Note** : trigram matching only works if the search term has atleast 3 characters
- 


```sql
------- show trgm
SELECT show_trgm('word');
-- {"  w"," wo",ord,"rd ",wor}


--------- Get similarity 
SELECT similarity('weird', 'word');


```


```sql
 ---------- creating index --------
CREATE INDEX idx_trgm ON table_name USING gin (column_name gin_trgm_ops);

--- ADJUSTING THRESHOLD
SHOW pg_trgm.similarity_threshold;

SET pg_trgm.similarity_threshold = 0.1;



------ supported queries ---------
----- Substring search
SELECT * FROM table_name WHERE column_name ILIKE '%search%';

--- Similarity search
SELECT * FROM table_name WHERE column_name % 'search';

---- Ranked similarity
SELECT column_name, similarity(column_name, 'search') AS sim
FROM table_name
ORDER BY sim DESC;

```


**tsvector**
- Converts text into a format optimized for **full-text search**.
- Suitable for 
	- **Full-text search** with relevance ranking.
	- Searching documents, articles, or large text fields with query terms.
- Requires a **GIN** or **GiST** index on the output of to_tsvector.
- Tokenizes text into **lexemes** (normalized forms of words) based on linguistic rules.
- Removes stop words (e.g., “and”, “the”) and processes text according to the specified language.
	- example : "The quick brown fox jumps over the lazy dog"
		- ` 'brown':3 'dog':9 'fox':4 'jump':5 'lazi':8 'quick':2 `

```sql
-- createing index
CREATE INDEX idx_tsvector ON table_name USING gin (to_tsvector('english', column_name));


-- Full-text search
SELECT * FROM table_name
WHERE to_tsvector('english', column_name) @@ to_tsquery('search & term');


-- Ranking results
SELECT column_name, ts_rank(to_tsvector('english', column_name), to_tsquery('search'))
FROM table_name
ORDER BY ts_rank DESC;

--- tsvector query
select * from users where 
to_tsvector(firstname || ' ' || lastname) @@ ts_query('John doe')
--- firstname + lastname is converted to tsvector on the fly which makes this query slow

--- this creates tsvector index 
create index tsvector_firstname_lastname on users using gin (
    to_tsvector(
        'english',
        lower(coalesce("firstName", '')) || ' ' || lower(coalesce("lastName", ''))
    )
);

-- when querying firstname + lastname column it converts firstname + lastname to tsvector on the fly and then searches the index
-- converting to tsvector on the fly is a bottlenect here
select * from users where 
to_tsvector(firstname || ' ' || lastname) @@ ts_query('John doe')

--- store tsvector form in the table itself so that we don't need to vectorize on the fly
alter table users
add column tsvector_firstname_lastname tsvector generated always as (
    to_tsvector(
        'english',
        lower(coalesce("firstName", '')) || ' ' || lower(coalesce("lastName", ''))
    )
) stored;


-- however doing this only does not optimise the solution
-- we need to add index to the newly created column itself
create index idx_tsvector_firstname_lastname on users using gin (
    tsvector_firstname_lastname
);

--- now instead of querying by vectorizing on the fly
--- we query the newly created columm itself
select *
from users
where
    tsvector_firstname_lastname @@ to_tsquery('english', 'john');


-- adding weight to the column
-- priority -> firstname : 1 | lastname : 2
alter table users
add column tsvector_firstname_lastname_weighted tsvector generated always as (
    setweight(to_tsvector('english'::regconfig, coalesce("firstName",'')),'A') ||
    setweight(to_tsvector('english'::regconfig, coalesce("lastName",'')),'B')
) stored;

-- add index on the weighted tsvector column
CREATE INDEX idx_tsvector_firstname_lastname_weighted ON users USING gin (tsvector_firstname_lastname_weighted);

```

**Uses of tsvector based indexing**
✅ for full text search (eg. name -> Mathew, John)
✅ for prefix search (eg. searchterm : mat )
❌ not good for partial substring search 
    - eg. "thew" in "Mathews"
    - better alternative -> use `GIN` indexing with `ILIKE`
❌ not good for fuzzy matching
    - eg. search "jhon" -> returns "john"
    - better alternative -> use `GIN` indexing with `similarity`/`%`


![[Pasted image 20241219153429.png]]


**NOTE** : In GIN index  BItmap index scan and bitmap heap scan are used to find the rows that matches the given condition.


`insert random names into table`
```sql

insert  into <table_name>
SELECT
  (
    chr(floor(65 + random() * 26)::INT) || -- First letter
    chr(floor(65 + random() * 26)::INT) || -- Second letter
    chr(floor(97 + random() * 26)::INT) || -- Third letter
    chr(floor(97 + random() * 26)::INT) || 
    chr(floor(97 + random() * 26)::INT) ||
    chr(floor(97 + random() * 26)::INT) 
  ) AS random_name,
  generate_series 
FROM generate_series(1, 100000);


```