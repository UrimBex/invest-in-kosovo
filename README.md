# Invest in Kosovo Advisory — website

Static site served by GitHub Pages.

- `index.html` — tabs: Home, Economy & investment news, Services, Property checklist, Contact
- `checklist.html` — "10 checks before you buy property in Kosovo" (English / Albanian / German)
- `data/news.json` — news items, newest first. Updated automatically every weekday.

## News item format

```json
{
 "id": "topic-short-slug-YYYY-MM-DD",
 "date": "YYYY-MM-DD",
 "country": "Kosovo | Albania | North Macedonia | Region",
 "category": "Macro | Central bank | Investment climate | Trade | Banking & finance | Real estate | Energy | Policy & regulation | EU & region | Companies & deals",
 "headline": "own words, max 100 characters",
 "summary": "2 sentences, facts only",
 "why": "2 sentences: who it affects and what is uncertain",
 "sources": [{"name": "Central Bank of Kosovo", "url": "https://..."}],
 "linkedin": "pending | posted | skip"
}
```
