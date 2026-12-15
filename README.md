<div align="center">

<img src="assets/logo.png" alt="Göktürk IDE Logo" width="128" />

# GÖKTÜRK IDE 2026

**Çok Dilli, Ultra Hafif ve Sıfır Gecikmeli Modern Masaüstü Kodlama Ortamı**

[![Sürüm](https://img.shields.io/badge/S%C3%BCr%C3%BCm-v3.6.0-2563eb?style=for-the-badge)](https://github.com/KLaxx0n/gokturk-ide)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0ea5e9?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/KLaxx0n/gokturk-ide)
[![Boyut](https://img.shields.io/badge/Kurulum%20Boyutu-1.57%20MB-10b981?style=for-the-badge)](https://github.com/KLaxx0n/gokturk-ide/raw/main/Gokturk_IDE_Setup.exe)
[![Diller](https://img.shields.io/badge/Diller-QBasic%20%7C%20Python%20%7C%20Java%20%7C%20Web-f59e0b?style=for-the-badge)](https://github.com/KLaxx0n/gokturk-ide)

<br />

### [📥 Göktürk IDE Kurulum Sihirbazını İndir (`Gokturk_IDE_Setup.exe` — 1.57 MB)](https://github.com/KLaxx0n/gokturk-ide/raw/main/Gokturk_IDE_Setup.exe)

*Tek tıkla kurulum • Masaüstü & Başlat Menüsü entegrasyonu • Ağır arka plan servisleri içermez*

</div>

---

## 🚀 Göktürk IDE Nedir?

**Göktürk IDE**, gigabaytlarca disk alanı ve RAM tüketen hantal editörlere alternatif olarak geliştirilmiş; **QBasic**, **Python**, **Java** ve **Web (HTML5 / CSS3 / JavaScript)** teknolojilerini tek bir akıcı pencerede birleştiren yerel (native) bir Windows geliştirme ortamıdır.

Öğrenciler, algoritma çalışanlar, eğitmenler ve hızlı prototip geliştiren yazılımcılar için **açıldığı saniye kod yazmaya ve çalıştırmaya hazır** olacak şekilde tasarlanmıştır.

---

## ✨ Öne Çıkan Özellikler

- **⚡ Milisaniyeler İçinde Çalıştırma:** Doğrudan yerel çalışma zamanı (runtime) köprüsü sayesinde Python betiklerini **~35 ms**, Java kodlarını ise hızlandırılmış C1 derleme katmanıyla anında yürütür.
- **⌨️ Doğrudan Satır İçi Etkileşimli Konsol:** Python `input()` ve Java `Scanner(System.in)` çağrılarında ek pencere açmadan doğrudan konsol ekranının içine yazıp `Enter` ile veri gönderebilirsiniz.
- **🇹🇷 Tam UTF-8 ve Türkçe Karakter Uyumu:** Konsol girdi ve çıktılarında Türkçe karakterler (`ş, ğ, ü, ö, ç, ı, İ`) ve Unicode semboller bozulmadan işlenir.
- **🧠 VS Code Tarzı Akıllı Editör:** Otomatik HTML etiket kapatma (`<h1>` → `</h1>`), Emmet kısayolları (`! + Tab`), parantez/tırnak eşleştirme ve akıllı girintileme.
- **🌐 Anlık Çift Ekran (Split-View) Web Önizleme:** HTML, CSS ve JavaScript kodlarınızı yazarken sağ panelde **80 ms** tepki süresiyle canlı sonucu görün.
- **🔒 Sıfır Sunucu & Sıfır Port Mimarisi:** Arka planda yerel web sunucusu veya açık ağ portu oluşturmaz; tamamen yerel IPC köprüsü üzerinde güvenli çalışır.
- **💾 Otomatik Çalışma Kaydı & Çift Tema:** Yazdığınız kodlar otomatik hatırlanır; tek tuşla **Obsidian Koyu** ve **Aydınlık** tema arasında geçiş yapabilirsiniz.

---

## 🧩 Desteklenen Geliştirme Ortamları

| Ortam | Çalışma Motoru | Öne Çıkan Yetenekler |
| :--- | :--- | :--- |
| **⚡ QBasic** | Dahili 2B Grafik & Ses Motoru | Kurulum gerektirmeyen yerleşik derleyici, `SCREEN 13` grafik ve retro oyun desteği |
| **🐍 Python** | Yerel Python 3 Motoru | UTF-8 tam uyumu, canlı karakter akışı, satır içi etkileşimli `input()` terminali |
| **☕ Java** | Yerel OpenJDK (JDK 8 – 25) | Tek adımda hızlı C1 derleme/çalıştırma, canlı hata ayıklama ve `Scanner` desteği |
| **🌐 Web** | Yerleşik Chromium Render | HTML5 / CSS3 / JS canlı bölünmüş ekran önizleme, Emmet ve otomatik etiket tamamlama |

---

## 🛠️ Kurulum Rehberi

1. Yukarıdaki indirme bağlantısından **[`Gokturk_IDE_Setup.exe`](https://github.com/KLaxx0n/gokturk-ide/raw/main/Gokturk_IDE_Setup.exe)** dosyasını indirin.
2. Kurulum sihirbazını çalıştırıp **İleri → Kur** adımlarını takip edin.
3. Masaüstünüzde veya Başlat Menüsü'nde oluşan **Göktürk IDE** simgesine tıklayarak hemen kodlamaya başlayın!

> **💡 İpucu (Harici Dil Motorları):**
> - **QBasic** ve **Web (HTML/CSS/JS)** modları hiçbir ek kurulum gerektirmeden kutudan çıktığı gibi çalışır.
> - **Python** modunu kullanmak için sisteminizde [Python 3](https://www.python.org/downloads/) (*kurulumda "Add Python to PATH" işaretli*) yüklü olmalıdır.
> - **Java** modunu kullanmak için sisteminizde [OpenJDK (Adoptium)](https://adoptium.net/) yüklü olmalıdır. *(Göktürk IDE sistemdeki mevcut Python ve Java sürümlerini otomatik algılar.)*

---

## ⌨️ Klavye Kısayolları

| Kısayol | İşlev |
| :--- | :--- |
| `F5` | Aktif sekmedeki kodu derle ve çalıştır |
| `Ctrl + S` | Aktif kodu dosyaya kaydet (`.bas`, `.py`, `.java`, `.html`) |
| `Ctrl + O` | Bilgisayardan kaynak kod dosyası aç |
| `Tab` | Akıllı girintileme, HTML etiket kapatma ve Emmet tamamlama |
| `Enter` *(Konsolda)* | Çalışan programa `input()` / `Scanner` girdisi gönder |

---

## 🔐 Dosya Doğrulama (SHA-256)

İndirdiğiniz kurulum paketinin bütünlüğünü aşağıdaki SHA-256 özeti ile doğrulayabilirsiniz:

```text
Dosya  : Gokturk_IDE_Setup.exe
Sürüm  : v3.6.0 (Windows x86 / x64 Uyumlu)
Boyut  : 1.57 MB (1.648.640 bayt)
SHA256 : CA2C40124440FCFAFE399A23D24A7AF90B2D916D9F30B5365454DB4336B76F90
```

---

## 📄 Lisans ve Telif Hakkı

**Göktürk IDE**, son kullanıcılar, öğrenciler ve geliştiriciler için **ücretsiz (Freeware)** olarak sunulmaktadır. Yazılımın kaynak kodları ve ikili bileşenleri telif hakkı koruması altındadır; tersine mühendislik, kaynak kod ayıklama ve izinsiz yeniden dağıtım yasaktır. Detaylar için [`LICENSE`](LICENSE) dosyasına göz atabilirsiniz.

<div align="center">
  <sub>© 2026 <b>Göktürk Yazılım</b> • Geliştirici: <a href="https://github.com/KLaxx0n">@KLaxx0n</a></sub>
</div>
