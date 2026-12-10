# Comic Dialogue Analyzer

A compiler-inspired front-end pipeline and interactive dashboard for analyzing comic book scripts and dialogue datasets.

Standard NLP pipelines rely on Context-Free Grammar (CFG) parse trees, which routinely reject 60–75% of real comic book dialogue due to sentence fragments, shouting, onomatopoeia (`BOOM`, `AAARGH`), and OCR scan artifacts. This project replaces rigid syntax parsing with a deterministic lexical front-end, rule-based tone and sentence classification, vocative pattern matching, and a character prominence & interaction network engine.

---

## Key Capabilities

- **Speaker Split & Text Normalization (`src/cleaner.py`)** — Parses `SPEAKER: line` and `[SPEAKER]: line` prefixes, repairs hyphenated line-wraps (e.g., `SEC- TOR` → `SECTOR`), and normalizes erratic spacing.
- **Multi-Sentence Speech Bubble Splitter (`src/bubble_splitter.py`)** — Splits compound speech balloons (e.g., `"LOOK OUT, BRUCE! WHERE DID HE GO? HE WAS JUST HERE..."`) into individual clauses while preserving abbreviations (`DR.`, `MR.`, `LT.`) and attributing metrics back to the speaker.
- **Comic Lexical Analyzer & OCR Error Interceptor (`src/lexer.py`)** — Tokenizes dialogue into 9 comic-specific classes (`WORD`, `NUMBER`, `CONTRACTION`, `PUNCT`, `TERMINATOR`, `ELLIPSIS`, `INTERROBANG`, `SOUND_FX`, `UNKNOWN`). Stray OCR scan noise (`~`, `#`, `|`) is trapped as `UNKNOWN` tokens with exact line and character offsets instead of crashing the pipeline.
- **Symbol Table Manager (`src/symbol_table.py`)** — Tracks token frequencies, lexical classes, line spans, and proper-name candidates across the corpus.
- **Rule-Based Classifier & Tone Detector (`src/classifier.py`)** — Categorizes clauses into `statement`, `question`, `exclamation`, or `command` and detects tone cues (shouting, hesitation, surprise/incredulity, combat/pain) without parse trees.
- **Vocative Pattern Matcher & Mention Finder (`src/mention_finder.py`)** — Identifies direct addressing via leading/trailing comma boundaries (e.g., `"WHERE COULD HE BE, NATASHA?"`) and third-person narrative mentions.
- **Alias Resolution & Popularity Scoring (`src/character_popularity.py`, `src/alias_loader.py`)** — Maps secret identities and nicknames (e.g., `BRUCE`, `THE DARK KNIGHT` → `BATMAN`) using configurable JSON universe files (`data/aliases.json`, `data/aliases_manga.json`) and computes a weighted prominence score:

$$\text{Popularity}(C) = 1.0 \cdot S_C + 1.5 \cdot A_C + 0.8 \cdot M_C + 0.2 \cdot T_C$$

  where $S_C$ = lines spoken, $A_C$ = direct vocative addresses received, $M_C$ = third-party mentions, and $T_C$ = dramatic tone bonus.

- **Conversational Social Network (`src/network_analyzer.py`)** — Builds a directed interaction graph ($A \rightarrow B$ when $A$ addresses $B$) using NetworkX and computes Degree, In-Degree, Out-Degree, Betweenness Centrality, and PageRank, rendered interactively with Plotly.
- **Interactive Dashboard (`app.py`)** — Streamlit web interface with Dark/Light theme switching, a live single-line playground, corpus batch analysis, network visualization, and OCR error inspection.
- **Export Suite (`src/export_engine.py`)** — One-click exports to `.csv`, multi-sheet `.xlsx`, structured `.json`, and publication-ready LaTeX `booktabs` tables (`.tex`).

---

## Pipeline Architecture

```text
Dialogue Input (Speaker: Speech Bubble)
       │
       ▼
[1. Cleaner & Speaker Split] ──► (Speaker IDs)
       │
       ▼
[2. Bubble Splitter] ──► Clauses
       │
       ▼
[3. Comic Lexer] ◄──────────────► [4. Symbol Table]
       │                                 │
       ├──► OCR Noise Log (UNKNOWN)      │
       │                                 ▼
       ▼                         [6. Vocative & Mention Finder]
[5. Classifier & Tone]                   │
       │                                 ▼
       │                         [7. Alias Merging & Popularity]
       │                                 │
       └──────────────┬──────────────────┘
                      ▼
       [8. Network Graph & Centrality]
                      │
                      ▼
       [9. Dashboard & Export Suite]
```

---

## Quick Start

### 1. Launch the Web Dashboard
```bash
streamlit run app.py
```
Open `http://localhost:8501` in your browser. Use the sidebar to switch between **Dark/Light Mode**, run the **Live Speech Bubble Playground**, load benchmark corpora (such as the 6,335-line Cornell Superhero Dialogue subset), or upload your own `.txt`/`.csv` script.

### 2. Command-Line Interface (CLI)
Run batch analysis on a dialogue file and export all artifacts (`.csv`, `.xlsx`, `.json`, `.tex`):
```bash
python main.py --file data/sample_comic_dialogue.txt --export exports/
```

Analyze a single speech bubble directly in the terminal:
```bash
python main.py --sentence "BATMAN: LOOK OUT, BRUCE! WHERE DID HE GO? HE WAS JUST HERE..."
```

Use a custom character universe JSON:
```bash
python main.py --file data/sample_comic_dialogue.txt --aliases data/aliases_manga.json
```

### 3. Run Tests
```bash
python -m pytest
```

---

## Project Structure

```text
├── app.py                  # Streamlit dashboard (Dark/Light themes, charts, playground)
├── main.py                 # CLI entry point for batch and single-sentence analysis
├── cd_project.ipynb        # Interactive Google Colab notebook
├── data/
│   ├── aliases.json                    # DC & Marvel alias mappings
│   ├── aliases_manga.json              # Manga/Shonen alias mappings
│   ├── sample_comic_dialogue.txt       # 18-line benchmark with OCR noise test cases
│   ├── cornell_superhero_dialogue.txt  # 6,335-line superhero script corpus
│   └── ...
├── src/
│   ├── cleaner.py              # Speaker extraction & text normalization
│   ├── bubble_splitter.py      # Pre-lexer multi-sentence boundary splitter
│   ├── lexer.py                # 9-class comic tokenizer & OCR error logger
│   ├── symbol_table.py         # Token registry & proper-name tracking
│   ├── classifier.py           # Rule-based sentence & tone classifier
│   ├── mention_finder.py       # Vocative & third-person mention extractor
│   ├── character_popularity.py # Weighted prominence scoring & alias merging
│   ├── alias_loader.py         # Dynamic JSON alias loader
│   ├── network_analyzer.py     # NetworkX DiGraph centrality & Plotly figures
│   ├── export_engine.py        # CSV, Excel (.xlsx), JSON, and LaTeX exporters
│   └── reporter.py             # Batch statistics & report aggregation
└── tests/
    └── test_pipeline.py        # Unit & integration tests
```
