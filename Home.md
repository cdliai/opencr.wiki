## OpenCR · Turkish document OCR

OpenCR converts scanned PDFs into page and document records for search and language research. Keep the raw text, cleaned text and physical page number together so readers can check a result against the scan.

[Interactive examples on CDLI](https://cdli.ai/en/open-source/opencr) · [English setup](https://github.com/cdliai/opencr#readme) · [Türkçe kurulum](https://github.com/cdliai/opencr/blob/main/README.tr.md) · [Anadolu OCR Corpus](https://huggingface.co/datasets/fatihburakkaragoz/anadolu-ocr-corpus)

[Export checks and PDF extraction](https://github.com/cdliai/opencr/wiki/Roadmap) · [50-page Turkish OCR comparison](https://github.com/cdliai/opencr/wiki/Evaluation)

## Türkçe

OpenCR, taranmış PDF’leri sayfa ve belge düzeyinde metin kayıtlarına dönüştürür. Özgün sayfa numarası, ham metin ve temiz metin birlikte saklanır. Bir arama sonucunu bu bilgilerle kaynak sayfada denetleyebilirsiniz.

[CDLI’de sayfa örnekleri](https://cdli.ai/acik-kaynak/opencr) · [CDLI açık kaynak projeleri](https://cdli.ai/acik-kaynak) · [Katkı verenler](https://cdli.ai/acik-kaynak/katki-verenler?project=opencr)

## Guides · Rehberler

- [Türkçe başlangıç](https://github.com/cdliai/opencr/wiki/Turkce) · Yerel kurulum, örnek metin ve PDF işleme
- [Anadolu OCR Corpus](https://github.com/cdliai/opencr/wiki/Corpus) · Reproduce a page check with Python and Parquet
- [Evaluating Turkish OCR](https://github.com/cdliai/opencr/wiki/Evaluation) · Character and word error rates, missing pages and Turkish spelling
- [Contribution priorities](https://github.com/cdliai/opencr/wiki/Roadmap) · Page alignment, quality control and reproducible comparisons

## Run your first document

With Docker Compose, an NVIDIA GPU and the NVIDIA Container Toolkit, clone [cdliai/opencr](https://github.com/cdliai/opencr) and run `docker compose up -d` from the root. Wait for the model to load. At `http://localhost:39672` choose **Documents → Upload PDFs**, select the source and click **Start run**. Inspect the pages in **Runs** and compare flagged output to the source. For an existing model server, see the [remote setup](https://github.com/cdliai/opencr#readme).

No GPU? Start with [the published Parquet example](https://github.com/cdliai/opencr/wiki/Corpus).

[Contributing](https://github.com/cdliai/opencr/blob/main/CONTRIBUTING.md) · [OpenCR contributors](https://cdli.ai/en/open-source/contributors?project=opencr) · [CDLI open source](https://cdli.ai/en/open-source)
