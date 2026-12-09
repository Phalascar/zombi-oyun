# Zombi Oyunu

Mürekkep noir tarzında, yukarıdan bakışlı bir zombi nişancı oyunu. Gece, tek bir cadde ve dalga
dalga gelen zombiler. Ne kadar dayanabilirsin?

> Erken deneme sürümü (prototip). Ücretsiz indirip oynayabilirsin.

![Cumhuriyet Caddesi](gorseller/maratoncu.png)

## İndir

**[En son sürümü indir](../../releases/latest)**. Sayfanın altındaki **Assets** kısmında:

- **ZombiPrototip.apk**: Android telefon için
- **ZombiOyunu-Windows.zip**: Windows bilgisayar için

### Android telefona kurulum
1. `ZombiPrototip.apk` dosyasını telefonda indir ve aç.
2. Telefon "bu kaynaktan uygulama yüklemeye izin ver" diye sorarsa izin ver.
3. Play Koruma "tanınmayan uygulama" uyarısı verebilir. Oyun Play Store'da olmadığı için bu
   uyarı çıkar; "Yine de yükle" de.
4. Gerekenler: Android 8 veya üstü, 64 bit bir telefon.
5. Yeni sürüm çıkınca yenisini eskisinin üstüne kur. Kayıtların silinmez.

### Windows bilgisayara kurulum
1. `ZombiOyunu-Windows.zip` dosyasını indir, sağ tıkla ve "Tümünü ayıkla" de.
2. `ZombiOyunu` klasöründeki `ZombiPrototip.exe` dosyasını aç.
3. Windows "bilgisayarınız korundu" derse "Ek bilgi" ve ardından "Yine de çalıştır" de.

## Nasıl oynanır
- Garajdan silahını seçip kepengi aç ve caddeye çık.
- Zombiler rögarlardan dalga dalga çıkar. Her dalga daha kalabalık ve daha güçlüdür.
- Her dalgadan sonra silahın ya da karakterin için bir kart seçersin.
- Her 5. dalgada bir boss gelir: USTABAŞI, KASAP, KAFES.
- Ölünce garaja dönersin. Kazandığın puanla zombileşme ağacında güçlenir, atölyede yeni
  silahlar açarsın. Her koşuda biraz daha ileri gidersin.

| | Telefon | Bilgisayar |
|---|---|---|
| Hareket | Sol çubuk | WASD |
| Ateş | ATEŞ tuşu (en yakın zombiye nişan alır) | Fare ile nişan al, sol tık |
| Bomba | BOMBA tuşu | G ya da sağ tık |
| Atılma (ağaçta açılır) | ATIL tuşu | Boşluk |

## Zombiler
- **Sıradan zombiler**: yürür, bazıları koşar.
- **MARATONCU**: durur, bağırır, yerde kırmızı bir şerit belirir ve o çizgide üstüne koşar.
  Kenara kaç.
- **PATLAYAN**: yanına gelip şişer, bip bip öter ve patlar. Uzaktan vurursan patlaması
  etrafındaki zombileri de öldürür.
- **TÜKÜREN**: uzaktan asit tükürür. Kırmızı halkadan ve yerdeki yeşil asitten uzak dur.
- **ZIRHLI**: mermi az işler, geri itilmez. Bomba at!

| | |
|---|---|
| ![TÜKÜREN](gorseller/tukuren.png) | ![Asit ve PATLAYAN](gorseller/asit.png) |
| ![Cadde](gorseller/cadde.png) | |

## Teşekkürler
- Zombi iskeletleri ve animasyonları: [Quaternius](https://quaternius.com) (CC0)
- Sesler: OpenGameArt.org'daki CC0 paketler (The Free Firearm Sound Library, artisticdude,
  Darsycho, AntumDeluge, ianzazz, Ogrebane, untamedpixels, Kenney, rubberduck, aquinn)
- Unity ile yapıldı.

Bu sayfada yalnızca oyunun kendisi var, kaynak kodu burada değil.
