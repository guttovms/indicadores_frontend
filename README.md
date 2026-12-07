# Economic Indicators — web client

Vanilla JavaScript client for the [Economic Indicators API](https://github.com/guttovms/indicadores_api): list, create, edit and delete indicators, and see Brazil's current Selic rate fetched from the Central Bank's public API.

![Screenshot](docs/screenshot.png)

## Stack

- **HTML**, **CSS** and **JavaScript** with the Fetch API, no framework or build step
- Backend: [indicadores_api](https://github.com/guttovms/indicadores_api) (Django REST Framework)
- External data: [Banco Central do Brasil — Selic series](https://api.bcb.gov.br/dados/serie/bcdata.sgs.1178/dados?formato=json)

## Running locally

```bash
python -m http.server 5500     # http://localhost:5500/index.html
```

`script.js` points `API_URL` at the deployed API on Render. To use a local backend, change it to `http://127.0.0.1:8000/api/indicadores/`.

## Files

```
index.html   layout: Selic card, indicators table, create/edit form
script.js    API calls (CRUD) and Selic lookup
style.css    styles
```
