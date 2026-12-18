# Evaluating Turkish OCR · Türkçe OCR ölçümü

## Official Gazette sample

[Reproduce the comparison](https://github.com/cdliai/opencr/blob/main/benchmarks/RESULTS.md) on 25 older and 25 newer Turkish Official Gazette pages. TurkishOCR-Bench authors describe their transcripts as human-verified. We compared archived predictions after NFC normalization, including punctuation and layout characters. The sample measures transcription distance. It cannot establish production speed or end-to-end OpenCR accuracy.

| Saved predictions | CER | WER |
| --- | ---: | ---: |
| DeepSeek-OCR-2 | 13.28% | 20.38% |
| PaddleOCR-VL-1.6 | 9.18% | 13.32% |
| MoganOCR-TR | 2.09% | 3.71% |

The benchmark authors also developed MoganOCR-TR. Do not use the evaluation pages for training.

**Türkçe ölçüm.** Elli sayfada üç modelin daha önce yayımlanmış çıktılarını karşılaştırdık. Satır sonları ve biçimlendirme karakterleri de hata oranlarını etkiler. Bu çalışmada yeni model çıkarımı yapılmadı.


[Scorer contribution by @Sinkleberg](https://github.com/cdliai/opencr/pull/14) · [Benchmark scope](https://github.com/cdliai/opencr/issues/2)

A page passing automatic validation can still contain a transcription error. Compare each OCR hypothesis to a human-reviewed transcript of the **same physical page**. Use a stable document identifier in both files. Keep the original page numbers even if the printed book starts on another page.

## Run the synthetic controls

Run these commands in a new directory. They use the [merged scorer](https://github.com/cdliai/opencr/tree/faf41afa7823d252dd9e55813a8cb1dfac240349/benchmarks) and its bundled controls. The scoring script uses the Python 3.11+ standard library and requires no model or GPU.

```sh
git clone https://github.com/cdliai/opencr.git
cd opencr
git checkout --detach faf41afa7823d252dd9e55813a8cb1dfac240349
gold=benchmarks/fixtures/synthetic-gold.jsonl
ocr=benchmarks/fixtures/synthetic-hypotheses.jsonl
python3 benchmarks/run.py "$gold" "$ocr"
python3 benchmarks/run.py "$gold" "$ocr" --normalization raw
```

The control files contain seven reference pages and six predictions. Page 4 is missing. The hypotheses deliberately contain edits. Use the following counts to verify the scorer. They give no estimate of OCR engine accuracy.

| Mode | Character edits / reference characters | Word edits / reference words | Missing pages |
| --- | ---: | ---: | ---: |
| NFC | 19 / 93 | 6 / 18 | 1 |
| Raw | 21 / 93 | 7 / 18 | 1 |

## Prepare your own inputs

Write UTF-8 JSON Lines, one object per page. An example reference row is shown below.

```json
{"document_id":"example-01","page":1,"text":"İnce ışık."}
```

- The scorer matches on `document_id` and one-based `page`. It rejects duplicate page identities and predictions outside the reference set.
- A missing page counts as deletions of the full reference text. An explicit empty prediction is scored as empty and tracked separately from missing pages.
- CER divides all character edits by the number of reference code points, including punctuation and spaces. WER uses whitespace-separated tokens. Both preserve case. With no reference units, the corresponding rate is null.
- NFC composes equivalent sequences, including a capital I followed by a combining dot. It keeps the distinction between dotted and dotless letters. Raw mode preserves the original code points.

## Türkçe

Her fiziksel sayfa için bağımsız olarak gözden geçirilmiş bir referans metin hazırlayın. Belge kimliği ve sayfa numarası iki dosyada aynı olmalı. Eksik sayfa, referanstaki bütün karakterler ve sözcükler silinmiş gibi hesaba girer.

Yedi yapay örnek, ölçüm aracının doğru çalıştığını sınar. Bu sonuçlardan bir OCR motorunun Türkçe doğruluğu çıkarılamaz. Motor karşılaştırması için [#2](https://github.com/cdliai/opencr/issues/2) kapsamındaki ortak sayfalar ve bağımsız transkripsiyonlar gerekir.

[Corpus checks](https://github.com/cdliai/opencr/wiki/Corpus) · [Contribution priorities](https://github.com/cdliai/opencr/wiki/Roadmap)
