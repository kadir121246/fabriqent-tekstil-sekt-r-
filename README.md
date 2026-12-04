# Fabriqent v3 — Endüstriyel 3D Tasarım, Malzeme Reçetesi (BOM) & Tekstil Simülasyon Platformu

> **Durum:** Aktif Geliştirme Aşamasında (Bireysel Ar-Ge & Konsept Ön İzleme)  
> **Canlı Web:** [https://www.fabriqent.com](https://www.fabriqent.com)  
> **Sosyal Kanallar:** [LinkedIn](https://www.linkedin.com/in/fabriqent-%E3%85%A4-a90873453/) • [Instagram](https://www.instagram.com/fabriqent/) • [X](https://x.com/fabriqent)

> **Hukuki Durum, Marka & Gizlilik Notu:**  
> - **Bireysel Ar-Ge Statüsü:** Fabriqent, aktif bir ticari şirket operasyonu, ticari lisans satışı veya faturalandırma faaliyeti olmaksızın geliştirilmekte olan bireysel bir mühendislik Ar-Ge projesidir.  
> - **Prototip & Simülasyon Önizlemeleri:** Bu depoda yer alan Tekstil 3D ve Pastal görselleri geliştirme sürecindeki **fonksiyonel tasarım / konsept önizlemeleridir** (üçüncü taraf ticari yazılım çıktısı değildir). Metinlerde geçen fire azaltım oranları (ör. %18'e kadar hedef) bağlayıcı ticari garanti değil, **mühendislik simülasyon hedefleridir**.  
> - **Kodsuz Mimari Vitrin:** Bu depo çekirdek üretim formüllerini ve kaynak kodları içermez (**All Rights Reserved / Tüm Hakları Saklıdır** — bkz. [LICENSE](LICENSE)).

---

## 1. Problem & Vizyon
Üretim atölyeleri ve fabrikalar; müşteri ölçülerinden 3D önizlemeye, malzeme metrajına (BOM), kesim listesine ve pastal yerleşimine geçerken manuel hesap hataları, yüksek kumaş/plaka firesi ve uzun teklif süreleri yaşar. **Fabriqent**, tek bir parametrik çekirdek üzerinden ham müşteri ölçülerini **canlı 3D modellere ve sahaya hazır üretim dosyalarına** dönüştürmeyi hedefler.

![Fabriqent Ekosistem Mimarisi](images/fabriqent_ekosistem_mimarisi_diyagrami.png)

---

## 2. Teknik Mimari Özeti
- **Backend:** Sıfır harici bağımlılıklı **Python 3.12 Standart Kütüphane** sunucusu (`ThreadingHTTPServer`), SQLite veritabanı, çift dilli (TR/EN) dinamik içerik motoru.
- **Altyapı & Dağıtım:** `Docker` + `Docker Compose`, `Cloudflare` DNS/HTTPS/Tunnel entegrasyonu, çoklu alan adı ekosistemi (`fabriqent.com`, `fabriqent.online`, `fabriqent.org`).
- **Güvenlik:** Donanım kilitli cihaz lisanslama kurgusu, gizli `/admin` yayın modu, sıkı CSP (`script-src 'self'`), KVKK ve NDA uyumluluğu.

---

## 3. Platform Arayüz Görünümleri (`www.fabriqent.com`)

### Ana Sayfa & Kurumsal Vitrin
![Fabriqent Hero](images/fabriqent_01_hero.png)

### Sektör 01: Mobilya & Mutfak Sistemleri
Mutfak/dolap ölçülerinden canlı 3D onay, plaka fire optimizasyonu ve **vida adedine kadar** usta malzeme reçetesi (BOM) + CNC/DXF çıktısı.
![Mobilya Sektoru](images/fabriqent_02_mobilya_sektoru.png)

### Sektör 02: Tekstil & Konfeksiyon
3D kıyafet döküm simülasyonu, çekme payı hesaplı çoklu beden serileme, **%18'e kadar fire azaltım hedefli** pastal yerleşimi ve DXF/PLT plotter çıktısı.
![Tekstil Sektoru](images/fabriqent_03_tekstil_sektoru.png)

### Çoklu Kanal Ekosistemi (`.com` / `.online` / `.org`)
![Fabriqent Ekosistem](images/fabriqent_04_ekosistem.png)

---

## 4. Tekstil 3D & Pastal Modülü (Konsept & Prototip Önizlemeleri)

> *Not: Aşağıdaki iki görsel, geliştirme sürecindeki Tekstil CAD & Pastal arayüzlerinin fonksiyonel tasarım ve simülasyon önizlemeleridir.*

### 3D Kıyafet Döküm, Wireframe & Otomatik BOM Stüdyosu
![Tekstil 3D Simulasyon](images/fabriqent_tekstil_01_3d_simulasyon.png)

### Otomatik 2D Pastal Yerleşimi & Simülasyon Verim Hedefi
![Tekstil Pastal Yerlesim](images/fabriqent_tekstil_02_pastal_yerlesim.png)

---

*Kurucu & Sistem Mimarı: Kadir Arslanhan — Gazi Üniversitesi Bilgisayar Mühendisliği*  
*© 2026 Kadir Arslanhan — Tüm Hakları Saklıdır / All Rights Reserved*
