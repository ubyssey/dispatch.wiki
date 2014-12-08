Subject to change!

Endpoint: `https://api.ubyssey.ca/`

#### GET articles/next
Parameters:
- `from` current article ID (required)
- `n` number of articles to return

Returns:
JSON array of the next `n` articles after `from`, as determined by the next-article algorithm.

#### GET search
Parameters:
- `q` search query (required)

Returns:
JSON object of search results, with keys for each type of result. Eg:

    {"article":  [...],
     "video":    [...],
     "blogpost": [...]}

