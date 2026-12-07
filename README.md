<div align="center">

![Masaüstü Ada](gorseller/banner.png)

# Masaüstü Ada 🏝️

**Ekranının üstünde duran, fareyle üzerine gelince açılan küçük bir kontrol merkezi.**

Müziğini ve YouTube videolarını yönet, sesli görüşmelerini gör, havaya bak, odaklan, takvimini takip et — hiçbir pencere açmadan.

![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Spotify](https://img.shields.io/badge/Spotify_API-1DB954?style=for-the-badge&logo=spotify&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

---

## ✨ Nasıl çalışır?

Ada, ekranın üst ortasında küçük siyah bir hap olarak durur ve o an ne olup bittiğini gösterir:

<div align="center">

| Müzik çalarken | Sayaç çalışırken | Boştayken |
|:---:|:---:|:---:|
| ![](gorseller/kompakt-muzik.png) | ![](gorseller/kompakt-sayac.png) | ![](gorseller/kompakt-saat.png) |

| Sesli görüşmedeyken | Kilitliyken |
|:---:|:---:|
| ![](gorseller/kompakt-gorusme.png) | ![](gorseller/kompakt-kilit.png) |

</div>

Şarkı değiştiğinde, mola zamanı geldiğinde ya da bir etkinlik yaklaştığında **kısa süreliğine büyüyüp haber verir**:

<div align="center">

![](gorseller/bildirim-sarki.png)
![](gorseller/bildirim-youtube.png)
![](gorseller/bildirim-mola.png)

</div>

Fareyi üzerine getirdiğinde ise açılır ve tüm özelliklere ulaşırsın. 👇

---

## 🎧 Sesli görüşme

Discord, Teams, Zoom, WhatsApp gibi bir uygulamada sesli görüşmeye girdiğinde ada **yeşil bir bildirimle** haber verir, sonra küçülüp sağ tarafa **görüşme süresini gösteren küçük bir rozet** olarak yerleşir. Solda çalan müzik görünmeye devam eder; konuştuğunda rozetin etrafında bir halka belirir.

<div align="center">

![](gorseller/bildirim-gorusme.png)
![](gorseller/kompakt-gorusme.png)

</div>

Görüşme sürerken arkada şarkı değişirse yeni şarkı kısa süreliğine gösterilir, sonra ada görüşme görünümüne döner. Ada açıldığında üstte görüşme şeridi; kimin konuştuğu ve süre görünür:

<div align="center">

![](gorseller/bildirim-gorusme-sarki.png)

![](gorseller/acik-gorusme.png)

</div>

---

## 🧭 Sekmeler

<table>
<tr>
<td width="50%" align="center">

### 🎵 Müzik & Video
![](gorseller/muzik.png)
![](gorseller/muzik-youtube.png)
Spotify, **YouTube** ya da bilgisayarda çalan her şey: kapak, kaynak etiketi, ilerleme çubuğu, önceki / sonraki, çal / durdur ve ses ayarı.

</td>
<td width="50%" align="center">

### ⏱️ Pomodoro
![](gorseller/sayac.png)
Odak, kısa mola ve uzun mola modları. Süre bitince zil çalar, ada haber verir; günlük 🍅 sayısını tutar.

</td>
</tr>
<tr>
<td align="center">

### 📅 Takvim
![](gorseller/takvim.png)
Kendi etkinliklerini ekle ya da Google / Outlook takvimini bağla. Etkinliğe 15 dakika kala ve başlarken hatırlatır.

</td>
<td align="center">

### 🧮 Hesap Makinesi
![](gorseller/hesap.png)
Dört işlem, parantez, yüzde ve işaret değiştirme. Klavyeyle de kullanılabilir.

</td>
</tr>
<tr>
<td align="center">

### 🎛️ Kontrol Merkezi
![](gorseller/kontrol.png)
Uçak modu, ekranı kapatma, uyku, parlaklık ve anlık **CPU / RAM / GPU / pil** kullanımı.

</td>
<td align="center">

### 📝 Hızlı Not
![](gorseller/not.png)
Aklına geleni yaz, otomatik kaydedilsin.

</td>
</tr>
<tr>
<td align="center">

### 🧩 Görünüm
![](gorseller/gorunum.png)
Hangi sekmelerin ve göstergelerin görüneceğini seç; adanın konumunu ve boyutunu ayarla.

</td>
<td align="center">

### ⚙️ Ayarlar
![](gorseller/ayarlar.png)
Vurgu rengi (istersen albüm kapağından otomatik), şehir, takvim bağlantısı ve stil.

</td>
</tr>
</table>

---

## 🎨 Kişiselleştirme

<div align="center">

![](gorseller/cam-stili.png)

*Cam stili ve albüm kapağından otomatik alınan vurgu rengi*

</div>

- **2 stil:** Siyah veya buzlu cam
- **7 vurgu rengi:** ya da çalan şarkının kapağından otomatik renk
- **4 konum:** Üst sol, üst orta, üst sağ, alt orta
- **4 boyut:** Küçükten çok büyüğe
- **Gösterilecekleri seç:** Her sekme ve gösterge tek tek açılıp kapatılabilir

## ⌨️ Kısayollar

| Kısayol | Ne yapar |
|---|---|
| `Ctrl` + `Alt` + `A` | Adayı gizle / göster |
| `Ctrl` + `Alt` + `K` | Kilitle: fareyle üzerine gelince açılmasın (alttaki sekmelere rahat tıkla) |
| `Ctrl` + `Alt` + `Q` | Adayı kapat |

## 🛠️ Kullanılan teknolojiler

- **[Electron](https://www.electronjs.org/):** Şeffaf, her zaman üstte duran masaüstü penceresi
- **Windows medya oturumları:** YouTube, Spotify ve diğer oynatıcıların bilgisi ve kontrolü
- **Windows ses sistemi (Core Audio):** Sesli görüşmeyi ve kimin konuştuğunu algılama
- **[Spotify Web API](https://developer.spotify.com/documentation/web-api):** Müzik kontrolü (güvenli PKCE girişi)
- **[Open-Meteo](https://open-meteo.com/):** Hava durumu ve tahmin
- **iCal:** Google / Outlook takvim desteği
- Bilgisayar açılınca otomatik başlama (Windows, macOS, Linux)

---

<div align="center">

🔒 *Kaynak kodu şu an paylaşıma açık değildir. Bu sayfa yalnızca projenin tanıtımı içindir.*

</div>
