# tools/

All scripts run with `python3` from the repository root. Dependencies: `pyyaml`, `jsonschema` (both preinstalled on the runner).

| Script | Purpose |
|---|---|
| `fulltext.py` | **Full text, the only basis for a record.** `locate <id>...` prints one JSON line per id (title, PMCID, OA flags, Unpaywall OA URLs). `get <id> [--url URL] [--accept]` tries PMC XML (Europe PMC, then NCBI efetch), then the **PMC website article page** (plain browser UA; reaches free-to-read and author-manuscript PMC articles outside the OA subset), then Unpaywall OA PDFs/pages, then the DOI landing page; saves plain text to `state/cache/fulltext/<stem>.txt` and prints `FULLTEXT_SOURCE` (the value for the record's `full_text_source`). `--url` also accepts PMC/Europe PMC article links. Text whose words do not match the expected title is refused (wrong-article guard). PMC answers bursts with reCAPTCHA: the tool backs off (30/90/180 s) and never solves it, so run one request every few seconds. PDFs via `pypdf` (`pip install --user pypdf`). Run with `python3 -I`. Blocked (2026-10-30): Elsevier/ScienceDirect (captcha), Wiley pdfdirect, AACR, OUP, ASCO, LWW, BMJ, Allen Press (403), Cambridge Core chapters, JCDR article pages (site shell). |
| `ledger.py` | SQLite ledger (connect timeout 60 s, so several agents can write concurrently) at `state/ledger.sqlite` of every source item (found / processed / needs_full_text / unreachable / skipped). `add`, `set`, `get`, `list`, `stats`, `search`. Never open the DB directly. `search` matches titles and notes only (not authors). |
| `fetch.py` | Structured-API fetcher. `discover-pubmed`, `discover-epmc` load hits into the ledger with a title-keyword priority. `abstract <pmid>...` prints verbatim PubMed metadata and abstract. `fulltext <pmid>` prints open-access full text (Europe PMC, falling back to NCBI PMC efetch) and caches XML in `state/cache/` (gitignored). `cites <pmid> --dir citing|refs` adds citing/cited PMIDs to the ledger. |
| `mkrecord.py` | Library: `write(**fields)` fills defaults (source_url, tier peer_reviewed, retrieved_on today, draft), orders keys as in the schema, validates, and writes `knowledge/records/<source_type>-<source_id>.yaml`. `full_text_source` is required. Use from a scratch script outside the repo. |
| `validate.py` | Schema validation plus project rules: file stem matches source, `conflicts_with` and `overlaps_with` targets exist and are reciprocal, `tumor_site` key present, PMC `full_text_source` matches `pmcid`, the record's ledger item is `processed`. Exit 1 on errors. |
| `check_meta.py` | Cross-checks every pmid record's DOI, year, and title against PubMed esummary. Run after writing records. |
| `openalex_discover.py` | OpenAlex discovery: `fetch '<search>' <out.jsonl> [filter]` pages /works and reconstructs abstracts verbatim from `abstract_inverted_index`; `compare <out.jsonl> .` lists items whose PMID/DOI is not in the ledger. Set `OPENALEX_MAILTO`. Run with `python3 -I`. |
| `cbio_grct_scan.py`, `cbio_grct_detail.py` | cBioPortal public API: `cbio_grct_scan.py <out.json>` scans all studies (with retries; prints failures) for samples labelled granulosa (OncoTree GRCT, cancer type text), then pull clinical data and mutations for one study. Output in `state/cache/cbio/`. GENIE instance needs login (HTTP 401). |
| `epmc_supplement_grep.py` | Fetch a congress-supplement full text from Europe PMC (fallback NCBI) and print each abstract-sized unit matching a regex (default JGCT terms), verbatim. If the supplement is not in the OA subset, uses the PMC website text and prints windows of `WINDOW` lines (default 25) around matches. For conference abstracts. |
| `build_index.py` | Regenerates `knowledge/INDEX.md` (with tumor site column; automatically splits into `knowledge/index/<study_type>.md` topic indexes once it would pass ~300 lines) and the ledger snapshot section of `sources/INDEX.md` (below the `<!-- LEDGER-SNAPSHOT -->` marker; text above it is hand-maintained). |

## Batch fetching

For many ids, loop over `fulltext.py get` in a background shell with a few seconds' sleep between calls and a `timeout 150` per call (some hosts hang), logging each result line; then count JGCT terms in the cached texts to rank what to read. Texts with 1-2 mentions can be screened by reading each mention in context before deciding to read in full.

## Typical run

```
python3 tools/ledger.py stats
python3 tools/ledger.py list --status found --limit 40
python3 -I tools/fulltext.py get pmid:<n>     # then read state/cache/fulltext/pmid-<n>.txt in full
# write the record via mkrecord.write in a scratch script
python3 tools/ledger.py set pmid:<n> --status processed --record pmid-<n>
python3 tools/validate.py && python3 tools/check_meta.py
python3 tools/build_index.py
```

## Lessons from 2026-12-02

- In a `while read id ...; do python3 tools/fulltext.py ...; done < list` loop, give the command `</dev/null`: otherwise it can swallow the rest of the list from stdin and the loop ends early without error.
- When Europe PMC is slow (30 s timeouts), skip `fulltext.py locate` and batch instead: PMIDs to PMCIDs/DOIs via `https://pmc.ncbi.nlm.nih.gov/tools/idconv/api/v1/articles/?ids=<up to 150>&format=json`, then Unpaywall per DOI (fast), then `fulltext.py get <id> --url <oa url>` only for the hits.
- PMC PDFs (`/articles/PMC<id>/pdf/...`) and the Europe PMC render backend now answer scripts with a proof-of-work page or 403; old scanned PMC articles stay unread. Not circumvented.
- Japanese: search J-STAGE and CiNii OpenSearch with Japanese terms (若年型顆粒膜細胞腫, 若年性顆粒膜細胞腫), not only English. CiNii items link to WEKO3 repositories (`/record/<id>/files/<file>.pdf`) and to NDL Digital, whose item API (`https://dl.ndl.go.jp/api/item/search/info:ndljp/pid/<pid>`) gives the abstract (field `0041Dtct`) while the PDF needs a viewer token. Old J-STAGE meeting-abstract PDFs have spaced OCR text; remove spaces between CJK characters before reading, and read the page image (Read tool on the PDF) when the text layer is garbled.
- Russian: CyberLeninka answers `POST https://cyberleninka.ru/api/search` (JSON) and its article pages hold the full text; strip the advertising scripts before counting mentions.

## Known limitations / ideas

- `fetch.py` priority scoring is keyword-based and noisy; consider using PubMed publication types and MeSH.
- `ledger.py search` cannot search by author; add an `authors` column when next touching discovery.
- Conference abstracts: `epmc_supplement_grep.py` plus OpenAlex; ESPE abstracts are on abstracts.eurospe.org. Non-US trial registries (EU CTR/CTIS, ISRCTN, JRCT, ChiCTR) were probed by curl on 2026-10-30 but there is no fetcher yet.
