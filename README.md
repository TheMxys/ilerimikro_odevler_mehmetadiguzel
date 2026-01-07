Mehmet ADIGÜZEL - G200100082
# TM4C123GH6PM – LCD, UART ve ADC Uygulamaları (Ödev Derlemesi)

Bu repo, TM4C123GH6PM (Tiva C) mikrodenetleyicisi kullanılarak yapılan LCD, UART (seri port) ve ADC (analog-dijital çevirici) uygulamalarını içeren ödevleri kapsamaktadır.  
Ödevler adım adım ilerleyerek hem donanım hem de yazılım tarafında temel–orta seviye mikrodenetleyici kullanımını öğretmeyi amaçlar.

---

## Kullanılan Donanımlar

- **TM4C123GH6PM (Tiva C LaunchPad)**
- **16x2 LCD (HD44780 uyumlu, 4-bit mod)**
- **10kΩ Potansiyometre**
- USB kablo (debug + virtual COM port)
- PC (Code Composer Studio + Tera Term)

---

## Ortak Bağlantılar

### LCD Bağlantıları (4-bit mod – Port B)

| LCD Pin | TM4C123 |
|-------|--------|
| RS | PB0 |
| E  | PB1 |
| D4 | PB4 |
| D5 | PB5 |
| D6 | PB6 |
| D7 | PB7 |
| VSS | GND |
| VDD | 3.3V / 5V |
| V0 | Kontrast potu |

---

### UART Bağlantıları (PC ile haberleşme)

| UART | TM4C123 |
|----|--------|
| RX | PA0 |
| TX | PA1 |

- UART0 kullanılmıştır
- Baud Rate: **115200**
- PC tarafında **Tera Term** ile haberleşme yapılmıştır

---

### ADC (Potansiyometre) Bağlantısı

- Potansiyometre değeri: **10kΩ**
- Orta bacak (wiper): **PE2 (AIN1)**
- Diğer uçlar: **3.3V ve GND**

---

# Ödev 1 – LCD Üzerine Harf Yazdırma

## Amaç
LCD’nin doğru şekilde başlatılması ve ekrana tek bir karakter veya kısa metin yazdırılması.

## İçerik
- LCD 4-bit modda çalıştırıldı
- LCD init sırası uygulandı
- İstenen satır ve sütuna imleç götürüldü
- Tek karakter yazdırıldı

## Kazanımlar
- LCD kontrol sinyallerinin (RS, E, D4–D7) kullanımı
- LCD komutları ve veri gönderme farkı
- LCD init sırasının önemi

---

# Ödev 2 – PC Üzerinden Saat Alıp LCD’ye Yazdırma (UART → LCD)

## Amaç
Bilgisayardan seri port üzerinden gönderilen saat bilgisinin TM4C tarafından alınıp LCD’de gösterilmesi.

## İçerik
- UART0 başlatıldı
- PC’den seri veri alındı
- Gelen saat bilgisi ayrıştırıldı
- Timer kullanılarak saniyelik artış sağlandı
- LCD’nin belirli köşesinde saat sürekli güncellendi

## Kazanımlar
- UART seri haberleşme
- PC ↔ mikrodenetleyici veri alışverişi
- Timer ve kesme mantığı
- LCD’de dinamik veri güncelleme

---

# Ödev 3 – LCD Üzerinden Analog Veri Okuma (ADC → LCD)

## Amaç
Potansiyometreden analog veri okuyarak bu değeri LCD üzerinde göstermek.

## İçerik
- ADC0 kullanıldı
- PE2 (AIN1) üzerinden pot değeri okundu
- ADC ham değeri (0–4095) elde edildi
- Okunan değer LCD’ye yazdırıldı

## Kazanımlar
- ADC konfigürasyonu
- Analog–dijital dönüşüm mantığı
- Sensör benzeri analog girişlerin okunması
- LCD’de sayısal veri gösterimi

---

# Ödev 4 – PC Üzerinden Analog Veri Okuma (ADC → UART)

## Amaç
Potansiyometreden okunan analog değerin PC’ye seri port üzerinden gönderilmesi.

## İçerik
- ADC ile pot değeri okundu (0–4095)
- Okunan değer 10k pot için **0–10000 ohm** aralığına map edildi
- Terminale aşağıdaki formatta gönderildi:

Direnc Degeri= XXXX ohm

yaml
Kodu kopyala

- Veri sürekli ve stabil şekilde akıtıldı

## Kazanımlar
- ADC + UART birlikte kullanımı
- Mapping (ölçekleme) işlemi
- PC tarafında gerçek zamanlı veri izleme
- Debug sırasında stack / performans problemlerinin fark edilmesi

---

## Önemli Notlar

- ADC 12-bit olduğu için **maksimum değer 4095**’tir
- Float ve `snprintf` gibi fonksiyonlar stack taşmasına yol açabileceğinden dikkatli kullanılmıştır
- UART haberleşmede doğru COM port ve baud rate seçimi kritiktir
- Debug modunda program duruyorsa **Resume (F8)** yapılmalıdır

---

## Kullanılan Yazılımlar

- **Code Composer Studio (CCS)**
- **TivaWare**
- **Tera Term** (PC–UART haberleşmesi için)

---

## Sonuç

Bu ödevler sayesinde:
- LCD kontrolü
- UART seri haberleşme
- ADC analog okuma
- PC ↔ mikrodenetleyici etkileşimi  

konularında uygulamalı ve bütüncül bir çalışma yapılmıştır.
