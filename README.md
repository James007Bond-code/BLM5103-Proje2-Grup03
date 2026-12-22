# BIL545 Veri Madenciliğinde İleri Konular · Proje 2

**Konu 9.7:** Hava kalitesi ve kirlilik epizotları: Pekin PM2.5 verisinde kümeleme, aykırı gözlem ve alt grup analizi

**Dönem:** 2026–2027 Güz · **Öğretim üyesi:** Dr. Selma Güzel · Üsküdar Üniversitesi, Fen Bilimleri Enstitüsü

**Proje 1 deposu:** https://github.com/James007Bond-code/BLM5103-Proje1-Grup03

---

## 🎥 Proje sunum videoları

🖥️ **Sunum slaytları:** [`proje2/BIL545_Proje2_Sunum.pdf`](proje2/BIL545_Proje2_Sunum.pdf)

📁 **Bütün videolar (Google Drive klasörü):** [proje-2 videolar](https://drive.google.com/drive/folders/13BUZSY0A2JR06T3SJZDzims3DZgM4H28)

| Sıra | Üye | Anlattığı bölüm | Video (Google Drive) |
| :--- | :--- | :--- | :--- |
| 1 | Süleyman Balsak | Bölüm 1 · Kümeleme | [izle](https://drive.google.com/file/d/1tDE3vfvijg-r0Ofsf8TJv3Tj52Hwl9g0/view?usp=sharing) |
| 2 | Seda Erten | Bölüm 2 · Aykırı gözlem | [klasörde](https://drive.google.com/drive/folders/13BUZSY0A2JR06T3SJZDzims3DZgM4H28) |
| 3 | İlkin Urcan | Bölüm 3 · Alt grup analizi | [klasörde](https://drive.google.com/drive/folders/13BUZSY0A2JR06T3SJZDzims3DZgM4H28) |
| 4 | Aslıhan Semiz Varlı | Ek paket 1 · Kümeler ve sınıflandırma | [klasörde](https://drive.google.com/drive/folders/13BUZSY0A2JR06T3SJZDzims3DZgM4H28) |

*(Videolar sırayla izlenmelidir. Erişim izni: "Bağlantıya sahip olan herkes görüntüleyebilir".)*

---

## 👥 Grup (4 kişi · temel kapsam + Ek paket 1)

**Grup adı:** Grup 03 · **İletişim sorumlusu:** Süleyman Balsak

| Öğrenci adı soyadı | Öğrenci no | Sorumlu olduğu alt başlıklar | Sunum videosunda anlattığı |
| :--- | :--- | :--- | :--- |
| **Süleyman Balsak** | 254312022 | **Ortak bölüm:** Proje 1'den devralınanlar ve düzeltmeler (1, 1.1–1.3) · **Bölüm 1:** kümeleme eğilimi (Hopkins), ölçeklemenin etkisi, k seçimi (dirsek, siluet, kararlılık), KMeans / Gauss karışımı / DBSCAN, küme profilleri | 1.3 Geri bildirim düzeltmeleri · Bölüm 1 · Kümeleme |
| **Seda Erten** | 254312008 | **Bölüm 2:** Isolation Forest ve LOF, iki sıralamanın uyumu, en aykırı 20 kayıt, aykırıların modele etkisi | Bölüm 2 · Aykırı gözlem |
| **İlkin Urcan** | 244329078 | **Bölüm 3:** mevsime, saat dilimine ve rüzgâr yönüne göre alt grup analizi; hataların nedenleri · **Ortak bölüm:** model kartı, sonuç ve sınırlılıklar | Bölüm 3 · Alt grup analizi · model kartı |
| **Aslıhan Semiz Varlı** | 254329024 | **Ek paket 1:** kümelere göre hata analizi, küme bilgisinin sızıntısız öznitelik olarak eklenmesi, kümeye göre ayrı modeller · **Ortak bölüm:** tez ve araştırma yönleri | Ek paket 1 · Kümeler ve sınıflandırma · tez yönleri |

Ayrıntılı katkı beyanı defterin sonundaki **Katkı beyanı** bölümündedir.

---

## 📊 Veri kümesi

- **Ad:** Beijing PM2.5 Data (PRSA), UCI Machine Learning Repository · **Lisans:** CC BY 4.0
- **Kaynak:** Liang, X. vd. (2015). Assessing Beijing's PM2.5 pollution: severity, weather impact, APEC and winter heating. *Proceedings of the Royal Society A*, 471, 20150257.
- **İçerik:** 2010–2014, saatlik; hedefi dolu 41.757 saat. Hedef: kirlilik epizodu = PM2.5 > 75 µg/m³.
- **Veri depoda yok.** Defter veriyi doğrudan UCI'dan indirir.

---

## ▶️ Defterin çalıştırılması

1. `proje2/BIL545_Proje2_Beijing_PM25.ipynb` dosyasını Google Colab'da açın (Colab → Dosya → Not defteri aç → GitHub).
2. **Çalışma zamanı → Tümünü çalıştır.** Ek paket kurulumu gerekmez; Colab ücretsiz katmanında yaklaşık 3–4 dakika sürer.
3. Tohum `SEED = 42`; sonuçlar her çalıştırmada aynıdır.

---

## 🧭 Değerlendirme protokolü (Proje 1'den devralındı)

- Son %20 (14 Ocak – 31 Aralık 2014) dokunulmayan test dönemi; bütün analiz ve seçimler geliştirme verisinde (2010 – Ocak 2014).
- Geliştirmede `TimeSeriesSplit(n_splits=5, gap=24)`; ölçekleme, kümeleme ve aykırılık modelleri her katta yalnızca eğitim verisiyle kurulur.
- Ölçütler: F1 (epizot) ve dengeli doğruluk, ortalama ± std. Model karşılaştırmalarında eşleştirilmiş blok bootstrap testi (haftalık bloklar, %95 güven aralığı ve p).

---

## 📌 Sonuç özeti

- **Proje 1'den düzeltme:** `year` ve `day` sütunları çıkarıldı (F1 0,726 → 0,730). Model: rastgele orman (100 ağaç, `max_depth = 10`). **Test (2014): F1 0,753, dengeli doğruluk 0,737.**
- **Kümeleme:** Hava verisi kararlı **üç hava tipine** ayrılıyor (kararlılık ARI 0,98 ± 0,01; Hopkins 0,85, aynı aralıkta düzgün rastgele veride 0,50, sütunlar karıştırılınca 0,64). Hedef kümelemeye girmediği hâlde epizot oranı tipler arasında **%19** (soğuk-kuru kuzeybatı havası) ile **%58** (soğuk-durgun kış havası) arasında değişiyor: kışın kirliliği soğuk değil durgunluk belirliyor. DBSCAN küme bulamıyor; hava uzayı sürekli.
- **Aykırı gözlem:** Isolation Forest ve LOF farklı aykırılık türleri buluyor (Spearman ρ = 0,36). En aykırı saatler çoğunlukla aşırı hava olayları (Ocak 2013 soğuk dalgası, uzun yağışlı fırtınalar) ve bunlarda kirlilik düşük: gerçek ama olağandışı kayıtlar. Bir saatte çiy noktası sıcaklıktan yüksek (olası ölçüm hatası). En aykırı %2'yi sızıntısız biçimde eğitimden çıkarmak F1'i 0,730'dan 0,741'e çıkardı; eşleştirilmiş blok bootstrap bu küçük farkı anlamlı buldu (%95 GA [+0,004, +0,013]). Çıkarılan saatler gerçek hava olayları olduğu için model değiştirilmedi, sonraki adım olarak not edildi.
- **Alt grup analizi** (CV test katları, kat ort. ± std): Yazın yanlış alarm 0,63 ± 0,03, kışın duyarlılık 0,67 ± 0,12; kuzeybatı rüzgârında duyarlılık 0,55 ± 0,14, durgun rüzgârda yanlış alarm 0,61 ± 0,14. Model alt grubun taban oranını abartıyor. 2014 testinde yön aynı; yaz F1'i, yaz epizot oranı %51'den (geliştirme verisinin tamamında %54) %38'e indiği için 0,66'ya düşüyor.
- **Ek paket 1:** Küme bilgisi öznitelik olarak eklenince F1 0,730 → 0,742 ve katlar arası std 0,057 → 0,037; eşleştirilmiş testte sınırda (p = 0,058). Kümeye göre ayrı modeller katkı sağlamıyor.
- **Proje 1 geri bildirimi:** Kodlama karşılaştırması aynı işlem hattı ve aynı kodlama kuralıyla yinelendi (aynı kodlama kuralıyla sızıntının etkisi +0,024, %95 GA [+0,019, +0,029]); budama eğrisi ortalama ± std ile çizildi; bütün model karşılaştırmalarına eşleştirilmiş blok bootstrap testi eklendi (Bölüm 1.3 ve Bölüm 1'in başındaki tablo).

---

## 🪪 Model kartı

*Defterin sonundaki model kartıyla aynıdır; bütün sayılar defterdeki çıktılardan alınmıştır.*
| | |
|---|---|
| **Model** | Rastgele orman (`RandomForestClassifier`, 100 ağaç, `max_depth = 10`, `random_state = 42`), ön işlemeyle tek bir `Pipeline` içinde (sayısal: medyanla doldurma + standartlaştırma; rüzgâr yönü: bire-bir kodlama). |
| **Amaç** | Pekin'de bir saatin, aynı saatin hava koşullarına göre kirlilik epizodu (PM2.5 > 75 µg/m³) olup olmadığını *anlık* olarak tespit etmek. Bir araştırma ve ders projesidir. |
| **Girdiler** | Ay, saat, çiy noktası, sıcaklık, basınç, rüzgâr yönü, birikimli rüzgâr hızı, birikimli kar ve yağmur saatleri. (`year` ve `day` 1.2'de çıkarıldı.) |
| **Eğitim verisi** | UCI Beijing PM2.5 (Liang vd., 2015), 2 Ocak 2010 – 14 Ocak 2014, 33.405 saat. PM2.5: ABD Büyükelçiliği istasyonu; meteoroloji: Pekin Başkent Havalimanı. |
| **Değerlendirme** | Geliştirmede `TimeSeriesSplit(5, gap=24)`: F1 0,730 ± 0,057, dengeli doğruluk 0,729 ± 0,028. Dokunulmayan test (14 Ocak – 31 Aralık 2014, 8.352 saat, bir kez): **F1 0,753, dengeli doğruluk 0,737, doğruluk 0,732**; 1.645 yanlış alarm, 591 kaçırılan epizot. |
| **Alt gruplar** | CV test katlarında (kat ort. ± std): yazın yanlış alarm 0,625 ± 0,025, kışın duyarlılık 0,665 ± 0,121; kuzeybatı rüzgârında duyarlılık 0,546 ± 0,139 (F1 0,607), durgun rüzgârda yanlış alarm 0,613 ± 0,136; kuzeybatılı soğuk-kuru hava kümesinde F1 0,478 ± 0,105 (kümeler her katta yalnız eğitim verisiyle). 2014 testinde yön aynı: yaz F1 0,664 (yanlış alarm %52), kuzeybatı duyarlılığı %65, durgun rüzgârda yanlış alarm %70. |
| **Sınırlılıklar** | Hedef bir vekil: tek istasyon, saatlik değere uygulanmış 24 saatlik bir eşik. Zamanla kayma var (2014 yazında epizot oranı %54'ten %38'e düştü); yazın zaten yüksek olan yanlış alarm, taban oranı düşünce F1'i daha çok düşürüyor. Emisyon bilgisi yok; model yalnızca meteorolojiyi görüyor. Tek bir şehir ve 2010–2014 dönemi. |
| **Uygun olmayan kullanımlar** | Erken uyarı (model geleceği tahmin etmez, aynı saatin havasını kullanır); başka bir şehre ya da döneme yeniden eğitim ve doğrulama yapılmadan aktarılması; tek başına sağlık ya da politika kararı dayanağı olarak kullanılması; olasılık gibi yorumlanması (çıktı kalibre edilmedi). |

---

## 📁 Dizin yapısı

```text
├── README.md                                        # Grup, veri, çalıştırma, sonuç özeti
├── requirements.txt                                 # Kütüphane sürümleri (defterin ilk hücresindeki çıktıyla aynı)
├── proje2/
│   ├── BIL545_Proje2_Beijing_PM25.ipynb             # TESLİM DEFTERİ: kod, çıktılar ve bütün yazılı cevaplar
│   └── BIL545_Proje2_Sunum.pdf                       # Sunum slaytları (23 slayt)
└── ek_proje_istanbul/                               # Ek proje (zorunlu değil, Proje 2 tesliminin parçası değil)
    ├── README.md
    ├── BIL545_Ek_Proje_Istanbul_Erken_Tespit.ipynb
    └── BIL545_Ek_Proje_Istanbul_Sunum.pdf
```

**Ek proje · İstanbul verisi (zorunlu değil):** Proje 2'nin teslim defteri yalnızca `proje2/` klasöründeki defterdir. `ek_proje_istanbul/` klasöründe, tez öncülündeki "erken tespit" sorusunu güncel İstanbul verisiyle (Üsküdar-MTHM, saatlik PM10, 2024–2026) küçük ölçekte sınayan ayrı bir ek proje, kendi README'si ve sunumu var. Ayrıntılar o klasörün README'sinde.

---

## 📚 Kaynaklar
- Ben-Hur, A., Elisseeff, A. ve Guyon, I. (2002). A stability based method for discovering structure in clustered data. *Pacific Symposium on Biocomputing*, 7, 6–17.
- Liu, F. T., Ting, K. M. ve Zhou, Z.-H. (2008). Isolation forest. *Proceedings of the IEEE International Conference on Data Mining (ICDM)*, 413–422.
- Mehrabi, N., Morstatter, F., Saxena, N., Lerman, K. ve Galstyan, A. (2021). A survey on bias and fairness in machine learning. *ACM Computing Surveys*, 54(6), 1–35.
- Liang, X. vd. (2015). Assessing Beijing's PM2.5 pollution: severity, weather impact, APEC and winter heating. *Proceedings of the Royal Society A*, 471, 20150257.
- Breunig, M. M., Kriegel, H.-P., Ng, R. T. ve Sander, J. (2000). LOF: identifying density-based local outliers. *Proceedings of the ACM SIGMOD International Conference on Management of Data*, 93–104.
- Künsch, H. R. (1989). The jackknife and the bootstrap for general stationary observations. *The Annals of Statistics*, 17(3), 1217–1241. (Eşleştirilmiş testte kullanılan blok bootstrap.)
- Mitchell, M. vd. (2019). Model cards for model reporting. *Proceedings of the Conference on Fairness, Accountability, and Transparency (FAT\*)*, 220–229. (Model kartının biçimi.)

---

## 🤖 Yapay zekâ beyanı

Claude (Anthropic) bu projede kodlama ve yazım asistanı olarak kullanıldı: defterin kodunun yazılması ve optimize edilmesi, sızıntı kontrolü, yorum ve rapor metinleri için ilk taslaklar. Konu ve model seçimi, Colab'da çalıştırma, çıktıların kontrolü, metinlerin düzeltilmesi ve sunum grup tarafından yapıldı. Ayrıntısı defterdeki **Yapay zekâ beyanı** bölümünde.
