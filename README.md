<div align="center">

# 🐾 PatiBesin

**Minik dostların sağlıklı yaşam rehberi**

[🌐 Canlı demo](https://umitfkrl.github.io/PatiBesin/) · [🎨 Figma taslağı](https://www.figma.com/design/WQbVlEQhopTHyQTLHRhBau/PatiBesin---Wireframe?node-id=9-2) · [📂 Bulut355/PatiBesin](https://github.com/Bulut355/PatiBesin)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-252525?style=flat-square&logo=figma&logoColor=white)

</div>

PatiBesin, evcil hayvan sahipleri için beslenme, sağlık ve günlük bakım bilgilerini bir araya getirir. Rehberlere göz atabilir, açık ve koyu tema arasında geçiş yapabilir veya **Dostunu Tanıt** formunu keşfedebilirsin.

## 📸 Ekran görüntüleri

| 🖥️ Masaüstü | 📱 Mobil |
|:---:|:---:|
| [<img src="ekran-masaustu.png" width="620" alt="PatiBesin ana sayfasının masaüstü görünümü">](ekran-masaustu.png) | [<img src="ekran-mobil.png" width="170" alt="PatiBesin ana sayfasının telefon görünümü">](ekran-mobil.png) |

## 🧭 Siteyi keşfet

| Sayfa | Neler bulabilirsin? |
|---|---|
| 🏠 [Ana Sayfa](https://Bulut355.github.io/PatiBesin/) | Rehberlere ve diğer sayfalara hızlı erişim |
| 🥣 [Beslenme](https://Bulut355.github.io/PatiBesin/beslenme.html) | Evcil hayvanların beslenmesine dair bilgiler |
| 🩺 [Sağlık](https://Bulut355.github.io/PatiBesin/saglik.html) | Hayvan sağlığıyla ilgili bilgilendirici içerikler |
| 🧼 [Bakım](https://Bulut355.github.io/PatiBesin/bakim.html) | Günlük bakım önerileri |
| 🐾 [Dostunu Tanıt](https://Bulut355.github.io/PatiBesin/dostunu-tanit.html) | Evcil hayvanını anlatabileceğin form |
| ✉️ [İletişim](https://Bulut355.github.io/PatiBesin/iletisim.html) | İletişim bilgileri |

> [!NOTE]
> Canlı demo Umitfkrl hesabındaki GitHub Pages yayınıdır. Formu burada inceleyebilirsin. Gönderimleri işlemek için PHP sunucusu gerekir.

## 🛠️ Nasıl çalışıyor?

- **HTML ve CSS** ile hazırlanan altı sayfa hem telefona hem masaüstüne uyum sağlar.
- **JavaScript** tema geçişini yönetir, yazarken karakterleri sayar ve form alanlarını kontrol eder.
- **PHP** tarafında [islem.php](islem.php), formdan gelen `POST` isteklerini işler ve geçerli kayıtları dosyaya yazar.

## 🚀 Bilgisayarında çalıştır

Yalnızca sayfaları incelemek için `index.html` dosyasını tarayıcıda açabilirsin. Formu da denemek için Git ve PHP kurulu bir bilgisayarda şu komutları çalıştır.

```bash
git clone https://github.com/Bulut355/PatiBesin.git
cd PatiBesin
php -S localhost:8000
```

Tarayıcıda [localhost:8000](http://localhost:8000/) adresini aç. Formu örnek verilerle dene ve kayıt dosyasını herkese açık depoya yükleme.

<details>
<summary>🧪 PHP 8.6.1 ile yapılan yerel testler</summary>

Projenin bir kopyasında örnek verilerle şu sonuçlar doğrulandı.

| İstek | Sonuç |
|---|---|
| Geçerli POST | Özet gösterildi ve kayıt oluşturuldu. |
| Geçersiz POST | Sunucu HTTP 422 yanıtı verdi. |
| POST dışındaki istekler | Kullanıcı yönlendirildi. |

</details>

## 🎨 Tasarım ve kaynaklar

- Arayüz taslağı Figma ile hazırlandı. Geliştirme sürecinde Gemini’dan destek alındı.
- [Google Fonts](https://fonts.google.com/) üzerinden DM Sans ve Manrope yazı tipleri kullanıldı.
- [Görsellerin](img/) kaynak bilgileri henüz tamamlanmadı.
- [Önceki yayında](https://patibesin.page.gd/) son değişiklikler yer almıyor.

---

<div align="center">

🐾 <strong><a href="https://github.com/Bulut355">Bulut355</a> · <a href="https://github.com/Umitfkrl">Umitfkrl</a></strong>

</div>
