# Ürün Gereksinim Dokümanı (PRD)

**Proje Adı:** Çıbık Mobil Uygulaması - Sanal Bitki Simülasyonu  
**Doküman Sürümü:** 2.1 (MVP Fazı)  
**Şirket:** Er Technology  
**Geliştirme Ortamı:** React Native & Rive

## 1. Proje Özeti ve MVP Stratejisi

"Çıbık" mobil uygulamasında yer alacak sanal bitki simülasyonu, kullanıcıların tohumdan bitki yetiştirip, düzenli bakım yaparak bitkiyi tamamen büyütmesini amaçlayan bir oyunlaştırma (gamification) modülüdür. Sistem, klasik "Pou" oyununun mekaniklerini temel alır ancak bakımlar (Sulama, Gübreleme, İlaçlama) farklı "sahneler" (scenes) üzerinden gerçekleştirilecektir.

### İkili Rig MVP Stratejisi

Veritabanımızdaki 94 bitkinin tamamını tek bir devasa iskelete (Universal Master Rig) sığdırmaya çalışmak performans sorunlarına yol açacaktır. Bu nedenle MVP fazı için **2 farklı Şablon İskelet (Archetype Rig)** kurgulanacaktır:

1. Dik gövdeli/yapraklı bitkiler.
2. Rozet/Kaktüs formlu bitkiler.

> **Mevcut Proje Kapsamı (Önemli):** Animatör, bu projede **her iki şablon iskeletin de mekanik kurgusunu ve Rive State Machine altyapısını** kurmakla yükümlüdür.

- **1. Şablon İskelet (Dik/Yapraklı):** Production (canlıya çıkacak) seviyesinde, detaylı ve %100 flat vector kurallarına uygun olarak tasarlanacaktır.
- **2. Şablon İskelet (Rozet/Kaktüs):** Detaylı bir tasarıma gerek yoktur. Sadece mekaniklerin (büyüme, solma vb.) ve iskeletin sorunsuz çalıştığını kanıtlayan temel/basit bir prototip (proof of concept) çizimi olması yeterlidir. İlerleyen süreçlerde bu iki ana iskelet üzerindeki renk ve desenler kod tarafında değiştirilerek (Reskinning) varyasyonlar yaratılacaktır.

---

## 2. 3-Katmanlı Mimari (Kritik Gereksinim)

Projenin teknik kalbi, render performansını maksimize etmek ve karmaşıklığı önlemek için kurgulanan **3 Katmanlı (3-Layer) Mimari**'dir.

Rive animatörünün ana odak noktası **SADECE Orta Katman ve Alt Katmandaki sahne geçişleri** olacaktır.

### Alt Katman — Arkaplan Sahneleri

Rive içinde bulunacak **3 ayrı sahneyi (Açık Hava, Atölye, Laboratuvar)** kapsar.

#### Tasarım Beklentisi

Animatörün bu sahnelerin tasarımı için kafa yormasına, sıfırdan çizim yapmasına gerek yoktur. İnternetteki ücretsiz, hazır (stock) vektör/SVG kütüphanelerinden basit görseller alınıp kullanılabilir.

**Örnekler:**

- Gökyüzü ve çimen bloğu
- Ahşap bir masa
- vb.

#### Teknik Beklenti (Çok Önemli)

Bu katmandaki asıl iş tasarım değil, **sahneler arası geçişlerin (transition) kusursuz olmasıdır.**

Açık Hava'dan Atölye'ye geçerken State Machine üzerinden tetiklenen geçiş (kaydırma/fade vb.) son derece akıcı (smooth) ve hatasız olmalıdır.

### Orta Katman — Asıl İş / Çekirdek Rive Dosyası

Rive animatörünün asıl sihrini konuşturacağı yer burasıdır.

Bu katmanın arkaplanı şeffaftır (transparent) ve ekranda sadece şunlar bulunur:

- Bitki
- Böcekler
- Sulama İbriği
- Gübre Paketi
- İlaç Spreyi

Tüm interaktif animasyonlar bu objeler etrafında döner.

### Üst Katman — UI / React Native

Su/Gübre ihtiyaç barları, mağaza butonları, menüler ve oyun içi UI elemanlarıdır.

**Tamamen React Native tarafında kodlanacaktır. Rive dosyasına hiçbir UI elemanı çizilmeyecektir.**

---

## 3. Görsel Sanat Yönetimi (Art Direction)

### Stil

**%100 Flat Vector Illustration (Düz Vektör).**

Sadece 1. Şablon İskelet ve aksiyon objeleri (ibrik, sprey vb.) için bu kalite aranacaktır.

Referans amacıyla PNG formatında yapay zeka çıktıları iletilecektir ancak animatör bunları Rive içerisinde **temiz vektör objeleri (Shape)** olarak yeniden çizmek zorundadır.

### Renk Paleti

Canlı ancak göz yormayan, pastel/mat tonlar.

### Yasaklı Teknikler

Aşağıdaki teknikler **KESİNLİKLE KULLANILMAYACAKTIR:**

- Drop shadow (gölge)
- Gradient (renk geçişi)
- Inner/outer glow (parlama)
- 3D perspektif

### Form

Tüm objeler ve çizim hatları yumuşak ve yuvarlatılmış (soft/rounded) köşelere sahip olmalıdır.

---

## 4. Rive Animasyon ve State Machine Gereksinimleri

React Native üzerinden Rive State Machine'e gönderilecek parametreler birebir aşağıdaki isimlendirmelerle (camelCase) tanımlanmalıdır.

### 4.1 Büyüme ve Durum (State) Parametreleri

#### `growthLevel`

**Tip:** Number  
**Aralık:** `0 - 100`

Tohum ekiminden başlar, %100'e kadar bitkinin sürekli (continuous) büyümesini kontrol eder.

#### `sceneIndex`

**Tip:** Number  
**Değerler:** `0, 1, 2`

Alt katmandaki 3 farklı sahne (Açık Hava, Atölye, Laboratuvar) arasındaki kusursuz ve akıcı (smooth) geçişleri yönetir.

#### `bugSeverity`

**Tip:** Number  
**Aralık:** `0 - 3`

React Native tarafındaki oyun mantığı tarafından hesaplanır. Değere göre bitki üzerinde beliren küçük vektör böceklerin sayısını ve hareketliliğini kontrol eder.

### 4.2 Kötü Senaryo (Bad States) Girdileri (Boolean)

#### `isThirsty`

`True` olduğunda bitkinin formunda solma ve aşağı sarkma (drooping) başlar.

#### `needsFertilizer`

`True` olduğunda büyüme durur, yapraklarda hafif sararma/renk değişimi efekti başlar.

### 4.3 Keskin Dönüşüm Tetikleyicileri (Triggers)

`growthLevel` yüzdesi pürüzsüz büyümeyi sağlarken, anatomik olarak ani gelişen olaylar için ekstra Trigger'lar kullanılacaktır.

#### `sproutTransition`

Tohum formundan (toprak altı) filiz formuna (toprak üstü) geçiş tetikleyicisidir.

**Örnek:** Büyüme %10'a ulaştığında RN tarafından ateşlenir.

#### `openFlowers`

Çiçeklerin veya meyvelerin aniden/animasyonlu şekilde patlayarak açması için kullanılır.

**Örnek:** Büyüme %70'e ulaştığında RN tarafından ateşlenir.

### 4.4 Etkileşim ve İyileşme Animasyonları (Core Actions)

#### `waterPlant`

**Sahne:** Açık Hava

- Sulama ibriği ekranın altından belirir.
- Bitkiye su döker.
- Ardından kaybolur.
- Eğer bitki `isThirsty` (solmuş) durumundaysa, su döküldükten sonra **yavaşça toparlanarak sağlıklı, dik formuna geri döner.**

#### `fertilizePlant`

**Sahne:** Atölye

- Gübre paketi belirir.
- Toprağa uygulanır.
- Ardından kaybolur.
- Eğer bitki `needsFertilizer` (sararmış) durumundaysa, **yavaşça eski sağlıklı yeşil rengine döner.**

#### `applyPesticide`

**Sahne:** Laboratuvar

- Sprey şişesi belirir.
- Otomatik olarak bitkinin hizasına yükselir.
- Püskürtme animasyonu yapar.
- Sprey sıkıldığında bitki üzerindeki **böcekler bitkiden koparak ekranın aşağısına doğru patır patır düşer.**

---

## 5. Sahneler (Scenes) ve Arkaplan Temaları (Alt Katman Özeti)

Animatörün dışarıdan hazır SVG kullanmakta özgür olduğu 3 sahne teması bulunmaktadır.

### 1. Açık Hava (Sulama Sahnesi)

- Mavi gökyüzü
- Yeşil çimen

### 2. Atölye (Gübreleme Sahnesi)

- Kahverengi ağırlıklı
- Ahşap masa temalı iç mekan

### 3. Laboratuvar (İlaçlama Sahnesi)

- Buz mavisi/beyaz
- Temiz ve steril arka plan

> **Not:** Bitkinin ve saksının ekrandaki X/Y koordinatı her üç sahnede de sabit kalmalıdır. Asıl odak noktası bu sahneler arasındaki akıcı geçiştir.

---

## 6. Kabul Kriterleri (Acceptance Criteria)

1. Animasyonlar ve sahne geçişleri (transitions) mobil cihazlarda (iOS/Android) stabil **60 FPS**'de çalışmalıdır.

2. Animatör, State Machine üzerinde senaryoların test edilebileceği temiz bir kurgu sunmalıdır.

   **Örnekler:**
   - `sceneIndex` değiştirildiğinde geçişlerin pürüzsüz çalışması
   - `waterPlant` tetiklendiğinde ve `isThirsty` false'a çekildiğinde bitkinin solukluktan kurtulması

3. **1. Şablon (Dik/Yapraklı):** Production kalitesinde olmalıdır.

4. **2. Şablon (Rozet/Kaktüs):** Tamamen mekanik çalışan bir prototip kalitesinde olmalıdır.

5. Çıktılar `.rev` (kaynak) dosyalarıyla birlikte **ticari hakları devredilecek şekilde eksiksiz teslim edilmelidir.**

---

## 7. Kapsam Dışı (Out of Scope)

- Sahneler (Arkaplanlar) için sıfırdan detaylı, özgün illustrasyon çizilmesi.
- React Native oyun mantığının (zamanlayıcılar, böcek üreme matematiği vb.) kodlanması.
- İhtiyaç barları (Su/Gübre), butonlar veya UI arayüzlerinin Rive içerisine çizilmesi.
