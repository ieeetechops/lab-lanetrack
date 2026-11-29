# Yapılacaklar — LaneTrack

Bu liste senin yol haritan. Maddeleri sırayla tamamla; her bitirdiğin maddeyi aynı PR içinde `[x]` olarak işaretle. Bir maddeyi anlamadıysan önce araştır, sonra mentoruna sor.

> **Kural:** Bu listede "araştır" yazan yerlerde kimse sana cevabı hazır vermeyecek. Kaynakları bul, oku ve kendi cümlelerinle yaz. Kopyala-yapıştır kabul edilmez.

## 1. Öğren ve yaz

Aşağıdaki kavramları araştır ve `docs/kavramlar.md` dosyasında **kendi cümlelerinle**, her birine bir örnek vererek açıkla.

- [ ] **ADR** (Architecture Decision Record) nedir, neden yazılır, ne zaman yazılır?
- [ ] **WP** (Work Package / iş paketi) nedir? Bir proje iş paketlerine nasıl bölünür?
- [ ] **README, CHANGELOG, CONTRIBUTING, LICENSE** dosyaları ne işe yarar?
- [ ] **Baseline** ve **MVP** ne demek?
- [ ] Bir projede hangi dokümantasyon türleri olur? (kullanıcı belgesi, teknik belge, karar kaydı, rapor...)
- [ ] Araştırma projelerinde **veri kartı** ve **model kartı** nedir?
- [ ] Git'te **dal (branch), commit, pull request ve kod incelemesi** nasıl çalışır?

Okuman gereken Project Lab belgeleri:

- [ ] [Project Lab README](https://github.com/ieeetechops/project-lab/blob/main/README.md)
- [ ] [Yaşam döngüsü ve kapılar](https://github.com/ieeetechops/project-lab/blob/main/docs/lifecycle.md)
- [ ] [Proje deposu standartları](https://github.com/ieeetechops/project-lab/blob/main/docs/project-standards.md) (özellikle "Araştırma / ML projeleri" bölümü)
- [ ] [Araştırma dürüstlüğü kuralları](https://github.com/ieeetechops/project-lab/blob/main/docs/research-integrity.md)
- [ ] [Çalışma ritmi](https://github.com/ieeetechops/project-lab/blob/main/docs/cadence.md)
- [ ] [Lisans ve sahiplik](https://github.com/ieeetechops/project-lab/blob/main/docs/ip-and-licensing.md)
- [ ] Örnek katalog sayfaları: [DocScan](https://github.com/ieeetechops/project-lab/blob/main/catalog/projects/41-docscan.md), [RobustVision](https://github.com/ieeetechops/project-lab/blob/main/catalog/projects/43-robustvision.md)

## 2. Depoyu kur

Depo şu an boş. [Proje deposu standartlarına](https://github.com/ieeetechops/project-lab/blob/main/docs/project-standards.md) bakarak iskeleti kendin oluştur.

- [ ] Lisans seç ve `LICENSE` dosyasını ekle. Hangi lisansı neden seçtiğini PR açıklamasına yaz.
- [ ] Python için bir `.gitignore` ekle. Veri kümesi ve model dosyalarının depoya girmediğinden emin ol.
- [ ] `CHANGELOG.md` ve kısa bir `CONTRIBUTING.md` yaz.
- [ ] `docs/` klasör yapısını standarttaki gibi oluştur (`adr/`, `reports/` dahil).
- [ ] README'yi [proje README şablonuna](https://github.com/ieeetechops/project-lab/blob/main/templates/project-readme.md) göre güncelle ve kendini Ekip tablosuna ekle.

## 3. Projeyi tanımla ve öner (K0)

Bu proje katalogda olmadığı için tanımı sen yazacaksın.

- [ ] [Katalog sayfası şablonunu](https://github.com/ieeetechops/project-lab/blob/main/catalog/projects/_template.md) kullanarak `docs/proje-tanimi.md` yaz: basitçe anlatım, problem, ne geliştirilecek, **araştırma sorusu**, deney tasarımı, başarı ölçütleri, teknik terimler, 14 haftalık plan.
- [ ] Projeyi **iş paketlerine (WP)** böl ve `docs/work-packages.md` dosyasına yaz. Her iş paketi için: amaç, çıktı, tahmini süre, neye bağımlı olduğu ve "bitti" sayılma ölçütü.
- [ ] [Project Brief](https://github.com/ieeetechops/project-lab/blob/main/templates/project-brief.md) şablonunu doldur.
- [ ] Brief ile [proje önerisi issue'su](https://github.com/ieeetechops/project-lab/issues/new?template=project-proposal.yml) aç.

Araştırma sorusunu bulurken kendine şunları sor:

- Klasik yöntem (Canny + Hough) ile öğrenme tabanlı yöntem arasında doğruluk ve hız farkı ne kadar?
- Gece, gölge, yağmur, silik çizgi ve viraj gibi zor koşullarda hangi yöntem ne kadar bozuluyor?
- Gerçek zamanlı (ör. 30 FPS) çalışmak için ne kadar doğruluktan vazgeçmek gerekiyor?

## 4. Keşif (K1 · Hafta 1–3)

- [ ] `docs/problem.md` — problem, kimin işine yarar, kapsam dışı kalanlar (ör. "aracı sürmek kapsam dışı, sadece tespit").
- [ ] `docs/related-work.md` — şerit tespiti yöntemlerini araştır (klasik yöntemler, öğrenme tabanlı yöntemler) ve karşılaştır.
- [ ] Açık şerit veri kümelerini araştır. Her biri için **lisansını ve kullanım koşullarını** kontrol et, `docs/data-card.md` dosyasına yaz.
- [ ] **ADR-001:** Kullanacağın veri kümesi ve neden.
- [ ] **ADR-002:** Dil ve kütüphane seçimi (ör. Python + OpenCV) ve reddettiğin alternatifler.
- [ ] Klasik bir boru hattı kur: gri tonlama → bulanıklaştırma → Canny kenar bulma → ilgi bölgesi (ROI) → Hough dönüşümü. Bu senin **baseline**'ın.
- [ ] Baseline'ı seçtiğin veri kümesinde ölç: doğruluk ve FPS. Sonuçları `docs/evaluation.md` dosyasına yaz.
- [ ] Sonuçları tek komutla yeniden üreten bir betik ve en az bir otomatik test; her PR'da çalışan bir CI iş akışı (`.github/workflows/`).

## 5. Geliştirme (K2 · Hafta 4–8)

Bu aşamanın ayrıntılı görevlerini Keşif sonunda iş paketlerine göre **kendin** yazacaksın. Başlangıç noktası:

- [ ] Virajları da yakalayan gelişmiş klasik yöntem (perspektif dönüşümü + kayan pencere + polinom uydurma) (**MVP**)
- [ ] Bir videoda kareler arasında şerit takibi (titremeyi azaltma)
- [ ] Zor koşullar için ayrı test kümeleri (gece, gölge, yağmur, silik çizgi)
- [ ] Her önemli yöntem kararı için bir ADR
- [ ] Hafta 8: [ara değerlendirme](https://github.com/ieeetechops/project-lab/blob/main/templates/midterm-review.md)

## Her hafta

- [ ] Cuma 23:59'a kadar `docs/reports/hafta-NN.md` ([şablon](https://github.com/ieeetechops/project-lab/blob/main/templates/weekly-report.md))
- [ ] Deneylerini [deney günlüğüne](https://github.com/ieeetechops/project-lab/blob/main/templates/experiment-log.md) işle (`docs/experiments.md`)
- [ ] Haftalık mentor görüşmesindeki kararları rapora ekle
