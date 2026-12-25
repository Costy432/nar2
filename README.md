<div align="center">

<img src="docs/logo.png" width="128" alt="Nectar Modified logo" />

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/wordmark-dark.png" />
  <img src="docs/wordmark-light.png" height="44" alt="Nectar" />
</picture>

<h3>🥔 Nectar Modified — Patates Modu Sürümü</h3>
<p><strong>Orijinal <a href="https://github.com/sonder-studio/Nectar">Nectar</a> projesinin optimize edilmiş, hafifletilmiş ve çentikte kedi barındıran özel sürümü.</strong></p>

[![Sürüm](https://img.shields.io/badge/s%C3%BCr%C3%BCm-v2.0.0-orange?style=flat-square&logo=github)](https://github.com/Costy432/nar2/releases)
[![Patates Modu](https://img.shields.io/badge/Patates_Modu-Aktif-8B4513?style=flat-square)](DEGISIKLIKLER.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-0078D6?style=flat-square&logo=windows)](#kurulum)
[![Lisans](https://img.shields.io/badge/lisans-GPLv3-blue?style=flat-square)](LICENSE)

<br />

<a href="https://github.com/Costy432/nar2/releases/latest">
  <img src="https://img.shields.io/badge/%C4%B0ndir-v2.0.0-2ea44f?style=for-the-badge&logo=github" alt="İndir" />
</a>
&nbsp;
<a href="https://github.com/Costy432/nar2/issues">
  <img src="https://img.shields.io/badge/Hata_Bildir-Issue_A%C3%A7-d73a49?style=for-the-badge&logo=github" alt="Hata Bildir" />
</a>

<br /><br />

[Yenilikler](#-bu-sürümde-ne-var) &nbsp;·&nbsp; [Özellikler](#-özellikler) &nbsp;·&nbsp; [Kurulum](#-kurulum) &nbsp;·&nbsp; [Derleme](#-kaynak-koddan-derleme) &nbsp;·&nbsp; [Değişiklikler](DEGISIKLIKLER.md)

<br />

<img src="docs/screenshots/desktop-150.webp" width="860" alt="Nectar çentik ve dock görünümü" />

</div>

<br />

> **Bilgi:** Bu depo, [sonder-studio](https://github.com/sonder-studio/Nectar) tarafından geliştirilen **Nectar**'ın **CostyTR** tarafından düzenlenmiş (`v2.0.0`) özel sürümüdür. Sürüm numarası `2.0.0` olarak ayarlandığı için resmî güncelleyici bu sürümün üzerine **yazmaz**.

---

## 🚀 Bu Sürümde Ne Var?

Orijinal Nectar'ın tüm özelliklerini korurken, özellikle eski veya düşük donanımlı sistemler (patates bilgisayarlar!) için performans iyileştirmeleri ve küçük bir sürpriz eklendi:

| Özellik | Açıklama |
| :--- | :--- |
| **🥔 Tek Anahtarlı Patates Modu** | Ayarlardan tek tıkla GPU sürecini kapatır, ses spektrumunu ve pencere küçük resimlerini (thumbnail) devre dışı bırakır, çok daha sık bellek temizliği yaparak **RAM kullanımını minimuma indirir.** |
| **🐱 Çentik Kedisi** | Çentiğin (notch) hemen yanında yaşayan, masaüstüne renk katan sevimli bir kedi eşlikçisi. |
| **🔒 İzole Sürüm (`2.0.0`)** | Resmî güncelleyicinin modifiye edilmiş dosyaları ezmesini engelleyen sürüm koruması. |
| **⚙️ Otomatik Derleme** | GitHub Actions üzerinden tek tıkla `.exe` üretimi (`.github/workflows/build-costytr.yml`). |

> Tüm teknik detaylar için **[`DEGISIKLIKLER.md`](DEGISIKLIKLER.md)** dosyasına ve yapılan tüm kod değişiklikleri için **[`nectar-costytr-2.0.0.patch`](nectar-costytr-2.0.0.patch)** dosyasına göz atabilirsiniz.

---

## ✨ Özellikler

Nectar, Windows görev çubuğunun yerini alması için tasarlanmış, fizik animasyonlu bir **çentik (notch)** ve **dock** uygulamasıdır.

| Modül | Neler Yapabilir? |
| :--- | :--- |
| **Müzik Paneli** | Albüm kapağı, şarkı bilgisi, oynatma kontrolleri, görselleştirici (Patates Modu'nda kapalı) ve çalan uygulamalar arası geçiş. |
| **Kontrol Merkezi** | Wi-Fi, Bluetooth, Rahatsız Etmeyin, Gece Işığı, ses ve parlaklık ayarları, uygulama bazlı ses düzeyi kontrolü. |
| **Durum Paneli** | Pil durumu, 5 günlük hava durumu tahmini, sistem kullanımı ve klavye dili. |
| **Takvim & Araçlar** | Gün/hafta/ay görünümlü takvim, yapılacaklar listesi, geri sayım sayacı, kronometre ve Pomodoro zamanlayıcısı. |
| **Dosya Rafı (Shelf)** | Dosyaları veya metinleri çentiğe sürükleyip bırakarak geçici olarak saklayın ve istediğiniz zaman geri alın. |
| **Akıllı Dock** | Gerçek görev çubuğunuzu birebir yansıtır, simgeleri ve bildirim noktalarını gösterir. Çoklu monitör desteği sunar. |
| **Görünürlük Modları** | **Sabit (Fixed)**, **Akıllı (Smart)** ve **Göz Atma (Peek)** modlarıyla tam ekran oyunlarda tamamen gizlenir. |

<div align="center">
<table>
  <tr>
    <td align="center"><img src="docs/screenshots/island.webp" width="420" alt="Nectar çentik" /></td>
    <td align="center"><img src="docs/screenshots/dock.webp" width="420" alt="Nectar dock" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Çentik (Notch)</sub></td>
    <td align="center"><sub>Dock</sub></td>
  </tr>
</table>
</div>

---

## 📥 Kurulum

1. [Costy432/nar2 Releases](https://github.com/Costy432/nar2/releases/latest) sayfasından en son `.exe` kurulum dosyasını indirin.
2. **Sadece benim için** veya **Tüm kullanıcılar için** seçeneğini belirleyerek kurulumu tamamlayın.
3. Uygulama açıldığında çentik ve dock masaüstünüzde belirecektir.

> **Antivirüs Uyarısı:** Uygulama kod imzalama (code-signing) sertifikasına sahip olmadığı için Windows Defender veya bazı antivirüs programları yanlış alarm (false positive) verebilir. Kodlar tamamen açık kaynaktır, dilerseniz kendiniz inceleyip derleyebilirsiniz.

---

## 🛠️ Kaynak Koddan Derleme

Kendi bilgisayarınızda derlemek için sisteminizde **[Rust](https://rustup.rs/)** ve **[Bun](https://bun.sh/)** kurulu olmalıdır.

```bash
git clone [https://github.com/Costy432/nar2.git](https://github.com/Costy432/nar2.git)
cd nar2
bun install

# Geliştirme modunda çalıştırmak için:
bun run tauri dev

# Release (.exe) paketi oluşturmak için:
bun run tauri build
