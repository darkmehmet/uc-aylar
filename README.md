# Üç Aylar Ajandam

**Uygulamayı aç:** [darkmehmet.github.io/uc-aylar](https://darkmehmet.github.io/uc-aylar/)

Bağlantıyı telefonda açıp ana ekrana ekleyebilirsin (aşağıdaki “Telefona ekleme” adımlarına bak).

Recep, Şaban ve Ramazan (1448 / 2026–2027) için maneviyat ajandası. Günlük hedef çetelesi, 89 boncukluk "zinciri kırma" takvimi, zikirmatik, kandil programları, dualar ve takipler (hatim, teravih, kaza, alışkanlık, kitap…) içerir.

- Kayıtlar **yalnızca kullananın kendi tarayıcısında** (localStorage) tutulur; sunucuya gitmez, kimse kimsenin kaydını göremez.
- İlk açılışta **ad, cinsiyet, çocuk durumu, hedefler ve görünüm** sorulur; ajanda kadın ve erkek kullanıcıya göre kendini ayarlar (ör. kadınlarda mazeret günü ve hanımlara özel kandil programı, erkeklerde cuma namazı ve cemaat hedefi).
- **Günlük tesbihat**: Estağfirullah 100, Lâ ilâhe illallâh 100, salavat 100, Allah 1000, İhlâs 100 (günlük ve toplam hedefler değiştirilebilir; kendi tesbihini ekleyebilirsin).
- **6 renk teması** (Adaçayı, Gül kurusu, Lavanta, Gece mavisi, Zeytin & toprak, Zümrüt & altın), her biri açık ve koyu.
- **Hazırlık günleri**: 1 Recep’i beklemeden bugünden başlanabilir.
- Telefona **uygulama olarak** eklenebilir (PWA) ve internetsiz de açılır.
- Tarihler Diyanet’in 2026–2027 dinî günler takvimine göredir. İçerik, “Bir Anneyim · Maneviyat Ajandası (Üç Aylar 1448)” PDF’indeki plandan uyarlanmıştır.

## GitHub Pages’te yayınlama

1. GitHub’da yeni bir depo aç (ör. `uc-aylar`), herkese açık (Public) olsun.
2. Bu klasördeki **her şeyi** (`index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `icons/` klasörü) deponun köküne yükle.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch: `main`, klasör: `/ (root)` → **Save**.
4. Birkaç dakika sonra adres hazır olur: https://darkmehmet.github.io/uc-aylar/

Bu bağlantıyı paylaşman yeterli.

## Telefona ekleme

- **iPhone:** Bağlantıyı **Safari**’de aç → alttaki **Paylaş** simgesi → **Ana Ekrana Ekle** → **Ekle**.
- **Android:** Bağlantıyı **Chrome**’da aç → uygulamadaki **Yükle** düğmesi ya da menü **⋮ → Uygulamayı yükle**.

Uygulamanın içinde de sağ üstteki telefon simgesinde aynı adımlar var.

## Güncelleme

`index.html`’de bir değişiklik yaptığında `sw.js` içindeki `CACHE = 'ucaylar-v7'` değerini bir artır (`ucaylar-v8`). Böylece telefonlara yeni sürüm gelir. Kayıtlar silinmez.

## Yedek

Ayarlar → **Yedeği dosya olarak indir**. Telefon değiştirirken bu dosyayı yeni telefonda **Yedek dosyasından yükle** ile geri yükle.
