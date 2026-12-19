# Menü Şefi

DevFest Bursa 2026 ideathonu, Soru 2 (Kayra Yemek): alternatif menüleri geçmiş tercih, günlük menü uyumu, maliyet ve talep dengesine göre akıllı ve dinamik hazırlamak.

- `index.html`: canlı demo (çalışan ekranı + mutfak paneli + 500 çalışan simülasyonu)
- `sunum.html`: 5 slayt (ok tuşlarıyla)
- `SUNUM.md`: konuşma metni ve jüri soruları

Yöntem: **Ele** (tekrar, menü çakışması, alerji/diyet/helal) → **Puanla** (`w₁·Tercih + w₂·Uyum + w₃·Maliyet + w₄·Talep dengesi`) → **Dengele** (her seçimde kalan porsiyon güncellenir) → **Öğren** ("istemem" sebebi).

Tüm veriler sentetiktir. Kurulum gerektirmez: dosyayı tarayıcıda açmanız yeterli.

---

# Koloni (servis/)

DevFest Bursa 2026 ideathonu, akıllı servis rotaları: personel servis güzergâhlarını kapasite, toplam mesafe, yolculuk süresi ve durak sırasına göre kurmak ve adres değişikliklerine dinamik uyum sağlamak.

- `servis/index.html`: canlı demo (karınca kolonisi + 2-opt + durak taşıma; haritaya tıklayınca yeni adres eklenir)
- `servis/sunum.html`: 5 slayt
- `servis/SUNUM.md`: konuşma metni ve jüri soruları

Yöntem: MAX-MIN karınca sistemi. Adres değişince yeni durak hemen en ucuz yere eklenir, koloni eski feromon hafızasıyla devam eder. Harita © OpenStreetMap katkıcıları (ODbL), adresler sentetiktir.
