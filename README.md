# LaneTrack

> Kamera görüntüsünden yol şeritlerini tespit eden ve takip eden, farklı yöntemleri doğruluk, hız ve zor koşullara dayanıklılık açısından karşılaştıran bir görüntü işleme projesi.

![IEEE Project Lab](https://img.shields.io/badge/IEEE-Project_Lab-00629B) ![Durum](https://img.shields.io/badge/Durum-Öneri-9E9E9E) ![Alan](https://img.shields.io/badge/Alan-Bilgisayarlı_Görü-C62828)

Bu depo [IEEE İKÇÜ TechOps Project Lab](https://github.com/ieeetechops/project-lab) kapsamında açıldı ve **bilerek boş bırakıldı.** Projenin kodunu, belgelerini ve depo yapısını sıfırdan sen kuracaksın.

## Proje hakkında

Araba sürerken gözün sürekli şeritleri takip eder: şeritten kaydığında fark eder, direksiyonu düzeltirsin. Sürücü destek sistemleri ve otonom araçlar bunu bir kamerayla yapmaya çalışır. Kulağa basit gelir ama gölge, gece, yağmur, silik çizgi ve virajda iş zorlaşır.

LaneTrack, yol videosundan şeritleri bulan bir sistem geliştirir. İlk adımda klasik görüntü işleme yöntemleriyle (kenar bulma, Hough dönüşümü) basit bir çözüm kurulur, sonra daha gelişmiş yöntemlerle karşılaştırılır. Araştırma kısmı şu soruya cevap arar: **hangi yöntem hangi koşulda ne kadar doğru ve ne kadar hızlı çalışıyor?**

> **Not:** Bu proje [katalogda](https://github.com/ieeetechops/project-lab/blob/main/catalog/README.md) yer almıyor, stajyerin kendi önerisi. Bu yüzden katalogdaki projelerde hazır gelen problem tanımını, araştırma sorusunu, deney tasarımını ve 14 haftalık planı **sen yazacaksın.** Nasıl bir sayfa beklendiğini görmek için katalogdaki [DocScan](https://github.com/ieeetechops/project-lab/blob/main/catalog/projects/41-docscan.md) ve [RobustVision](https://github.com/ieeetechops/project-lab/blob/main/catalog/projects/43-robustvision.md) sayfalarını örnek al.

## Nereden başlamalıyım?

1. **[TODO.md](TODO.md)** — yapılacaklar listen. Sırayla ilerle, bitirdiğin maddeyi PR ile işaretle.
2. [Katalog sayfası şablonu](https://github.com/ieeetechops/project-lab/blob/main/catalog/projects/_template.md) — proje tanımını bu yapıda yazacaksın.
3. [Proje deposu standartları](https://github.com/ieeetechops/project-lab/blob/main/docs/project-standards.md) — bu deponun sonunda neye benzemesi gerektiği.

## Çalışma kuralları

- `main` dalına doğrudan push yapılmaz. Her değişiklik ayrı bir dal ve pull request ile gelir, mentor incelemesinden sonra birleştirilir.
- Haftalık rapor her **Cuma 23:59**'a kadar yazılır. Ayrıntılar: [çalışma ritmi](https://github.com/ieeetechops/project-lab/blob/main/docs/cadence.md).
- Parola, API anahtarı ve token bu depoya **asla** girmez. Büyük veri kümeleri ve model dosyaları da depoya konmaz; nereden indirileceği yazılır.
- Kendi çektiğin yol görüntülerinde plaka ve yüz gibi kişisel veriler bulunabilir. Bu tür görüntüleri depoya koymadan önce mentoruna danış.
- Takıldığın yeri saklama. Raporda 🟡 işaretlemek ceza değil, yardım çağrısıdır.

## Ekip

| Kişi | Rol |
| --- | --- |
| *(kendini ekle)* | Proje Sahibi |
| | Mentor |

---

Bu proje [IEEE İKÇÜ TechOps Project Lab](https://github.com/ieeetechops/project-lab) kapsamında geliştirilmektedir.
