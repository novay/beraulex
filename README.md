# BerauLex: Developing a Multi-Source Lexical Dataset and Initial Corpus for Digital Documentation of the Berau Language

BerauLex is an ongoing dataset project for the digital documentation of the Berau language, a regional language of East Kalimantan, Indonesia. The project aims to develop a curated lexical dataset and an initial corpus from multiple sources, including Berau/Barrau dictionaries, manually transcribed YouTube videos, relevant social media comments, and local news or articles containing Berau language elements.

This repository is prepared as a companion repository for the BerauLex research paper and is intended to support transparency, reproducibility, dataset documentation, and future development of NLP resources for the Berau language.

---

## Project Status

**Status:** Work in Progress

**Current version:** v0.1.0-alpha

**Target output:** Curated lexical dataset and initial corpus

**Main language:** Berau / Barrau / Banua’

**Reference language:** Indonesian

**Research focus:** Low-resource language documentation, lexical dataset construction, native-speaker curation, and regional language NLP.

The dataset is still under active collection and curation. The first public release will include only data that has passed the curation, metadata, validation, and ethical review process.

---

## Motivation

Many regional languages in Indonesia remain underrepresented in digital language resources. The Berau language has important historical, cultural, and local identity value, but it is still limited from a computational perspective. Existing lexical resources are mostly available in dictionary or printed/PDF formats, while natural language use in videos, social media, and local articles remains scattered and unstructured.

BerauLex is designed to bridge this gap by transforming lexical and contextual language materials into a structured dataset that can support:

* digital language documentation;
* Berau–Indonesian lexical lookup;
* spelling variant analysis;
* code-mixing analysis;
* dictionary-based retrieval;
* language learning applications;
* future NLP research for the Berau language.

---

## Data Sources

BerauLex uses a multi-source data collection strategy. The main source categories are:

| Source Type          | Description                                                 | Role in Dataset                                   |
| -------------------- | ----------------------------------------------------------- | ------------------------------------------------- |
| Dictionary           | Berau/Barrau dictionaries and lexical references            | Seed lexical resource                             |
| YouTube Video        | Manually selected and transcribed Berau-language videos     | Spoken language and conversational corpus         |
| Social Media Comment | Relevant public comments containing Berau language elements | Informal language, spelling variants, code-mixing |
| News / Article       | Local news or articles containing Berau language elements   | Semi-formal context and cultural usage            |

Primary lexical references include:

1. *Kamus Bahasa Berau Banua’ Kalimantan Timur: Indonesia–Berau, Berau–Indonesia*.
2. *Kamus Bahasa Barrau* by Muhammad Basyara.

Raw copyrighted materials, full PDFs, full comments, and full article contents are not redistributed in this repository unless explicit permission is obtained. Public releases will contain curated entries, metadata, limited excerpts where appropriate, and derived linguistic annotations.

---

## Repository Structure

```text
beraulex/
├── data/                  # Dataset samples, processed data, and releases
├── docs/                  # Dataset documentation, datasheets, guidelines
├── schemas/               # JSON schema and field definitions
├── scripts/               # Extraction, normalization, validation, export scripts
├── notebooks/             # Exploratory analysis and dataset statistics
├── paper/                 # Paper draft, figures, and references
├── assets/                # Figures, screenshots, diagrams
└── apps/                  # Optional curation web app placeholder
```

---

## Dataset Pipeline

```mermaid
flowchart TB
    A[Sumber data multi-platform]
    B[Ekstraksi / transkripsi]
    C[Seleksi unsur Bahasa Berau]
    D[Normalisasi dan deduplikasi]
    E[Anotasi metadata]
    F[Validasi penutur asli]
    G[Sistem kurasi web]
    H[Dataset BerauLex]

    A --> B --> C --> D --> E --> F --> G --> H
```

The pipeline consists of:

1. source identification and registration;
2. data extraction or manual transcription;
3. selection of Berau language elements;
4. spelling normalization and variant tracking;
5. duplicate detection and manual review;
6. metadata annotation;
7. native-speaker validation;
8. dataset export to CSV, JSON, and JSONL.

---

## Dataset Format

Each BerauLex entry is designed to contain both linguistic content and curation metadata.

| Field                   | Description                                                             |
| ----------------------- | ----------------------------------------------------------------------- |
| `id`                    | Unique entry identifier                                                 |
| `entry_type`            | Entry type: word, phrase, sentence, utterance, comment, article_excerpt |
| `berau_text`            | Original Berau form as found in the source                              |
| `normalized_form`       | Normalized form used for search and alignment                           |
| `indonesian_equivalent` | Indonesian equivalent or translation                                    |
| `spelling_variant`      | Alternative spelling or orthographic variant                            |
| `source_type`           | Source category: dictionary, video, social_media, article               |
| `source_title`          | Source title or short source description                                |
| `source_detail`         | Page number, timestamp, platform, or contextual source detail           |
| `context_note`          | Usage context or curator note                                           |
| `curation_status`       | Curation status: raw, review, discussion, validated, rejected           |
| `validator_note`        | Note from native speaker or curator                                     |
| `license_note`          | Licensing or reuse limitation note                                      |
| `created_at`            | Entry creation timestamp                                                |
| `updated_at`            | Entry update timestamp                                                  |

Example JSONL entry:

```json
{
  "id": "BLX-000001",
  "entry_type": "word",
  "berau_text": "sanggam",
  "normalized_form": "sanggam",
  "indonesian_equivalent": "bagus; cantik; cakep",
  "spelling_variant": [],
  "source_type": "dictionary",
  "source_title": "Kamus Bahasa Berau Banua’ Kalimantan Timur",
  "source_detail": "dictionary entry",
  "context_note": "Used as an adjective for good-looking, beautiful, or good.",
  "curation_status": "validated",
  "validator_note": "",
  "license_note": "Derived lexical entry for research documentation.",
  "created_at": "2026-01-01T00:00:00Z",
  "updated_at": "2026-01-01T00:00:00Z"
}
```

---

## Data Release Policy

This repository distinguishes between internal raw data, curated working data, and public release data.

| Data Type                    | Public Availability | Notes                                            |
| ---------------------------- | ------------------- | ------------------------------------------------ |
| Raw PDF dictionaries         | Not included        | Copyrighted sources are not redistributed        |
| Raw social media comments    | Not included        | User identity and raw comments are not published |
| Raw video/audio files        | Not included        | Only curated transcript excerpts may be included |
| Curated lexical entries      | Planned             | Released after validation and licensing review   |
| Metadata and source register | Planned             | Released with source traceability                |
| Sample data                  | Included            | For schema demonstration only                    |
| Full validated dataset       | Planned             | Released after curation and ethical review       |

---

## Curation Status

Each entry is assigned one of the following statuses:

| Status       | Meaning                                          |
| ------------ | ------------------------------------------------ |
| `raw`        | Newly collected and not yet reviewed             |
| `review`     | Needs curator review                             |
| `discussion` | Requires further discussion with native speakers |
| `validated`  | Approved by native speaker or qualified curator  |
| `rejected`   | Not suitable for inclusion                       |

Only entries with `validated` status are included in the main public dataset release.

---

## Ethical Considerations

BerauLex follows these ethical principles:

1. The dataset prioritizes language documentation, not user profiling.
2. Social media usernames, profile links, photos, and personal identifiers are not included.
3. Raw comments are not redistributed as-is.
4. YouTube videos and article contents are not copied in full.
5. Copyrighted materials are treated as source references and are not redistributed without permission.
6. Native-speaker validation is used to reduce linguistic and cultural misinterpretation.
7. Dataset limitations are documented clearly in the data card and datasheet.

---

## Usage

After the first release, the dataset can be loaded using Python:

```python
import pandas as pd

lexicon = pd.read_csv("data/releases/v0.1.0/beraulex_lexicon_v0.1.0.csv")
print lexicon.head()
```

For JSONL corpus data:

```python
import json

with open("data/releases/v0.1.0/beraulex_corpus_v0.1.0.jsonl", "r", encoding="utf-8") as f:
    rows = [json.loads(line) for line in f]

print(rows[0])
```

---

## Intended Uses

BerauLex is intended for:

* digital documentation of the Berau language;
* lexical lookup and dictionary development;
* spelling variant documentation;
* linguistic analysis;
* educational resources;
* low-resource NLP research;
* preliminary retrieval-based applications.

---

## Out-of-Scope Uses

BerauLex is not intended for:

* commercial redistribution of copyrighted source materials;
* automated profiling of individuals from social media;
* claims of complete representation of all Berau language varieties;
* training large-scale language models without additional validation and licensing review;
* replacing native-speaker or cultural expert judgment.

---

## Citation

If you use BerauLex in academic work, please cite the accompanying paper:

```bibtex
@article{beraulex2026,
  title   = {BerauLex: Pengembangan Dataset Leksikal dan Korpus Awal Multi-Sumber untuk Dokumentasi Digital Bahasa Berau},
  author  = {Rahmadi, Novianto and Contributors},
  journal = {To be announced},
  year    = {2026},
  note    = {Dataset and paper under development}
}
```

Primary lexical references:

```bibtex
@book{ithur2022kamus,
  title     = {Kamus Bahasa Berau Banua' Kalimantan Timur: Indonesia--Berau, Berau--Indonesia},
  author    = {Ithur, Saprudin and Rezkyana, Eriska and Saprudin, Nornaningsih S.},
  publisher = {Pustaka Pelajar},
  year      = {2022},
  address   = {Yogyakarta},
  isbn      = {978-623-236-302-1}
}

@book{basyara2023kamus,
  title     = {Kamus Bahasa Barrau},
  author    = {Basyara, Muhammad},
  publisher = {Deepublish},
  year      = {2023},
  address   = {Yogyakarta},
  isbn      = {978-623-02-6158-9},
  note      = {In collaboration with Dinas Perpustakaan dan Kearsipan Kabupaten Berau}
}
```

---

## License

The source code in this repository is released under the license specified in `LICENSE`.

The dataset license is specified separately in `LICENSE-DATA.md`. Because several source materials are copyrighted, the dataset release is subject to source permission, ethical review, and licensing constraints.

Do not assume that all raw or derived data can be freely redistributed.

---

## Contributing

Contributions are welcome, especially from Berau native speakers, local cultural practitioners, linguists, and NLP researchers.

Possible contributions include:

* suggesting new Berau words or phrases;
* validating existing entries;
* providing usage examples;
* reporting spelling variants;
* identifying source errors;
* improving documentation;
* contributing scripts for normalization and validation.

Please read `CONTRIBUTING.md` before submitting a contribution.

---

## Acknowledgments

This project acknowledges the authors and contributors of existing Berau/Barrau dictionaries, local cultural practitioners, native speakers, and community members who support the documentation and preservation of the Berau language.

BerauLex is developed as an initial step toward sustainable digital documentation and future NLP research for the Berau language.
