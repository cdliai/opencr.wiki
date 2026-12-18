# OpenCR ile Türkçe belgeleri işleme

[English](https://github.com/cdliai/opencr/wiki) · [CDLI’de sayfa örnekleri](https://cdli.ai/acik-kaynak/opencr) · [Türkçe kurulum](https://github.com/cdliai/opencr/blob/main/README.tr.md) · [Katkı verenler](https://cdli.ai/acik-kaynak/katki-verenler?project=opencr)

OpenCR, taranmış PDF’lerdeki metni okur. Araştırmacı, bir arama sonucundan kaynak belgedeki fiziksel sayfaya dönebilir. Türkçe, Osmanlı Türkçesi ve Arapça içeren tarihî belgeler için [Anadolu OCR Corpus](https://huggingface.co/datasets/fatihburakkaragoz/anadolu-ocr-corpus) yayımlanmış bir örnektir.

## Bilgisayarınızda ilk örnek

Python 3.11 veya üstüyle depo kökünde çalıştırın. Metin temizleme adımı için GPU gerekmez.

```sh
git clone https://github.com/cdliai/opencr.git
cd opencr
python3 -c 'from ocr_pipeline.services.text_cleaner import TextCleaner; print(TextCleaner().clean("mille-\ntin"))'
```

Çıktı `milletin` olur. Örnek, derlemdeki `d0a0cebdd533fb0c_page_0104` kaydından gelir. Satır sonunda bölünen sözcüğün birleştiğini doğrular. Aynı sayfanın başka yerlerinde yedi olası bölünme kalmıştır. Düzeltme yapmadan önce özgün taramayı kontrol edin.

## Kendi PDF’niz

1. Yerel model için NVIDIA GPU, NVIDIA Container Toolkit ve Docker Compose gerekir. Depo kökünde `mkdir -p input output` ardından `docker compose up -d` çalıştırın.
2. `docker compose ps` ile servisleri kontrol edin. İlk açılışta vLLM, DeepSeek-OCR-2 modelini yükler. Harici bir model sunucunuz varsa [uzak bağlantı ayarlarını](https://github.com/cdliai/opencr/blob/main/README.tr.md) kullanın.
3. `http://localhost:39672` adresinde **Documents → Upload PDFs** ile dosyayı yükleyin. Belgeyi seçip **Start run** düğmesine basın.
4. **Runs** bölümünde boş, hatalı ve uyarı almış sayfaları inceleyin. Metni sayfayla karşılaştırırken PDF’deki fiziksel sırayı kullanın. Basılı numara kapak ve önsöz yüzünden farklı olabilir.

## Kayıtları kullanma

`output/runs/<run_id>/dataset/` altında `pages.parquet` her sayfa, `documents.parquet` her belge için bir kayıt içerir. `manifest.json` ile sayıları karşılaştırın. Ham metin ve temiz metin farklı karakter konumlarına sahip olabilir. [Durak ile aramada](https://cdli.ai/acik-kaynak/durak) kullandığınız metin sürümünü sayfa kimliğiyle saklayın.

[Veri kalitesi ve Parquet](https://github.com/cdliai/opencr/wiki/Corpus) · [Ölçüm yöntemi](https://github.com/cdliai/opencr/wiki/Evaluation) · [Geliştirme öncelikleri](https://github.com/cdliai/opencr/wiki/Roadmap)
