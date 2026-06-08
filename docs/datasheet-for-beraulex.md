# Datasheet for BerauLex

Version: v0.1.0-alpha  
Dataset name: BerauLex  
Full title: BerauLex: A Multi-Source Lexical Dataset and Initial Corpus for Digital Documentation of the Berau Language  
Language: Berau / Barrau / Banua’  
Reference language: Indonesian  
Dataset status: Work in progress  
Last updated: 2026-06-08

---

## 1. Motivation

### 1.1 Why was this dataset created?

BerauLex was created to support the digital documentation of the Berau language, a regional language of East Kalimantan, Indonesia. From a computational perspective, Berau remains under-resourced because structured digital language resources are limited.

The dataset is intended to provide an initial foundation for:

- lexical documentation;
- Berau–Indonesian lexical lookup;
- spelling variant analysis;
- documentation of informal and spoken usage;
- code-mixing analysis;
- future low-resource NLP research;
- educational and cultural preservation initiatives.

### 1.2 What gap does this dataset address?

Existing Berau/Barrau language resources are mostly available as printed or PDF dictionaries and scattered public digital content. These materials are not yet organized as a structured dataset with metadata, validation status, and reusable export formats.

BerauLex addresses this gap by developing a curated lexical dataset and initial corpus from multiple source types.

### 1.3 Who created the dataset?

The dataset is being prepared by the BerauLex research team led by Novianto Rahmadi, with planned involvement from Berau native speakers, local contributors, and language curators.

---

## 2. Composition

### 2.1 What does each dataset entry represent?

Each entry represents a Berau language element, such as:

- word;
- phrase;
- sentence;
- utterance;
- social media excerpt;
- article/news excerpt;
- spelling variant;
- contextual usage example.

### 2.2 What fields are included?

Planned core fields include:

| Field | Description |
|---|---|
| `id` | Unique entry identifier |
| `entry_type` | Type of entry: word, phrase, sentence, utterance, comment, article_excerpt |
| `berau_text` | Original Berau form as found in the source |
| `normalized_form` | Normalized form for search and alignment |
| `indonesian_equivalent` | Indonesian equivalent or translation |
| `spelling_variant` | Alternative spelling or orthographic variant |
| `source_type` | Source category: dictionary, video, social_media, article |
| `source_title` | Source title or short source description |
| `source_detail` | Page number, timestamp, platform, or contextual source detail |
| `context_note` | Usage context or curator note |
| `curation_status` | Curation status: raw, review, discussion, validated, rejected |
| `validator_note` | Note from native speaker or curator |
| `license_note` | Licensing or reuse limitation note |
| `created_at` | Entry creation timestamp |
| `updated_at` | Entry update timestamp |

### 2.3 What are the planned data splits or subsets?

BerauLex may be released in the following subsets:

| Subset | Description |
|---|---|
| `lexicon` | Words and phrases with Indonesian equivalents |
| `corpus` | Sentences, utterances, comments, and excerpts |
| `sources` | Source registry and metadata |
| `variants` | Spelling variants and normalization mappings |
| `samples` | Small public samples for schema demonstration |

### 2.4 Does the dataset contain personal data?

The public dataset is not intended to contain personal data.

For social media data:

- usernames are not included;
- profile links are not included;
- profile photos are not included;
- raw comments are not redistributed in full;
- only linguistically relevant excerpts may be retained after curation.

---

## 3. Data Sources

### 3.1 What are the source categories?

BerauLex uses a multi-source strategy:

| Source Type | Role |
|---|---|
| Dictionary | Seed lexical resource |
| YouTube video | Spoken language and conversational usage |
| Social media comment | Informal usage, code-mixing, spelling variants |
| News/article | Semi-formal usage and cultural context |

### 3.2 What are the primary lexical references?

Primary lexical references include:

1. *Kamus Bahasa Berau Banua’ Kalimantan Timur: Indonesia–Berau, Berau–Indonesia*.
2. *Kamus Bahasa Barrau* by Muhammad Basyara.

These works are treated as source references. Full copyrighted materials are not redistributed in this repository unless permission is obtained.

### 3.3 Are raw sources included?

No. Raw copyrighted materials, full PDFs, raw social media comments, full articles, and raw video/audio files are not included in the public dataset release unless explicit permission is obtained.

---

## 4. Collection Process

### 4.1 How is the data collected?

The collection process consists of:

1. identifying relevant sources;
2. registering source metadata;
3. extracting dictionary entries or transcribing selected spoken excerpts;
4. selecting Berau language elements;
5. anonymizing sensitive or personal information;
6. normalizing spelling while preserving original forms;
7. detecting duplicates;
8. annotating metadata;
9. validating entries with native speakers;
10. exporting validated data.

### 4.2 Is collection automated?

The dataset may use scripts for extraction, formatting, duplicate detection, and validation checks. However, linguistic selection, interpretation, normalization, and validation are designed to involve manual curation and native-speaker review.

### 4.3 What is the curation workflow?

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

---

## 5. Preprocessing and Curation

### 5.1 What preprocessing is performed?

Preprocessing may include:

- PDF text extraction;
- entry segmentation;
- manual transcription;
- text cleaning;
- spelling normalization;
- variant mapping;
- duplicate detection;
- metadata completion;
- anonymization of social media data;
- validation status assignment.

### 5.2 How are spelling variants handled?

BerauLex preserves the original form in `berau_text` while storing the normalized form in `normalized_form`. Alternative forms are recorded in `spelling_variant`.

This conservative approach is used to avoid erasing linguistically meaningful variation.

### 5.3 How are duplicates handled?

Duplicates are identified through a combination of:

- exact matching;
- normalized-form matching;
- Indonesian-equivalent matching;
- manual curator review.

Entries are not automatically merged when they have different meanings, contexts, or source functions.

---

## 6. Validation

### 6.1 Who validates the dataset?

The dataset is intended to be validated by Berau native speakers or qualified curators with knowledge of Berau language usage.

### 6.2 What validation statuses are used?

| Status | Meaning |
|---|---|
| `raw` | Newly collected and not yet reviewed |
| `review` | Needs curator review |
| `discussion` | Requires further discussion with native speakers |
| `validated` | Approved by a native speaker or qualified curator |
| `rejected` | Not suitable for inclusion |

### 6.3 Are all entries validated?

Only entries marked as `validated` should be included in the main public release. Entries with other statuses may remain in internal working data or be released only as clearly marked provisional data.

---

## 7. Uses

### 7.1 Intended uses

BerauLex is intended for:

- digital documentation of the Berau language;
- lexical lookup;
- dictionary development;
- spelling variant analysis;
- linguistic analysis;
- educational resources;
- low-resource NLP research;
- retrieval-based applications;
- future corpus expansion.

### 7.2 Out-of-scope uses

BerauLex is not intended for:

- commercial redistribution of copyrighted source materials;
- identity profiling from social media;
- harmful or culturally inappropriate text generation;
- claims of full representation of all Berau language varieties;
- training large-scale models without additional licensing and validation review;
- replacing native-speaker or local cultural expertise.

---

## 8. Distribution

### 8.1 How will the dataset be distributed?

Planned release formats include:

- CSV;
- JSON;
- JSONL;
- source registry files;
- dataset documentation;
- checksums for release integrity.

### 8.2 What data is excluded from distribution?

The public release excludes:

- full copyrighted dictionaries;
- full raw comments;
- full articles;
- raw video/audio files;
- personal identifiers;
- entries that fail validation or ethical review.

### 8.3 What license applies?

Until source permissions and redistribution conditions are clarified, BerauLex data is released under:

**Restricted Research Use / License TBD**

See `LICENSE-DATA.md`.

---

## 9. Maintenance

### 9.1 Who maintains the dataset?

The dataset is maintained by the BerauLex research team.

### 9.2 How will updates be released?

Updates will be versioned using semantic-style release tags, for example:

- `v0.1.0-alpha`
- `v0.1.0`
- `v0.2.0`

Each release should include:

- dataset files;
- changelog or release notes;
- source registry updates;
- checksums;
- updated datasheet if relevant.

### 9.3 How can errors be reported?

Errors can be reported through GitHub Issues or by contacting the project maintainer. Reports may include:

- incorrect meaning;
- spelling variant;
- duplicate entry;
- missing source metadata;
- inappropriate or sensitive content;
- licensing concern.

---

## 10. Limitations

BerauLex is an initial dataset and should not be treated as a complete representation of the Berau language.

Known limitations include:

- limited source coverage;
- limited number of native-speaker validators in early versions;
- possible spelling variation across communities and sources;
- incomplete representation of spoken varieties;
- licensing restrictions for some source materials;
- limited public release of raw data due to ethical and copyright considerations.

---

## 11. Citation

Users should cite the BerauLex paper, repository, dataset version, and primary lexical sources where applicable. Citation metadata is provided in `CITATION.cff`.

---

## 12. Contact

Maintainer: Novianto Rahmadi  
Repository: <https://github.com/novay/beraulex>  
Status: Under development
