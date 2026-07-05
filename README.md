# Rooms Ballot Scraper

Scrapes available JCR rooms from the Magdalene Rooms Ballot site and lets you filter by room features.

## Files

- `models.py`   - The `Room` dataclass (one room's data + helper methods).
- `scraper.py`  - Authenticated requests + HTML parsing -> list[Room].
- `filters.py`  - Filtering, table printing, CSV export.
- `main.py`     - Entry point: scrape, filter, display, save.

Requires your own session cookies to run.
