# Premier League fixtures scraper

Scrapes the English Premier League 2025/26 fixture list from yallashoot.soccer into a clean table: date, time, home team, away team. The exported Excel file is in the repo.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-HTML%20parsing-4B8BBE)
![pandas](https://img.shields.io/badge/pandas-DataFrame-150458?logo=pandas&logoColor=white)

## What it does

1. `requests.get` on the competition page for the 2025/26 Premier League season.
2. `BeautifulSoup(request.text, "lxml")` to parse it.
3. Finds every match card with `div.match-slim__inner-wrapper.d-sm-flex`.
4. Inside each card, pulls three fields: the date from `div.match-slim__date`, the kick-off time from the `span` inside it, and the home and away team names.
5. Builds a list of rows, turns it into a DataFrame, and writes `premier_league_tabel.xlsx`.
6. In Colab, `files.download` hands you the file immediately.

## Output

`premier_league_tabel.xlsx`: one row per fixture with date, time and the two teams. It is committed, so the result is checkable without running the notebook.

## Run it

```bash
git clone https://github.com/mostafa-3bdelaal/scrapping_yalla_shoot.git
cd scrapping_yalla_shoot
pip install requests beautifulsoup4 lxml pandas openpyxl jupyter
jupyter notebook scraping_yalla_shoot.ipynb
```

Outside Colab, drop the `google.colab` import and the `files.download` line; `to_excel` already wrote the file.

## Limitations

- **Selectors are tied to one site's markup.** The class names (`match-slim__inner-wrapper`, `match-slim__date`) change when the site redesigns, and the scraper then returns empty lists rather than an error. Check `len(matches)` before trusting the output.
- **One page, no pagination.** Only the fixtures rendered on that competition page are captured.
- **No retries, no delay, no user agent.** Fine for a single request, not for repeated runs against the same host.
- **No date parsing.** Dates stay as the site's text (`15/08/2025`); converting to `datetime` would make sorting and filtering possible.

## Author

Mostafa Ahmed, AI engineer.
