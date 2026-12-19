# Koloni: sunum metni (3 dakika)

Açılacak dosyalar: `servis/sunum.html` (slaytlar, ok tuşlarıyla) ve `servis/index.html` (canlı demo). Demodan önce sayfayı yenile: sayılar slayttakiyle aynı çıksın.

## Slayt 1 · Kapak (15 sn)
"Koloni, personel servis rotalarını karınca kolonisi algoritmasıyla kuruyor ve adres değiştiğinde rotayı milisaniyede yeniden düzenliyor."

## Slayt 2 · Sorun (25 sn)
"Personel taşınıyor, yeni başlıyor, ayrılıyor. Bugün her değişiklikte yeni adres en yakın servise sıkıştırılıyor. Rota uzuyor, araçlar dengesizleşiyor. Aynı anda koltuk sayısı, ilk binenin yolculuk süresi ve durak sırası tutulmalı. Her fazladan araç her gün yakıt, şoför ve kira demek."

## Slayt 3 · Yöntem (35 sn)
"Gerçek karıncalar yuvayla yiyecek arasındaki en kısa yolu bulur. Kısa yoldan dönen karınca daha sık gidip gelir, bıraktığı iz güçlenir, uzun yolun izi buharlaşır. Biz bunu sanal olarak yapıyoruz. Önce adresler 600 metre yürüme mesafesindeki duraklarda toplanıyor. Sonra 20 sanal karınca, kapasiteye ve yolculuk süresine uyan eksiksiz bir plan kuruyor. İyi planların yolları feromonla güçleniyor ve her plan yerel aramayla cilalanıyor. Bu yöntemin asıl kozu şu: feromon matrisi önceki çözümün hafızası. Adres değişince sıfırdan başlamıyoruz."

## Canlı demo (70 sn): `servis/index.html`
1. Sayfa açılınca karıncalar gerçek Bursa haritası üzerinde çalışıyor: fabrika Bursa OSB'de, personel Görükle'den Kestel'e 8 semtte. Feromon izleri koyulaşıyor, rotalar oturuyor. Sağ üstte **5 araç, 122,8 km**. Altında elle planlama: **5 araç, 146,5 km (%16 daha uzun)**.
2. **"5 adres değişikliği uygula"**: 3 kişi taşınıyor, 2 kişi yeni başlıyor. Kutuyu oku: ilk geçerli rota **0,3 ms**, iyileştirme yaklaşık **20 ms**. Elle ekleme **141,7 km**'ye çıkıyor. Sıfırdan çözen koloni 125 km buluyor ama **22 kişinin** aracını değiştiriyor. Hafızalı koloni 126,1 km'de yalnızca **7 kişinin** aracını değiştiriyor.
3. **Haritaya tıkla:** yeni bir personel ekleniyor, rota hemen güncelleniyor.
4. İstersen **azami yolculuk** kaydırıcısını 45 dakikaya çek: araç sayısı 5'ten 8'e çıkıyor. "Konfor ile maliyet arasındaki dengeyi şirket seçer."

## Slayt 4 · Sonuç (15 sn)
"Elle planlamaya göre %16 daha kısa güzergâh. 15 rastgele değişiklikte elle ekleme ortalama 140 km'ye çıktı, koloni 130,5 km'ye indirdi. Sıfırdan çözmek de aynı mesafeyi buluyor, ama hafızalı koloni %40 daha az kişinin servisini değiştiriyor. Harita gerçek, adresler sentetik, ölçümler gerçek."

## Slayt 5 · Yol haritası (15 sn)
"Pilot için tek ihtiyacımız mevcut servis listesi ve adresler. Gerçek yol mesafesini yol ağı servisinden alırız. Sonra personel uygulaması: 'adresim değişti', 'yarın binmiyorum'. Ertesi günün rotası gece kendiliğinden güncellenir."

---

## Jüri soruları için hazır cevaplar

- **"Neden karınca kolonisi? OR-Tools gibi hazır çözücüler var."** Durağan bir problemde iyi ayarlanmış çözücüler çok güçlü, bunu kabul ediyoruz. Karınca kolonisinin avantajı dinamik durumda: feromon matrisi önceki çözümü hatırlıyor. Bu yüzden sürekli değişen adres listesinde sıfırdan başlamadan uyum sağlıyor. Mimari de çözücüye bağlı değil: aynı veri ve kısıtlarla OR-Tools'u yan yana koşup sonuçlarını karşılaştırabiliriz.
- **"Hafızanın gerçekten faydası var mı?"** Dürüst cevap: bu boyutta (yaklaşık 40 durak) sıfırdan başlamak da 20 ms sürüyor ve neredeyse aynı mesafeyi buluyor (15 denemede ortalama 130,2 km'ye karşı 130,5 km). Hafızanın kazancı istikrar: aracı değişen kişi ortalaması 11,7'den 7,0'a iniyor, %40 daha az. Personel için 'servisim yine değişti' şikâyeti bu demek. Büyük ölçekte hız farkını pilotta ölçeceğiz.
- **"Mesafeler gerçek mi?"** Harita ve semt merkezleri gerçek (OpenStreetMap), adresler sentetik. Mesafe, düz çizginin 1,3 yol katsayısıyla çarpılmasıyla hesaplanıyor, ortalama hız 40 km/sa. Gerçekte yol ağı servisinden (OSRM ya da Google Routes) mesafe ve süre tablosu alınır. Algoritma hiç değişmez, yalnızca tablo değişir.
- **"Trafik?"** Süre tablosu saat dilimine göre alınır: sabah ve akşam vardiyası için ayrı plan çıkar.
- **"Kişisel veri?"** Ev adresi yalnızca durak atamasında kullanılıyor. Rota ekranında ve şoförde yalnızca durak görünüyor. KVKK için açık rıza ve en az veri ilkesi geçerli.
- **"Kaç araç, kaç kişiye ölçeklenir?"** 65 kişi ve yaklaşık 40 durak için 120 iterasyon tarayıcıda 120 ms sürüyor. Yüzlerce durak için sunucuda çalışır, bölgelere ayrılarak paralel koşturulur.
- **"Şoför ya da personel itiraz ederse?"** Planlamacı bir durağı belirli bir araca kilitleyebilir. Kilit bir kısıt olarak eklenir ve koloni geri kalanı ona göre kurar. Bu yol haritasında.
