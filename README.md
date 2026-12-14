# GROGPT AI — Android Uygulaması

Premium karanlık temalı, Kotlin + Jetpack Compose tabanlı Android AI sohbet uygulaması.

## Özellikler (v1.0)

- **Gerçek LLM bağlantısı** (xAI Grok API)
- 3 Kişilik modu: **Kanka**, **Asistan**, **Eğlence**
- Kalıcı ayarlar (API key + kişilik) — DataStore
- Modern sohbet arayüzü (yazıyor animasyonu, kopyala, sil)
- Premium karanlık tema (#131314 / #1E1F20 + mavi-mor-turuncu)
- Android 12+ (minSdk 31)

> Görsel üretimi, dosya analizi ve sesli asistan sonraki sürümlerde eklenecektir.

---

## APK Nasıl Alınır? (GitHub Actions)

Bu projeyi **kendi GitHub hesabına** yükleyip Actions ile derleyebilirsin:

### Adımlar:

1. Yeni bir GitHub repository oluştur (örnek: `grogpt-ai`)
2. Bu klasörün **tüm içeriğini** repoya yükle (veya `git push`)
3. Repository → **Actions** sekmesine git
4. "Build GROGPT APK" workflow'unu seç → **Run workflow**
5. Build bittikten sonra **Artifacts** bölümünden `grogpt-debug-apk` dosyasını indir
6. Telefona atıp kur (Bilinmeyen kaynaklardan uygulama yüklemeye izin ver)

### Alternatif: Android Studio ile

1. Android Studio aç → **Open** → bu klasörü seç
2. `local.properties` dosyasına (otomatik oluşur) SDK yolunu koy
3. Build → Build Bundle(s) / APK(s) → Build APK(s)
4. `app/build/outputs/apk/debug/app-debug.apk` dosyasını al

---

## API Anahtarı

1. Uygulamayı aç
2. Ayarlar (dişli) ikonuna tıkla
3. xAI API key'ini gir (https://console.x.ai)
4. Kaydet

API anahtarı **APK içine gömülmez**, sadece cihazında DataStore'da saklanır.

---

## Proje Yapısı

```
GrogptAI/
├── app/
│   ├── src/main/java/com/grogpt/ai/
│   │   ├── data/          # API, model, repository
│   │   ├── ui/            # Compose ekranları + tema
│   │   ├── viewmodel/
│   │   ├── MainActivity.kt
│   │   └── GrogptApp.kt
│   └── build.gradle.kts
├── .github/workflows/build-apk.yml
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

---

## Notlar

- Derleme başarısız olursa Actions loglarını incele.
- İlk build uzun sürebilir (bağımlılık indirme).
- Release imzalı APK için ek yapılandırma gerekir (şu an debug APK üretilir).
