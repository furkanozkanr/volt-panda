<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=240&color=0:0b0614,50:2a1056,100:7c3aed&text=VOLT%20PANDA&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=Volt%20City%20%E2%80%A2%203D%20Mobil%20Web%20Oyunu&descSize=20&descAlignY=60&descColor=c4a1ee&animation=fadeIn" alt="VOLT PANDA" width="100%">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=C58BFF&center=true&vCenter=true&width=700&height=40&lines=%E2%9A%A1%20Volt%20City%27nin%20elektrikli%20pandas%C4%B1%20%E2%9A%A1;G%C3%BCnd%C3%BCz%20%C5%9Fehir%20%C2%B7%20%C4%B0nsan%20NPC%27ler%20%C2%B7%20Park%20halindeki%20arabalar;Mor%20elektrik%20a%C4%9F%C4%B1%20%C2%B7%20Holografik%20tarama;Android%27de%20taray%C4%B1c%C4%B1dan%20oyna" alt="VOLT PANDA - Volt City'nin elektrikli pandası">

<br>

![Three.js](https://img.shields.io/badge/Three.js-r128-7c3aed?style=for-the-badge&logo=three.js&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Mobil%20Web-5de1ff?style=for-the-badge&logo=android&logoColor=white)
![Deploy](https://img.shields.io/badge/Deploy-Vercel-111827?style=for-the-badge&logo=vercel&logoColor=white)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-b91c1c?style=for-the-badge)

</div>

---

## 📖 Hakkında

**VOLT PANDA**, Android telefonlarda tarayıcıdan oynanan, **Three.js** ile yazılmış 3D bir mobil web oyunudur.
Oyun, İstanbul mimarisinden esinlenen **Volt City** adlı özgün bir şehirde geçer. Kahramanımız; krem kürklü, koyu mor kulaklı, parlayan mor gözlü ve patilerinde elektrik taşıyan sevimli ama güçlü bir pandadır.

> 🎮 Tek dosya (`index.html`) · 🔌 Harici API/ücretli servis yok · 📱 Yatay ekran desteği

---

## ✨ Özellikler

| | Özellik | Açıklama |
|---|---|---|
| 🐼 | **Elektrikli Panda** | Krem/fildişi kürk, koyu mor kulak ve göz çevresi, parlayan mor gözler, patilerde mor şimşekler |
| 🏙️ | **Volt City** | Gündüz aydınlatması, cami ve Galata esintili yapılar, ağaçlar, park halindeki arabalar, yaya geçitleri |
| 🚶 | **İnsan NPC'ler** | Kaldırımlarda yürüyen ve meydanda duran, her biri farklı görünen insanlar |
| 🕸️ | **Mor Elektrik Ağı** | Pandanın baktığı yöne fırlattığı 3D elektrik ağı; isabet alan hedef **3,5 saniye** mor elektrik kafesinde donar |
| 🔍 | **Holografik Tarama** | Mor-mavi tarama ışını, hedef üzerinde holografik çerçeve ve canlı analiz paneli |
| 🪂 | **Elektrikli Süzülme** | Havada enerji harcayarak süzülme |
| 📱 | **Mobil Öncelikli** | Dokunmatik joystick, büyük düğmeler, otomatik performans ayarı |

---

## 🎛️ Kontroller

### 📱 Mobil (yatay ekran)

```text
┌──────────────────────────────────────────────────────────────┐
│ ⚡ ENERJİ ▓▓▓▓▓▓▓░░                      ┌──────────────────┐ │
│                                          │  TARAMA PANELİ   │ │
│        (ekranı sürükle = kamera)         └──────────────────┘ │
│                                                              │
│                                          [TARA]  [ ⚡AĞ ]     │
│                                                   [KOŞ]      │
│   ╭───────╮                              [SÜZÜL]  [ZIPLA]    │
│   │  (●)  │  ← joystick                                      │
│   ╰───────╯                                                  │
└──────────────────────────────────────────────────────────────┘
```

### ⌨️ Masaüstü

| Tuş | İşlev |
|:---:|---|
| `W` `A` `S` `D` / Oklar | Hareket |
| `Shift` | Koşma |
| `Space` | Zıplama |
| `E` | Elektrikle süzülme (havada basılı tut) |
| `F` | ⚡ Elektrik ağı fırlat |
| `Q` | 🔍 Holografik tarama |
| Fare sürükle / tekerlek | Kamera / yakınlaştırma |

---

## 🧠 Sistemler

```mermaid
flowchart LR
    A[📱 Dokunma / ⌨️ Klavye] --> B[Girdi Yöneticisi]
    B --> C[Panda Fiziği<br/>yürü · koş · zıpla · süzül]
    B --> D[⚡ Elektrik Ağı]
    B --> E[🔍 Holografik Tarama]
    C --> F[Takip Kamerası]
    D --> G[İnsan NPC'ler<br/>3,5 sn donma]
    E --> G
    E --> H[Analiz Paneli]
    C --> I[Three.js Renderer]
    D --> I
    E --> I
    G --> I
    F --> I
```

| Sistem | Ayrıntı |
|---|---|
| ⚡ **Elektrik Ağı** | Bekleme süresi 1,2 sn · hızlı dokunuşlarda güvenli · hedef kilitlenmesi hafif, ani dönüş yok |
| 🔍 **Tarama** | Menzil 20 m · bekleme 2,5 sn · tek dokunuşla çalışır · mesafe ve durum canlı güncellenir |
| 🚀 **Performans** | Piksel oranı sınırı, düşük FPS'te otomatik çözünürlük azaltma, instanced ağaç/araba çizimi |

---

## 🚀 Kurulum ve Çalıştırma

### Yerelde

```bash
# Proje klasöründe, ikisinden biri:
npx serve
python -m http.server 8000
```

Tarayıcıda `http://localhost:8000` adresini aç. Telefonda denemek için aynı Wi-Fi ağında `http://BİLGİSAYAR_IP:8000` adresini Chrome'da aç ve telefonu yatay çevir.

### Vercel

1. Proje dosyalarını bir GitHub deposuna yükle.
2. [vercel.com](https://vercel.com) → **Add New Project** → depoyu seç.
3. Framework Preset: **Other** · Build komutu gerekmez → **Deploy**.

> ℹ️ Three.js (r128) CDN üzerinden yüklenir; ilk açılışta internet bağlantısı gerekir.

---

## 🗂️ Proje Yapısı

```text
volt-panda/
├── index.html        # Oyunun tamamı (HTML + CSS + JavaScript)
├── README.md         # Bu dosya
├── LICENSE           # Telif / lisans metni
├── assets/
│   └── banner.svg    # Yedek banner (README artık harici banner kullanır); görseller, modeller, sesler burada toplanır
├── docs/             # Ek notlar ve belgeler (otomatik)
├── arsiv/            # Yüklenen zip dosyaları (otomatik)
└── .github/
    └── workflows/
        └── duzenle.yml   # Kökteki dosyaları otomatik klasörlere ayırır
```

---

## 🛠️ Teknolojiler

![HTML5](https://img.shields.io/badge/HTML5-e34f26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl&logoColor=white)

---

## 🔭 Fikirler (planlanan değil, olası)

- [ ] Panda için gerçek 3D (GLB) model
- [ ] Ses ve müzik
- [ ] Hareketli trafik
- [ ] Görev sistemi

---

## ⚖️ Lisans ve Telif Hakkı

<div align="center">

### © 2026 Furkan Özkan — Tüm Hakları Saklıdır

</div>

Bu proje, kaynak kodu, tasarımı, karakterleri, görselleri ve içeriğiyle birlikte **Furkan Özkan'a aittir**.
Eser sahibinin **önceden verilmiş yazılı izni olmadan**; kopyalanamaz, çoğaltılamaz, değiştirilemez, dağıtılamaz, yeniden yayımlanamaz, barındırılamaz, satılamaz, türev eser üretilemez ve ticari ya da kişisel hiçbir projede kullanılamaz.

Bu depoyu veya oyunu görüntüleyebiliyor olmanız size herhangi bir kullanım hakkı vermez. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.

**İzin talepleri için** eser sahibi Furkan Özkan ile iletişime geçin.

> **Üçüncü taraf:** Three.js, kendi MIT lisansına tabidir; bu telif beyanı onu kapsamaz.

---

<div align="center">

⚡ **VOLT PANDA** · Volt City · © 2026 Furkan Özkan ⚡

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=120&color=0:0b0614,50:2a1056,100:7c3aed" alt="" width="100%">

</div>
