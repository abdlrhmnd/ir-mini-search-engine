# MiniSearch - a search engine for 100 GeeksforGeeks pages

Information Retrieval course project. It crawls 100 pages, builds an inverted index,
represents every page as a TF-IDF vector, and ranks pages with Cosine similarity and BM25.

## Pipeline
1. Crawl 100 pages (`requests` + `BeautifulSoup`, BFS) -> `documents.json`
2. Preprocess: lowercase, tokenize, stemming (Snowball)
3. Inverted index: `term -> {doc_id: tf}` -> `inverted_index.json`
4. TF-IDF vectors: `w = (1 + log tf) x log(N / df)` -> `tf_idf.json`
5. Process the query with the same preprocessing
6. Similarity: Cosine and BM25 (bonus)
7. Rank by decreasing score
8. Show the top results: rank, score, title, URL, snippet
9. Evaluate on 10 queries: P@5, R@5, MAP, MRR
10. Optimize: compare 4 preprocessing settings and keep the best

## Files
| File | What it does |
|---|---|
| `crawler.ipynb` | Step 1: crawler |
| `inverted_index.ipynb` | Steps 2-4 + BM25: index, TF-IDF, BM25 |
| `search.ipynb` | Steps 5-10: search, evaluation, optimization, live search |
| `*.json` | Documents and the index files used by the search |

## How to run
1. `pip install nltk requests beautifulsoup4`
2. Open `search.ipynb` and run the cells from the top (the json files are included, so the crawler is optional).
3. For live search: in the last cell remove the `#` before `live_search()` and run it.

## Results (10 test queries)
| Method | P@5 | R@5 | MAP | MRR |
|---|---|---|---|---|
| Cosine | 0.540 | 0.842 | 0.741 | 0.883 |
| BM25 | 0.580 | 0.930 | 0.836 | 0.950 |

Best setting: no stop-word removal + stemming + BM25.

## Team
# 👑 Haxs 👑
# DIAB
# ELSHORBAGY
# TAHA
# AMRRR 
# MOHAMED
# RAFAAT
