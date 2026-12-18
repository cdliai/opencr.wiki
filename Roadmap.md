# Contribution priorities · Geliştirme öncelikleri

These are proposed improvements. The linked issues track implementation and acceptance criteria.

## 1. Preserve physical pages and filter exports

**Önce sayfa sırasını ve güvenilir çıktı üretimini koruyun.** Bir belgenin ikinci sayfası okunamadığında üçüncü sayfa ikinci sayfanın yerine geçmemeli.

In a [text bundle export](https://github.com/cdliai/opencr/blob/faf41afa7823d252dd9e55813a8cb1dfac240349/ocr_pipeline/services/text_bundle_exporter.py#L39-L43) we tested three synthetic records for a document with three physical pages. The current splitter pads short inputs at the end.

| Source slots | Output by physical page | Interpretation |
| --- | --- | --- |
| `bir`, `iki`, `üç` | `bir`, `iki`, `üç` | All present |
| `bir`, empty, `üç` | `bir`, empty, `üç` | Empty slot preserved |
| `bir`, `üç` with the middle slot removed | `bir`, `üç`, empty | Text attributed to the wrong page |

This reproduces an incomplete input artifact. It does not establish that the normal OCR run produces such artifacts. If the number of slots differs from the page count, report the mismatch and keep the document out of clean exports until the source pages can be matched.

- Add a three-page regression fixture with a missing middle page. Assert the same physical IDs in OCR pairs, text bundles and Parquet. Distinguish an empty page from a missing result.
- [Detect model residue and repetition (#6)](https://github.com/cdliai/opencr/issues/6). Include legitimate multilingual examples. A change of script alone is insufficient evidence of an error.
- [Gate clean exports (#8)](https://github.com/cdliai/opencr/issues/8) and [isolate suspect pages (#9)](https://github.com/cdliai/opencr/issues/9). Keep originals recoverable. Report included and excluded counts by reason. Keep review data separate from training data.
- [Summarise quality by document (#11)](https://github.com/cdliai/opencr/issues/11). Show counts and links to affected pages before considering a single aggregate score.

## 2. Measure Turkish OCR on reviewed pages

**Karşılaştırma için bağımsız insan transkripsiyonu gerekir.** Otomatik OCR metnini kendisiyle karşılaştırmak doğruluk ölçümü sağlamaz.

[Benchmark work (#2)](https://github.com/cdliai/opencr/issues/2) needs a redistributable set of about 50 pages with reviewed transcripts, including columns, tables, diacritics and mixed scripts. Use the [same scoring policy](https://github.com/cdliai/opencr/wiki/Evaluation) across engines. Publish the fixture revision, page coverage, CER, WER, throughput, hardware and failure cases. Start with a small reviewed subset before expanding.

## 3. Reduce unnecessary inference

**Metin katmanı kullanılabiliyorsa model çağrısını azaltın.** [Embedded PDF text and EPUB (#7)](https://github.com/cdliai/opencr/issues/7) should record the extraction route per page or section. Compare embedded text against scans on mixed PDFs and fall back when the embedded layer is damaged.

## 4. Reproducible installation

[Release images (#3)](https://github.com/cdliai/opencr/issues/3) should pin the source revision and publish a tested startup recipe. Measure time to the first successful document on a clean machine.

[Contribution guide](https://github.com/cdliai/opencr/blob/main/CONTRIBUTING.md) · [OpenCR contributors](https://cdli.ai/en/open-source/contributors?project=opencr)
