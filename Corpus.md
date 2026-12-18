# Anadolu OCR Corpus · Inspect an export

[Dataset card](https://huggingface.co/datasets/fatihburakkaragoz/anadolu-ocr-corpus) · [Test split](https://huggingface.co/datasets/fatihburakkaragoz/anadolu-ocr-corpus/resolve/5e64a2cba5b5a1c1a191ca99e0e71fa6a678ca3d/data/pages/test.parquet) · [Türkçe rehber](https://github.com/cdliai/opencr/wiki/Turkce)

OpenCR 2.0.0 and DeepSeek-OCR-2 produced the published export `run-b9c8d02532ca`. The corpus contains 52 historical PDF files. Its page records include raw and cleaned strings, a document identity, physical page number and validation status.

| Split | Documents | Pages |
| --- | ---: | ---: |
| Train | 48 | 17,921 |
| Validation | 1 | 36 |
| Test | 3 | 940 |
| Total | 52 | 18,897 |

## Reproduce a page check

Download the linked test split as `test.parquet`. Install PyArrow with `python -m pip install pyarrow` in a virtual environment.

```python
from collections import Counter
import pyarrow.parquet as pq

table = pq.read_table("test.parquet", columns=[
    "page_id", "raw_text", "clean_text", "validation_status"
])
rows = table.to_pylist()
print(Counter(r["validation_status"] for r in rows))
page = next(r for r in rows if r["page_id"] == "d0a0cebdd533fb0c_page_0104")
assert "mille-\ntin" in page["raw_text"]
assert "milletin" in page["clean_text"]
assert page["validation_status"] == "warn"
```

The test split contains 641 warnings, 297 passes and 2 failures. Across **all** splits there are 10,680 passes, 8,177 warnings, 27 empty pages and 13 failures. These are automated checks. Measuring transcription accuracy requires independent reference text.

## Before using the export

- Confirm every page against a source document and preserve empty slots. Check that adjacent pages have not shifted after a failed extraction.
- Keep document splits together. OpenCR assigns a split using the PDF hash. Detect different scans or editions of the same work separately.
- Inspect a sample of passing pages as well as warnings. Check proper names, tables, line breaks, footnotes, reading order and script changes.
- The code uses Apache-2.0. The dataset card lists the data licence as “other”. Per-document licences are missing. Check underlying rights before reuse.
- When searching with [Durak](https://cdli.ai/en/open-source/durak), retain both the page ID and the exact text you indexed. Cleaning can move character offsets.

## Türkçe veri kontrolü

Test dosyasında 940 sayfa var. Yukarıdaki örnekte 104. sayfanın ham ve temiz metnini aynı kayıt üzerinden karşılaştırıyoruz. Bir sözcüğün doğru birleşmesi bütün sayfanın hatasız olduğunu göstermez. Sayfa durumlarını, kaynağın kullanım koşullarını ve eğitim/test ayrımını ayrıca denetleyin.
