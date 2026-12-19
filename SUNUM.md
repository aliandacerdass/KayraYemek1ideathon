# Menü Şefi: sunum metni (3 dakika)

Açılacak dosyalar: `sunum.html` (slaytlar, ok tuşlarıyla) ve `index.html` (canlı demo).

## Slayt 1 · Kapak (15 sn)
"Menü Şefi, Kayra Yemek için alternatif menüyü üç şeye göre dengeleyen bir karar motoru: kişinin geçmişi, günün menüsü ve mutfaktaki stok. Fark şu: öneriler her seçimde yeniden hesaplanıyor."

## Slayt 2 · Sorun (30 sn)
"Bugün alternatif listesi dört yerde zorlanıyor. Dün verilen yemek tekrar çıkıyor. Mercimek çorbasının yanına kuru fasulye geliyor. Herkes aynı alternatife yığılıyor: biri öğlen bitiyor, diğeri artıp fire oluyor. Kayra'nın işinin büyük kısmı taşıma yemek. Termobox sabah yola çıkıyor ve öğlen ek üretim yapılamıyor, yani porsiyon sayısı sabah kesinleşiyor."

## Slayt 3 · Çözüm (30 sn)
"Dört adım. **Ele:** tekrar, menüyle çakışma, alerji ve helal sert kuraldır, puanla aşılamaz. **Puanla:** tercih, uyum, maliyet ve talep dengesi. Ağırlıkları planlama ekibi kaydırıcıyla ayarlar. **Dengele:** dolmaya yaklaşan yemeğin puanı düşer. **Öğren:** çalışan 'istemem' derken sebebini tek dokunuşla seçer. Formül açık, kara kutu yok."

## Canlı demo (75 sn): `index.html`
1. **Mehmet** (üretim, etli yemek seviyor): Soslu Köfte önerilen. "Neden" cümlesini oku. *Elenenler* bölümünü aç: kuru fasulye hem pazartesi verildi hem mercimekle çakışıyor.
2. **Elif**'e geç: gluten hassasiyeti var, köfte ve mantı listeden tamamen çıktı. "Bu puan değil, kural."
3. **Can** (yeni çalışan): geçmişi yok, bölüm ortalamasıyla başlıyor. Bir karta *İstemem → Ağır gelir* de, sıralamanın değiştiğini göster.
4. Mehmet'e dön, **500 çalışanı simüle et**: stok çubukları erir, köfte bitince öneri kendiliğinden mantıya kayar.
5. Sağdaki sonucu oku: **yemeğini alamayan çalışan 53'ten 0'a iniyor, fire %66 azalıyor, memnuniyet aynı kalıyor (%80).**

## Slayt 4 · Sonuç (15 sn)
"Aynı memnuniyetle daha az fire, ve kimse eli boş dönmüyor. Veriler sentetik, ama formül ve karşılaştırma gerçek."

## Slayt 5 · Kayra için yol haritası (15 sn)
"Mevcut müşteri portalına bir modül olarak eklenir. Dört haftalık pilot için tek bir şey istiyoruz: bir kurumun son üç aylık menü ve seçim kaydı. Sonraki adım, bir gün önceki ön seçimden yarının porsiyon planını çıkarmak. Böylece termobox doğru sayıyla yola çıkar."

---

## Jüri soruları için hazır cevaplar

- **"Bu sayılar nereden geliyor?"** Sentetik bir simülasyondan. 500 çalışan var, yarısı alternatife geçiyor, 280 porsiyon hazır. Aynı kişiler iki yöntemle seçim yapıyor. Karşılaştırılan yöntem sabah hesaplanan kişisel liste, yani stok ve talep dengesi olmadan. Gerçek değeri pilot ölçecek.
- **"Neden makine öğrenmesi yok?"** İlk gün veri yok. Şeffaf bir formül mutfak şefinin güvenini kazanır. Pilotta biriken seçim verisiyle tercih ve talep tahmini makine öğrenmesine geçer. Formüldeki ağırlıklar da veriden öğrenilir.
- **"Yeni çalışan ne olacak?"** Bölüm ortalamasıyla başlar. "İstemem" sebepleri ilk haftada profili oluşturur.
- **"Herkes aynı yemeği isterse?"** Talep dengesi tam bunun için var. Kalan porsiyon azaldıkça o yemeğin puanı düşer, tükenen yemek listede hiç görünmez.
- **"Organizatörün ekranından farkı ne?"** O ekranda tek bir kişi için sabit bir öneri var. Menü Şefi ise 500 kişinin toplam talebini dengeliyor, mutfak paneli var, her öneri gerekçesiyle geliyor ve sistem öğreniyor.
- **"Maliyet mi, memnuniyet mi?"** Bunu Kayra seçer. Hazır ayarlar var (Dengeli, Maliyet odaklı, Memnuniyet odaklı), kaydırıcıyla canlı değiştirilebiliyor.
- **"Entegrasyon?"** Girdi olarak günlük menü, yemek kartı (maliyet, alerjen, grup) ve hazırlanan porsiyon yeterli. Çıktı, sıralı liste ve porsiyon tahmini. Müşteri portalına bir API ile bağlanır.
