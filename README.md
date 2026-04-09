# bible-data.js

Bible data in JSON format for multiple translations.

## Available translations

| File | Language | Translation |
|------|----------|-------------|
| `ar_svd.json` | Arabic | The Arabic Bible |
| `en_bbe.json` | English | Basic English |
| `en_kjv.json` | English | King James Version |
| `es_rvr.json` | Spanish | Reina Valera |
| `pt_aa.json` | Portuguese | Almeida Revisada Imprensa Bíblica |
| `pt_acf.json` | Portuguese | Almeida Corrigida e Revisada Fiel |
| `pt_nvi.json` | Portuguese | Nova Versão Internacional |

## Usage via CDN (jsDelivr)

```
https://cdn.jsdelivr.net/gh/VMedeiros/bible-data.js@main/{translation}.json
```

Example:
```
https://cdn.jsdelivr.net/gh/VMedeiros/bible-data.js@main/pt_nvi.json
```

## Data structure

Each JSON file is an array of books:

```json
[
  {
    "abbrev": "gn",
    "name": "Gênesis",
    "chapters": [
      ["No princípio, Deus criou os céus e a terra.", "..."],
      ["..."]
    ]
  }
]
```

- `abbrev`: book abbreviation
- `name`: full book name
- `chapters`: array of chapters, each chapter is an array of verse strings
