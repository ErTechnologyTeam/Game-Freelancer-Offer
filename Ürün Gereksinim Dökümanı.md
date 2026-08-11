# Ürün Gereksinim Dokümanı (PRD)

**Proje Adı:** Çıbık Mobil Uygulaması - Sanal Bitki Simülasyonu
**Doküman Sürümü:** 1.0
**Şirket:** Er Technology
**Geliştirme Ortamı:** React Native & Rive

---

## 1. Proje Özeti ve Vizyon

"Çıbık" mobil uygulamasında yer alacak sanal bitki simülasyonu, kullanıcıların tohumdan bitki yetiştirip, düzenli bakım yaparak bitkiyi tamamen büyütmesini (ve bahçeye aktarmasını) amaçlayan bir oyunlaştırma (gamification) modülüdür.
Sistem, klasik "Pou" oyununun oda-ihtiyaç döngüsünü temel alır. Temel bakım ihtiyaçları (Sulama, Gübreleme, İlaçlama) üç farklı oda konsepti üzerinden gerçekleştirilecektir.

## 2. Mimari Yapı (Kritik Gereksinim)

Proje performansı ve UI (Kullanıcı Arayüzü) entegrasyonu için 3 katmanlı (3-Layer) mimari kullanılacaktır:

1. **Alt Katman (1. Rive Dosyası):** Arkaplan görselleri, oda tasarımları ve hava durumu animasyonları.
2. **Orta Katman (React Native):** UI elemanları (Mağaza butonu, para miktarı göstergesi, menüler).
3. **Üst Katman (2. Rive Dosyası):** Etkileşimli bitki karakteri, aksiyon animasyonları (sulama, gübreleme, ilaçlama) ve kötü senaryo durumları (böceklenme, solma).

## 3. Görsel Sanat Yönetimi (Art Direction)

* **Stil:** %100 Flat Vector Illustration (Düz Vektör).
* **Renk Paleti:** Canlı ancak göz yormayan, pastel/mat tonlar. Bitki (odak noktası) arkaplandan net bir şekilde ayrışmalıdır.
* **Yasaklı Teknikler:** Kesinlikle **KULLANILMAYACAK** özellikler: Drop shadow (gölge), gradient (renk geçişi), inner/outer glow (parlama), bevel/emboss (kabartma), blur (bulanıklık) ve 3D perspektif.
* **Form:** Tüm objeler, arayüz elemanları ve çizim hatları yumuşak ve yuvarlatılmış (soft/rounded) olmalıdır. Keskin köşeler kullanılmamalıdır.

## 4. Rive Animasyon ve State Machine Gereksinimleri

### 4.1 Anatomik Modülerlik ve Master Rig Sistemi

Oyuna zamanla onlarca farklı bitki eklenecektir. Her bitkinin anatomisi farklıdır (Sadece yaprak, çiçekli, meyveli, dalsız vb.).

* **Gereksinim:** Her bitki için yeni bir Rive dosyası **oluşturulmayacaktır**.
* **Çözüm:** Tüm olası parçaları (çiçek, meyve, dal, yaprak) barındıran esnek bir "Master Rig" (Ana İskelet) kurgulanacak, kodlama tarafında Boolean değerler ile gereksiz parçalar gizlenerek yeni bitki görselleri (Skin) bu sisteme entegre edilecektir.

### 4.2 State Machine Girdileri (Inputs)

React Native üzerinden Rive State Machine'e gönderilecek parametreler birebir aşağıdaki isimlendirmelerle (camelCase) tanımlanmalıdır:

**A. Sayısal Girdiler (Number Inputs):**

* `growthLevel` (0 - 100): Tohum ekiminden başlar, %100'e kadar bitkinin kademeli büyümesini kontrol eder.
* `weatherType`: (0 = Açık, 1 = Yağmurlu, 2 = Bulutlu, 3 = Karlı). Gündüz/gece döngüsünden bağımsız çalışmalıdır.

**B. Durum Kontrol Girdileri (Boolean Inputs - Kötü Senaryolar):**

* `isThirsty`: *True* olduğunda büyüme durur, yapraklar solar ve aşağı sarkar.
* `needsFertilizer`: *True* olduğunda büyüme durur, yapraklarda hafif sararma efekti/animasyonu başlar.
* `hasBugs`: *True* olduğunda büyüme durur, bitki üzerinde gezinen küçük böcek animasyonları başlar.

**C. Anatomik Kontrol Girdileri (Boolean Inputs - Master Rig İçin):**

* `showFlowers`: Çiçekleri göster/gizle.
* `showFruits`: Meyveleri göster/gizle.
* `showBranches`: Dalları göster/gizle.

**D. Aksiyon Tetikleyicileri (Triggers):**

* `plantSeed`: Tohumun saksıya ekilme animasyonu.
* `waterPlant`: Sulama kabından su dökülme animasyonu.
* `fertilizePlant`: Gübre dökülme/uygulanma animasyonu.
* `applyPesticide`: İlaç sıkılma animasyonu.

## 5. Odalar ve Arkaplan Tasarımları

* **Sulama Odası (Açık Hava):** Pastel bir gökyüzü, yeşillik ve ahşap/toprak zemin.
* **Gübreleme Odası (Atölye):** Ahşap tonlar, alet edevat duvarı, çalışma tezgahı.
* **İlaçlama Odası (Laboratuvar):** Steril bir his, buz mavisi/beyaz tonlar, cam şişeler ve temiz bir tezgah.
*(Not: Her üç odada da bitkinin bulunduğu saksının (odak noktasının) konumu ekranda pikseli pikseline aynı yerde olmalıdır).*

## 6. Kabul Kriterleri (Acceptance Criteria)

İşin "Tamamlandı" statüsüne geçmesi için aşağıdaki şartların sağlanması zorunludur:

1. Rive animasyonları mobil cihazlarda (iOS ve Android) kasma yapmadan stabil **60 FPS**'de çalışmalıdır.
2. State Machine yapılandırması eksiksiz olmalı, React Native ortamında gönderilen bir Trigger (örn: `waterPlant`) anında, hatasız tepki vermelidir.
3. Tasarım standartları dışına (gölge, gradient kullanımı) kesinlikle çıkılmamalıdır.
4. Master Rig sistemi modüler olmalı, yeni bir bitki görseli (asset) sisteme dışarıdan (React Native üzerinden veya Rive arayüzünden) eklendiğinde animasyonlar kırılmamalıdır.

## 7. Kapsam Dışı (Out of Scope)

Aşağıdaki maddeler bu projenin (ve freelancer'ın görevinin) **kapsamı dışındadır**:

* React Native kodlamasının yapılması.
* Oyun içi mağaza, para sistemi ve Minigame ekranlarının tasarlanması (Bunlar React Native üzerinde bizler tarafından UI elemanları olarak kodlanacaktır).
* Ses efektleri ve müzik entegrasyonu.