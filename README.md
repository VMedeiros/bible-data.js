# bible-data.js

Public Bible data in JSON format — 7 translations across 4 languages, with 66 books each. Ready to consume via CDN or direct download.

## Available Translations

| File          | Code     | Language   | Translation                         |
| ------------- | -------- | ---------- | ----------------------------------- |
| `ar_svd.json` | `ar_svd` | Arabic     | The Arabic Bible (Smith & Van Dyke) |
| `en_bbe.json` | `en_bbe` | English    | Bible in Basic English              |
| `en_kjv.json` | `en_kjv` | English    | King James Version                  |
| `es_rvr.json` | `es_rvr` | Spanish    | Reina Valera                        |
| `pt_aa.json`  | `pt_aa`  | Portuguese | Almeida Revisada Imprensa Bíblica   |
| `pt_acf.json` | `pt_acf` | Portuguese | Almeida Corrigida e Revisada Fiel   |
| `pt_nvi.json` | `pt_nvi` | Portuguese | Nova Versão Internacional           |

## Usage

### Via CDN (jsDelivr) — recommended

No installation needed. Fetch directly from your app:

```
https://cdn.jsdelivr.net/gh/VMedeiros/bible-data.js@main/{code}.json
```

**JavaScript / TypeScript example:**

```js
const translation = "pt_nvi";
const response = await fetch(
  `https://cdn.jsdelivr.net/gh/VMedeiros/bible-data.js@main/${translation}.json`,
);
const books = await response.json();

// Get Genesis
const genesis = books[0];
console.log(genesis.name); // "Gênesis"
console.log(genesis.abbrev); // "gn"

// Get Genesis 1:1
const verse = genesis.chapters[0][0];
console.log(verse); // "No princípio, Deus criou os céus e a terra."

// Get Psalm 23:1 (Psalms is book index 18)
const psalms = books[18];
const psalm23v1 = psalms.chapters[22][0];
```

### Via direct download

Download any JSON file from this repository and use it locally.

### With caching (recommended for apps)

```js
const cache = {};

async function loadBible(translation) {
  if (cache[translation]) return cache[translation];

  const res = await fetch(
    `https://cdn.jsdelivr.net/gh/VMedeiros/bible-data.js@main/${translation}.json`,
  );
  if (!res.ok) throw new Error(`Failed to load ${translation}`);

  const data = await res.json();
  cache[translation] = data;
  return data;
}
```

## Data Structure

Each JSON file is an array of 66 books (Old + New Testament):

```json
[
  {
    "abbrev": "gn",
    "name": "Gênesis",
    "chapters": [
      [
        "No princípio, Deus criou os céus e a terra.",
        "Era a terra sem forma..."
      ],
      ["Assim foram concluídos os céus e a terra...", "..."]
    ]
  }
]
```

### Schema

```
BibleBook[]
```

| Field      | Type         | Description                                                  |
| ---------- | ------------ | ------------------------------------------------------------ |
| `abbrev`   | `string`     | Book abbreviation (e.g. `gn`, `ex`, `mt`, `ap`)              |
| `name`     | `string`     | Full book name in the translation's language                 |
| `chapters` | `string[][]` | Array of chapters; each chapter is an array of verse strings |

### Indexing

All indices are **0-based**:

| To access | Use                                                   |
| --------- | ----------------------------------------------------- |
| Book      | `books[bookIndex]`                                    |
| Chapter   | `books[bookIndex].chapters[chapterIndex]`             |
| Verse     | `books[bookIndex].chapters[chapterIndex][verseIndex]` |

> **Note:** Chapter 1 is at index `0`, verse 1 is at index `0`.

### Book Abbreviations

<details>
<summary>Old Testament (39 books)</summary>

| Abbrev | Book                       |
| ------ | -------------------------- |
| `gn`   | Gênesis / Genesis          |
| `ex`   | Êxodo / Exodus             |
| `lv`   | Levítico / Leviticus       |
| `nm`   | Números / Numbers          |
| `dt`   | Deuteronômio / Deuteronomy |
| `js`   | Josué / Joshua             |
| `jz`   | Juízes / Judges            |
| `rt`   | Rute / Ruth                |
| `1sm`  | 1 Samuel                   |
| `2sm`  | 2 Samuel                   |
| `1rs`  | 1 Reis / 1 Kings           |
| `2rs`  | 2 Reis / 2 Kings           |
| `1cr`  | 1 Crônicas / 1 Chronicles  |
| `2cr`  | 2 Crônicas / 2 Chronicles  |
| `ed`   | Esdras / Ezra              |
| `ne`   | Neemias / Nehemiah         |
| `et`   | Ester / Esther             |
| `jó`   | Jó / Job                   |
| `sl`   | Salmos / Psalms            |
| `pv`   | Provérbios / Proverbs      |
| `ec`   | Eclesiastes / Ecclesiastes |
| `ct`   | Cânticos / Song of Solomon |
| `is`   | Isaías / Isaiah            |
| `jr`   | Jeremias / Jeremiah        |
| `lm`   | Lamentações / Lamentations |
| `ez`   | Ezequiel / Ezekiel         |
| `dn`   | Daniel                     |
| `os`   | Oséias / Hosea             |
| `jl`   | Joel                       |
| `am`   | Amós / Amos                |
| `ob`   | Obadias / Obadiah          |
| `jn`   | Jonas / Jonah              |
| `mq`   | Miquéias / Micah           |
| `na`   | Naum / Nahum               |
| `hc`   | Habacuque / Habakkuk       |
| `sf`   | Sofonias / Zephaniah       |
| `ag`   | Ageu / Haggai              |
| `zc`   | Zacarias / Zechariah       |
| `ml`   | Malaquias / Malachi        |

</details>

<details>
<summary>New Testament (27 books)</summary>

| Abbrev | Book                                |
| ------ | ----------------------------------- |
| `mt`   | Mateus / Matthew                    |
| `mc`   | Marcos / Mark                       |
| `lc`   | Lucas / Luke                        |
| `jo`   | João / John                         |
| `atos` | Atos / Acts                         |
| `rm`   | Romanos / Romans                    |
| `1co`  | 1 Coríntios / 1 Corinthians         |
| `2co`  | 2 Coríntios / 2 Corinthians         |
| `gl`   | Gálatas / Galatians                 |
| `ef`   | Efésios / Ephesians                 |
| `fp`   | Filipenses / Philippians            |
| `cl`   | Colossenses / Colossians            |
| `1ts`  | 1 Tessalonicenses / 1 Thessalonians |
| `2ts`  | 2 Tessalonicenses / 2 Thessalonians |
| `1tm`  | 1 Timóteo / 1 Timothy               |
| `2tm`  | 2 Timóteo / 2 Timothy               |
| `tt`   | Tito / Titus                        |
| `fm`   | Filemom / Philemon                  |
| `hb`   | Hebreus / Hebrews                   |
| `tg`   | Tiago / James                       |
| `1pe`  | 1 Pedro / 1 Peter                   |
| `2pe`  | 2 Pedro / 2 Peter                   |
| `1jo`  | 1 João / 1 John                     |
| `2jo`  | 2 João / 2 John                     |
| `3jo`  | 3 João / 3 John                     |
| `jd`   | Judas / Jude                        |
| `ap`   | Apocalipse / Revelation             |

</details>

## TypeScript Types

```ts
interface BibleBook {
  abbrev: string;
  name: string;
  chapters: string[][];
}

type BibleData = BibleBook[];
```

## CORS

All files are served via jsDelivr CDN with `Access-Control-Allow-Origin: *`, so they can be fetched from any domain without CORS issues.

## License

MIT
