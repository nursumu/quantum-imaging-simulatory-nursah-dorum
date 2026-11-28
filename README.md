# Sentetik Biyolojik Hücrelerin Klasik ve Kuantum Görüntülenmesi için Etkileşimli Hesaplamalı Simülatör

*Koherent, Klasik Korelasyonlu ve Dolanık Foton Görüntüleme Yöntemlerinin Karşılaştırmalı İncelenmesi*

Bu yerel web uygulaması (Streamlit) aynı sentetik hücreyi üç görüntüleme yöntemiyle simüle eder. Üç yöntemde de
optik, dedektör verimliliği, arka plan ve foton bütçesi aynıdır. Uygulama yöntemleri SNR, CNR, SSIM ve uzaysal
çözünürlük üzerinden karşılaştırır. Bilimsel terimler İngilizce, açıklamalar Türkçedir.

> **Önemli:** Bu bir hesaplamalı modeldir. Gösterilen tüm sayılar simülasyon çıktısıdır. Hiçbir deneysel veri
> kullanılmamış veya uydurulmamıştır. Sonuçlar deneysel olarak doğrulanmış biyolojik görüntüleme sonuçları değildir.
> Doğrulama testleri yalnızca matematiksel modelin ve sayısal uygulamanın doğruluğunu kontrol eder.

---

## 1. Kurulum ve çalıştırma (macOS)

```bash
cd quantum_imaging_simulator
python3 -m venv .venv && source .venv/bin/activate     # önerilir
pip install -r requirements.txt
streamlit run app.py
```

Tarayıcı `http://localhost:8501` adresinde açılır. Harici API, bulut servisi veya ücretli hizmet gerekmez.
Python ≥ 3.10 önerilir; uygulama Python 3.13 ve Streamlit 1.67 ile test edildi.

| Komut | Ne yapar |
|---|---|
| `streamlit run app.py` | Web uygulamasını başlatır |
| `python -m pytest` | 3 doğrulama paketini ve 7 sayfanın arayüz testini çalıştırır (~2 dk) |
| `python scripts/run_sweeps.py` | Karşılaştırma sayfasının hazır referans sonuçlarını üretir: `results/sweeps_reference.csv` (~3 dk) |
| `python scripts/make_figures.py` | Bu sonuçlardan tez için Matplotlib PNG'leri üretir: `results/figures/` |

Tekrarlanabilirlik: hücre sabit bir tohumla (`cell_seed`) üretilir. Gürültü tohumları, global `seed` ve koşul
parametrelerinden deterministik olarak türetilir (`core.experiment.seed_for`). Aynı ayarlar aynı sonucu verir.

## 2. Sayfalar

| Sayfa | İçerik |
|---|---|
| **Ana Sayfa** | Amaç, araştırma sorusu, bilimsel arka plan, üç kanal kartı (ilgili sayfayı açar), sistem şeması |
| **Hücre** | Ortak hücre oluşturucu: geometri, maske, soğurma, optik derinlik, kırılma indisi, faz, \|t\| ve arg t haritaları, kompartman tablosu |
| **Kanal 1 · Koherent** | A–G aşamaları: gelen alan, t, U₀, açısal spektrum (pupil ve sönümlenme sınırı), U_z, ideal şiddet, beklenen ve gürültülü sayımlar, yeniden oluşturma, profil, metrikler |
| **Kanal 2 · Korelasyon** | Speckle kaynağı, sinyal/referans ışınları ve dedektörleri, C_sr, g²_sr, belirsizlik, üç tahminci; korelasyon gücü / kare sayısı / N / arka plan çalışmaları; korelasyonsuz kontrol |
| **Kanal 3 · Dolanık** | \|Ψ(x_s,x_i)\|² yakın alan ve uzak alan, Schmidt sayısı, EPR tanığı, ayrılabilir kontrol; çift bütçesi; sinyal/idler haritaları, koinsidanslar, tesadüfi koinsidanslar, (C−A)/A, G², g², belirsizlik, ortak algılama matrisi; μ / arka plan / N çalışmaları |
| **Karşılaştırma** | Üç kanalın aynı koşulda yan yana çalıştırılması ve metrik tablosu; foton sayısı, gürültü, kalınlık ve ölçüm süresi taramaları (anlık veya hazır); sonuç tablosu, CSV, veri temelli ve bilimsel yorum |
| **Doğrulama** | Her kanalın test paketi, arayüzden ilerleme çubuğuyla çalıştırılır |

Genel ayarlar paneli (sol kenar) her sayfada aynıdır: dalga boyu, NA, yayılım mesafesi z, grid (64/128/256),
görüş alanı, hücre yarıçapı, çekirdek yarıçapı, kalınlık, μ_a, n, foton bütçesi (10²–10⁵), bütçe tanımı,
η, arka plan, karanlık sayım, tekrar sayısı ve tohum.

## 3. Proje yapısı

```
quantum_imaging_simulator/
├── app.py                         # st.navigation (üst lacivert menü) + genel ayarlar
├── app_pages/                     # home, synthetic_cell, channel_1/2/3, comparison, validation_page
├── models/                        # cell_model, coherent_model, classical_correlation_model, entangled_photon_model
├── calculations/                  # propagation (ASM), photon_statistics, correlations, reconstruction, metrics
├── core/                          # config (SimConfig, foton bütçesi), experiment (adil karşılaştırma), interpret
├── validation/                    # test_channel_1/2/3.py, test_app_smoke.py (pytest)
├── ui/                            # tema, grafik yardımcıları, ayar paneli, önbellek, şema (SVG)
├── scripts/                       # run_sweeps.py, make_figures.py
├── results/                       # hazır referans sonuçları ve şekiller
├── .streamlit/config.toml         # lacivert / beyaz / açık gri tema
└── requirements.txt, pytest.ini, README.md
```

Önerilen yapıdan iki sapma var:

- Sayfalar `pages/` yerine `app_pages/` klasöründe. Streamlit `pages/` adlı klasörü eski çok-sayfa modunda
  kendiliğinden keşfediyor. Bu yüzden sunucu yeniden başlatıldıktan sonra doğrudan bir alt sayfa adresi
  açıldığında genel ayar paneli atlanıyordu.
- `core/` ve `ui/` klasörleri eklendi.

## 4. Fiziksel modeller (özet; ayrıntılı denklemler her sayfada açılır bölümlerdedir)

**Ortak hücre.** Hücre, alt tabanda duran yarı-elipsoid bir kubbedir. Bir zar kabuğu, bir elipsoid çekirdek,
granüller ve ±%35 düzgün heterojenlik içerir. Her kompartman için yol uzunluğu `L_j(x,y)` hesaplanır
(projeksiyon yaklaşımı):

- τ = Σ μ_a,j L_j: boyutsuz optik derinlik; spesifikasyondaki α budur. μ_a soğurma katsayısıdır [1/µm].
- φ = k₀ Σ (n_j − n_m) L_j
- t = e^{−τ/2} e^{iφ}

Referans görüntü `T_ref`, e^{−τ}'nun piksel ortalamasıdır. Üç kanal aynı hücreyi ve aynı referansı kullanır.

**Kanal 1.**

- U_in = A₀ → U₀ = U_in t
- U_z = F⁻¹[F(U₀) H P], H = e^{ik_z z}, k_z = √(k² − (2πf_x)² − (2πf_y)²)
- Yayılan bileşenlerde |H| = 1 olur. Sönümlenen (evanescent) bileşenler e^{−κz} ile söner.
- μ_sig = N_in η |U_z|² / Σ|U_in|², ardından Poisson örnekleme. Arka plan ve karanlık sayım eklenir.
- Soğurma ve pupil kayıpları korunur; yeniden normalizasyon yapılmaz.

**Kanal 2 (klasik korelasyon).** Bölünmüş psödotermal (speckle) ışık kullanılır: dönen difüzörden geçen lazer,
dairesel kompleks Gauss alan, g²(0) = 2.

- Sinyal kolu hücreden geçer; referans kolu geçmez. Her iki kolda özdeş optik vardır.
- C_sr = ⟨Δn_s Δn_r⟩ M kare üzerinden hesaplanır.
- Beklenen değer Gauss moment teoremiyle tam olarak hesaplanır: Cov = |⟨U_s U_r*⟩|².
- Korelasyon gücü c değiştirilebilir. c = 0 korelasyonsuz kontrol deneyidir.
- Korelasyonlar klasiktir: g²_sr ≤ 2. Dolanıklık iddiası yoktur.

**Kanal 3 (dolanık fotonlar).** SPDC double-Gaussian biphoton:
Ψ ∝ exp[−(x_s+x_i)²/4σ_S² − (x_s−x_i)²/4σ_D²].

- Schmidt sayısı K = ½(σ_S/σ_D + σ_D/σ_S) = 250 (eksen başına).
- Dolanıklık tanığı EPR/Reid kriteridir: Δ²(x_s−x_i)Δ²(k_s+k_i) = σ_D²/σ_S² < ¼.
- Idler fotonu x_i'de algılandığında, sinyal fotonunun koşullu dalga paketi t ile genlik düzeyinde çarpılır ve
  ASM × pupil'den geçirilir. Sonuç, üretilen çift başına ortak algılama olasılığıdır: P(X_s, x_i).
- Olay tabanlı Monte Carlo şunları içerir: η_s, η_i, kayıplar, karanlık ve arka plan sayımları,
  M = N/μ koinsidans penceresi, gerçek ve tesadüfi koinsidanslar, gecikmeli pencere ile tesadüfi tahmini.
- Ayrılabilir kontrol durumu, aynı yakın-alan korelasyonuna sahiptir ama momentum korelasyonu yoktur.

**Foton bütçesi (adalet).**

- `dose` modu: her kanalda numuneye N foton (veya N çift) gelir. Referans ve idler fotonları ayrıca raporlanır.
- `total` modu: tüm kollarda üretilen fotonların toplamı N'dir.
- η ve arka plan akısı her kanalda aynıdır. Arka plan aynı toplam ölçüm süresine yayılır: Kanal 2'de M kareye,
  Kanal 3'te koinsidans pencerelerine.
- Ölçüm süresi taramasında N ve b, T ile birlikte ölçeklenir.

**Metrikler** (`calculations/metrics.py`):

- SNR (yalnızca gürültü) ve SNR (nesneye göre)
- CNR: çekirdek ve sitoplazma arası
- SSIM: Wang ve ark. 2004; Gauss σ = 1.5, K₁ = 0.01, K₂ = 0.03
- Çözünürlük: aynı foton bütçesiyle görüntülenen soğurucu bir şeridin kenar yayılım fonksiyonundan %10–90 genişliği

## 5. Doğrulama (tümü geçti)

| Paket | Testler |
|---|---|
| Kanal 1 (13/13) | sıfır soğurma, Beer–Lambert, yalnız-faz numune, z = 0, düz ve eğik düzlem dalga, evanescent sönüm, Gauss demeti ve grid yakınsaması, hücre görüntüsü yakınsaması (Δx 0.5→0.25 µm), foton bütçesi, A₀ bağımsızlığı, N = 0 / η = 0 sınır durumları, Poisson istatistiği (Fano = 1), tahmincinin yansızlığı |
| Kanal 2 (9/9) | termal istatistik g²(0) = 2, sıfır soğurma, bilinen T, korelasyonsuz kontrol, korelasyon gücüyle doğrusallık, arka plan, kare sayısıyla M^{−1/2} yakınsama, belirsizlik tahmincisi kalibrasyonu ve g²_sr ≤ 2, foton bütçesi |
| Kanal 3 (10/10) | biphoton korelasyonları ve Schmidt sayısı (SVD), EPR tanığı, ayrılabilir kontrol, soğurmasız numune, bilinen T, dedektör kayıpları (η² / η), tesadüfi koinsidanslar, arka plan, çift bütçesi, Cauchy–Schwarz |
| Arayüz | 7 sayfanın tamamı hatasız render ediliyor (Streamlit AppTest) |

## 6. Referans sonuçlar (`results/sweeps_reference.csv`)

Koşullar: 3 tekrar; λ₀ = 810 nm, NA = 0.4, 128² grid, 64 µm görüş alanı, h = 5 µm, η = 0.7, b = 1, `dose` bütçesi.

| N (numunede) | SSIM K1 | SSIM K2-kov | SSIM K3 | SNR K1 | SNR K3 |
|---|---|---|---|---|---|
| 10³ | 0.000 | 0.000 | 0.001 | 0.11 | 0.25 |
| 10⁴ | 0.006 | 0.000 | 0.007 | 0.77 | 0.83 |
| 10⁵ | 0.073 | 0.005 | 0.056 | 3.19 | 2.74 |
| 10⁶ (istenen aralığın dışında, ek nokta) | 0.295 | 0.057 | 0.231 | 10.9 | 8.24 |

| Arka plan b (N = 10⁵) | SSIM K1 | SSIM K3 | SNR K1 | SNR K3 |
|---|---|---|---|---|
| 1 | 0.077 | 0.050 | 3.22 | 2.63 |
| 10 | 0.052 | 0.050 | 2.51 | 2.55 |
| 100 | 0.014 | 0.051 | 1.08 | 2.62 |
| 1000 | 0.001 | 0.019 | 0.37 | 1.33 |

**Bu model içindeki yorum:**

- **Düşük arka plan, eşit numune dozu.** Koherent görüntüleme (Kanal 1) en iyisi veya eşdeğeri.
- **Kanal 3'ün avantajı.** Arka plan sinyale yaklaştığında veya onu aştığında (b ≥ 10–100) koinsidans görüntüsü
  üstünlük kazanıyor. Bu avantaj, aynı konum korelasyonlu ayrılabilir bir kaynakla da elde ediliyor. Kaynağı
  koinsidans zamanlamasıyla ilişkisiz sayımların bastırılmasıdır; uzaysal dolanıklığa atfedilemez.
- **Klasik kovaryans (Kanal 2)** hiçbir koşulda iyileşme sağlamadı. Kare ve piksel başına foton sayısı ≪ 1
  olduğunda tahmin shot-noise baskın hale geliyor.
- **Çözünürlük** yaklaşık 0.9–1.1 µm (%10–90). Bunu NA ve piksel boyutu belirliyor; hiçbir kanal avantaj sağlamıyor.
- **10²–10³ foton.** Bu bütçe 4096 piksele yayıldığından hiçbir yöntem kullanılabilir bir görüntü vermiyor.
  SNR < 1 ve SSIM < 0.02 noktalarında sıralama anlamlı değildir.

## 7. Varsayımlar ve sınırlamalar

- **İnce numune yaklaşımı.** Hücre içinde kırınım hesaba katılmaz; geçerlilik koşulu h ≪ λ/NA².
  Daha kalın hücreler için çok dilimli (multi-slice) bir model gerekir.
- **Optik.** Skaler, aberasyonsuz, birim büyütmeli, ideal dairesel pupil; polarizasyon ve spektral bant genişliği yok.
- **Dedektörler.** İdeal foton sayan dedektörler; okuma gürültüsü, ölü zaman ve doygunluk yok.
- **Optik sabitler.** μ_a ve n değerleri varsayımdır (boyanmış hücreye benzer); ölçümden alınmamıştır.
- **Kanal 2.** İdeal Gauss speckle; kareler bağımsız; iki kol mükemmel hizalı.
- **Kanal 3.** Double-Gaussian biphoton (gerçek sinc faz eşlemesinin Gauss yaklaşımı). Pompa görüş alanında düzgün
  kabul edilir. Yalnızca near-field heralded-camera geometrisi modellenir. Çoklu çiftler bağımsız Poisson olarak
  ele alınır.
- **Simüle edilmeyen karşılaştırma.** Eşleşmiş kapılı (gated), darbeli bir klasik lazer simüle edilmedi.
- **SSIM.** Görüş alanının çoğu düz arka plan olduğundan mutlak SSIM değerleri düşüktür; kanalları birbirine göre
  karşılaştırın.
- **SSIM / Fiji.** SSIM, Fiji/ImageJ SSIM eklentileriyle aynı tanımla scikit-image üzerinden hesaplanır. Fiji bir
  masaüstü uygulamasıdır ve tarayıcı içindeki Python uygulamasına gömülemez. Gerekirse `results/` altındaki
  görüntüler Fiji'de yeniden ölçülebilir.
- **Faz.** Hiçbir kanal fazı nicel olarak yeniden oluşturmaz. Faz ancak z > 0'da Fresnel kontrastı olarak görünür.
