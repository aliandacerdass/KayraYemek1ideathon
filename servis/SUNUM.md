# Koloni: sunum metni (3 dakika)

Açılacak dosyalar: `servis/sunum.html` (slaytlar, ok tuşlarıyla) ve `servis/index.html` (canlı demo). Demodan önce sayfayı yenile: sayılar slayttakiyle aynı çıksın.

## Slayt 1 · Kapak (15 sn)
"Koloni, personel servis rotalarını karınca kolonisi algoritmasıyla kuruyor ve adres değiştiğinde rotayı milisaniyede yeniden düzenliyor."

## Slayt 2 · Sorun (25 sn)
"Personel taşınıyor, yeni başlıyor, ayrılıyor. Bugün her değişiklikte yeni adres en yakın servise sıkıştırılıyor. Rota uzuyor, araçlar dengesizleşiyor. Aynı anda koltuk sayısı, ilk binenin yolculuk süresi ve durak sırası tutulmalı. Her fazladan araç her gün yakıt, şoför ve kira demek."

## Slayt 3 · Yöntem (35 sn)
"Gerçek karıncalar yuvayla yiyecek arasındaki en kısa yolu bulur. Kısa yoldan dönen karınca daha sık gidip gelir, bıraktığı iz güçlenir, uzun yolun izi buharlaşır. Biz bunu sanal olarak yapıyoruz. Önce adresler 600 metre yürüme mesafesindeki duraklarda toplanıyor. Sonra 20 sanal karınca, kapasiteye ve yolculuk süresine uyan eksiksiz bir plan kuruyor. İyi planların yolları feromonla güçleniyor ve her plan yerel aramayla cilalanıyor. Bu yöntemin asıl kozu şu: feromon matrisi önceki çözümün hafızası. Adres değişince sıfırdan başlamıyoruz."

## Canlı demo (70 sn): `servis/index.html`
1. Sayfa açılınca karıncalar çalışıyor. Feromon izleri koyulaşıyor, rotalar oturuyor. Sağ üstte **4 araç, 81,3 km**. Altında elle planlama: **6 araç, 103,7 km**.
2. **"5 adres değişikliği uygula"**: 3 kişi taşınıyor, 2 kişi yeni başlıyor. Kutuyu oku: ilk geçerli rota **0,3 ms**, iyileştirme yaklaşık **20 ms**. Elle ekleme 5 araç ve 87 km'ye çıkıyor. Hafızalı koloni 4 araç ve 83,4 km, üstelik daha az kişinin aracı değişiyor.
3. **Haritaya tıkla:** yeni bir personel ekleniyor, rota hemen güncelleniyor.
4. İstersen **azami yolculuk** kaydırıcısını 45 dakikaya çek: araç sayısının nasıl arttığını göster. "Kısıtı şirket seçer."

## Slayt 4 · Sonuç (15 sn)
"Elle planlamaya göre iki araç daha az ve %22 daha kısa güzergâh. 15 rastgele değişiklikte elle ekleme ortalama 94 km'ye çıktı, koloni 84 km'ye indirdi. Veriler sentetik, ölçümler gerçek."

## Slayt 5 · Yol haritası (15 sn)
"Pilot için tek ihtiyacımız mevcut servis listesi ve adresler. Gerçek yol mesafesini yol ağı servisinden alırız. Sonra personel uygulaması: 'adresim değişti', 'yarın binmiyorum'. Ertesi günün rotası gece kendiliğinden güncellenir."

---

## Jüri soruları için hazır cevaplar

- **"Neden karınca kolonisi? OR-Tools gibi hazır çözücüler var."** Durağan bir problemde iyi ayarlanmış çözücüler çok güçlü, bunu kabul ediyoruz. Karınca kolonisinin avantajı dinamik durumda: feromon matrisi önceki çözümü hatırlıyor. Bu yüzden sürekli değişen adres listesinde sıfırdan başlamadan uyum sağlıyor. Mimari de çözücüye bağlı değil: aynı veri ve kısıtlarla OR-Tools'u yan yana koşup sonuçlarını karşılaştırabiliriz.
- **"Hafızanın gerçekten faydası var mı?"** Dürüst cevap: bu boyutta (39 durak) sıfırdan başlamak da 20 ms sürüyor. Fark küçük: 15 denemenin 11'inde hafızalı koloni eşit ya da daha iyi çıktı, aracı değişen kişi ortalaması 13'e karşı 15. Asıl kazanç istikrar: bir adres değişti diye herkesin servisi baştan değişmiyor. Ölçek büyüdükçe faydası artması beklenir, pilotta ölçeceğiz.
- **"Mesafeler gerçek mi?"** Demoda düz çizgi mesafesi 1,3 yol katsayısıyla çarpılıyor. Gerçekte yol ağı servisinden (OSRM ya da Google Routes) mesafe ve süre tablosu alınır. Algoritma hiç değişmez, yalnızca tablo değişir.
- **"Trafik?"** Süre tablosu saat dilimine göre alınır: sabah ve akşam vardiyası için ayrı plan çıkar.
- **"Kişisel veri?"** Ev adresi yalnızca durak atamasında kullanılıyor. Rota ekranında ve şoförde yalnızca durak görünüyor. KVKK için açık rıza ve en az veri ilkesi geçerli.
- **"Kaç araç, kaç kişiye ölçeklenir?"** 65 kişi ve 39 durak için 120 iterasyon tarayıcıda 120 ms sürüyor. Yüzlerce durak için sunucuda çalışır, bölgelere ayrılarak paralel koşturulur.
- **"Şoför ya da personel itiraz ederse?"** Planlamacı bir durağı belirli bir araca kilitleyebilir. Kilit bir kısıt olarak eklenir ve koloni geri kalanı ona göre kurar. Bu yol haritasında.
