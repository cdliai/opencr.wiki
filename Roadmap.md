# OpenCR · Shipped changes and next steps

[PR #16](https://github.com/cdliai/opencr/pull/16) added shared checks for exports, PDF text extraction and an evaluation on 50 Turkish Official Gazette pages. The next tasks below build on those changes.

## 1. Review physical pages

**Eksik sayfa yuvası artık belgenin aktarımını durdurur.** Örneğin üç sayfalık bir belgede yalnızca iki metin yuvası varsa üçüncü sayfanın hangi metne karşılık geldiğini varsaymayız. İkinci yuva açıkça boşsa üçüncü sayfa kendi yerinde kalır.

Text bundles, training pairs and Parquet share the same checks. Inspect `quality.review` for exclusions. Keep the original files available. A useful next contribution is a reviewer view that opens the physical page beside each exclusion reason. Add fixtures for [repeated model output](https://github.com/cdliai/opencr/issues/6) and valid repetitive tables.

## 2. Run a controlled comparison

[The first comparison](https://github.com/cdliai/opencr/blob/main/benchmarks/RESULTS.md) scores saved model outputs. For [#2](https://github.com/cdliai/opencr/issues/2), run the requested models on the same reviewed pages and report the inference settings, hardware, speed, failures and accuracy. Include columns, tables and mixed scripts.

## 3. Expand extraction coverage

Text-only PDF pages can now use validated embedded text. Add tests with malformed encodings and mixed documents. [Issue #7](https://github.com/cdliai/opencr/issues/7) also covers EPUB, which needs a stable reference for each section.

## 4. Reproducible installation

[Release images (#3)](https://github.com/cdliai/opencr/issues/3) should pin the source revision and publish a tested startup recipe. Measure time to the first successful document on a clean machine.

[Contribution guide](https://github.com/cdliai/opencr/blob/main/CONTRIBUTING.md) · [OpenCR contributors](https://cdli.ai/en/open-source/contributors?project=opencr)
