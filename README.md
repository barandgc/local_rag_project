# Yerel RAG Asistanı — Türkiye'nin Doğa ve Tarih Harikaları

Microsoft Foundry Local kullanarak tamamen çevrimdışı çalışan bir RAG (Retrieval-Augmented Generation) soru-cevap asistanı. Bilgi tabanı, Türkiye'nin 6 popüler gezi noktası (Kapadokya, Pamukkale, Efes, Nemrut Dağı, Ölüdeniz, Safranbolu) hakkındaki kısa dokümanlardan oluşuyor.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-web%20arayüzü-000000?logo=flask)
![SQLite](https://img.shields.io/badge/SQLite-vektör%20deposu-003B57?logo=sqlite)
![Foundry Local](https://img.shields.io/badge/Foundry%20Local-çevrimdışı%20LLM-5C2D91)

## Nasıl Çalışır

```
Soru --> [embed] --> SQLite'ta cosine similarity ile en alakalı chunk'ları bul
                              --> [bağlam + soru] --> yerel LLM --> Cevap
```

1. **Ingestion** (`ingest.py`): `documents/` klasöründeki `.txt` dosyaları paragraf bazında chunk'lara bölünür, her chunk Foundry Local'in embedding modeliyle vektörleştirilir ve SQLite veritabanına (`rag.db`) kaydedilir.
2. **Retrieval** (`retrieval.py`): Kullanıcı sorusu embed edilir, veritabanındaki tüm chunk'larla cosine similarity hesaplanır, en alakalı `top_k` chunk seçilir.
3. **Generation** (`qa.py`): Seçilen chunk'lar bağlam olarak sisteme verilir; yerel LLM sadece bu bağlama dayanarak cevap üretir, bağlamda yoksa "Bu konuda bilgim yok." der. En alakalı chunk'ın benzerlik skoru `MIN_SIMILARITY` (0.40) eşiğinin altındaysa LLM hiç çağrılmadan doğrudan "Bu konuda bilgim yok." döner. Bu hem alakasız bağlamın modeli yanlış yönlendirmesini önler hem de yanıtı hızlandırır.

## Kullanılan Modeller (Foundry Local)

| Amaç       | Model                   | Boyut  |
|------------|-------------------------|--------|
| Embedding  | `qwen3-embedding-0.6b`  | 478 MB |
| Chat       | `phi-4-mini`            | 2.2 GB |

> Not: İlk denemede chat modeli olarak `qwen2.5-0.5b` kullanıldı, ancak çok küçük olduğu için (özellikle Türkçe'de) tutarsız/halüsinasyonlu cevaplar üretti. `phi-4-mini`'ye geçince cevap kalitesi büyük ölçüde iyileşti. Bu, RAG projelerinde chat modeli seçiminin embedding modeli kadar önemli olduğunu gösteren iyi bir ders oldu.

## Proje Yapısı

```
rag_project/
  documents/             # Bilgi tabanı (6 .txt dosyası)
  embeddings.py          # Foundry Local embedding istemcisi (singleton)
  chat.py                # Foundry Local chat istemcisi (singleton)
  db.py                  # SQLite: documents(id, source, content, embedding)
  similarity.py          # Cosine similarity
  ingest.py              # Dokümanları chunk'la, embed et, SQLite'a yaz
  retrieval.py           # get_top_chunks(query, top_k)
  qa.py                  # answer_query(question) - uçtan uca RAG
  test_qa.py             # Cevaplanabilir/cevaplanamaz soru testleri + süre ölçümü
  app.py                 # Flask web arayüzü
  templates/index.html   # Sohbet arayüzü (HTML/CSS/JS)
  main.py                # Hafta 1 "hello model" testi
  requirements.txt
  .gitignore
```

## Çalıştırma

```powershell
python -m venv venv
venv\Scripts\pip install -r requirements.txt

# Bilgi tabanını SQLite'a yükle (bir kez çalıştırılır, dokümanlar değiştiğinde tekrar çalıştırılır)
venv\Scripts\python ingest.py

# Test sorularıyla doğrula
venv\Scripts\python test_qa.py

# Web arayüzünü başlat (http://127.0.0.1:5000)
venv\Scripts\python app.py

# Tek bir soru sormak için (Python içinden)
python -c "from qa import answer_query; print(answer_query('Pamukkale nasıl oluşmuştur?'))"
```

## Test Sonuçları (`test_qa.py`)

11 soruluk test setiyle (6 cevaplanabilir, 3 kapsam dışı, 2 uç durum) ölçüldü:

| Aşama | Ortalama yanıt süresi | Not |
|---|---|---|
| İlk sürüm (eşik yok, ham prompt) | ~11.5 sn | 3 cevaplanabilir soruda yanlışlıkla "bilmiyorum" dendi; bir kapsam dışı soruda ("Türkiye'nin başkenti") model halüsinasyon yaparak yanlış cevap üretti |
| İyileştirilmiş prompt + `MIN_SIMILARITY` eşiği | **~7.2 sn** | 6/6 cevaplanabilir soru doğru; kapsam dışı ve uç durum soruları eşik sayesinde LLM'e gitmeden (<1 sn) doğru şekilde reddedildi |

**Öğrenilen dersler:**
- Retrieval katmanı (embedding + cosine similarity) başlangıçtan itibaren doğru çalışıyordu; sorunlar hep generation (LLM) katmanındaydı. Hata ayıklarken önce retrieval'ı, sonra prompt'u, sonra modeli kontrol etmek doğru sırayla ilerlemeyi sağladı.
- Küçük chat modelleri (0.5B) Türkçe'de RAG talimatlarını takip etmekte ciddi zorlanıyor; 2B+ bir modele (`phi-4-mini`) geçmek tek başına büyük fark yarattı.
- Benzerlik eşiği eklemek hem yanlış/halüsinasyonlu cevapları azalttı hem de kapsam dışı sorularda LLM çağrısını atlayarak performansı iyileştirdi. Retrieval skorunu "güven sinyali" olarak kullanmak ucuz ve etkili bir güvenlik önlemi.
- **Bilinen açık sorun:** "Safranbolu evleri hangi dönemden kalmadır?" sorusu, doğru chunk'lar (skor 0.62–0.64) bağlamda olmasına rağmen bazı çalıştırmalarda hâlâ yanlışlıkla "bilmiyorum" cevabını üretebiliyor. Bu, küçük modelin çalıştırmalar arası tutarsızlığından (non-determinism) kaynaklanan ve tamamen çözülemeyen bir sınırlama olarak belgelendi.

## Tasarım Kararları

- **Chunk stratejisi:** Her doküman paragraf bazında (boş satırla ayrılmış) chunk'lara bölünüyor: 6 doküman × 3 paragraf = 18 chunk. Kısa dokümanlar için bu, cümle bazlı bölmeden daha anlamlı bağlam parçaları verdi.
- **Embedding depolama:** Basitlik ve okunabilirlik için embedding vektörleri SQLite'ta JSON string olarak saklanıyor (BLOB/numpy yerine). Küçük veri setlerinde performans farkı önemsiz.
- **Sorumlu çıktı:** Sistem prompt'u modele sadece bağlamdaki bilgiyi kullanmasını ve bilmiyorsa "Bu konuda bilgim yok." demesini söylüyor; boş sorgular LLM'e gitmeden doğrudan bu cevabı döndürüyor.
- **Web arayüzü:** `app.py` (Flask) + `templates/index.html`: sohbet tarzı, örnek soru çipleri ve yanıt süresi gösterimi olan basit bir arayüz. Flask başlarken embedding/chat modellerini önceden yükler; böylece ilk kullanıcı isteği model indirme/yükleme süresiyle gecikmez.

## Bilinen Kısıtlamalar

- Küçük yerel modeller (0.5B–2B parametre) genel amaçlı bulut modelleri kadar güçlü değil; karmaşık veya çok adımlı sorularda cevap kalitesi düşebilir.
- Cosine similarity ile retrieval, chunk sayısı arttıkça (binlerce chunk) yavaşlayabilir; bu ölçekte (18 chunk) sorun değil.
- Bilgi tabanı sadece 6 dokümanla sınırlı; kapsam dışı sorularda model doğru şekilde "bilmiyorum" diyor, ancak bu davranış küçük modellerde her zaman garanti değil.
- `MIN_SIMILARITY` eşiği, tematik olarak yakın ama yine de cevaplanamaz sorularda (ör. "Türkiye'nin başkenti neresidir?" — Türkiye gezi dokümanlarına anlamca yakın olduğu için skor eşiği aşabiliyor) tam koruma sağlamıyor; bu durumlarda son savunma hattı hâlâ sistem prompt'u.
- Yanıt süreleri (7–23 sn) yol haritasındaki 1–3 saniyelik hedefin üzerinde; bu, CPU/GPU'ya bağlı yerel çıkarımın doğal bir sonucu. Daha küçük bir chat modeli veya donanım hızlandırması (NPU/GPU) süreyi azaltabilir, ancak cevap kalitesiyle bir denge (trade-off) gerektirir.
