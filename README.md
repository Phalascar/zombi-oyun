# Zombie Street

<img src="gorseller/logo.png" alt="Zombie Street" width="280">

Mürekkep noir tarzında, yukarıdan bakışlı bir zombi nişancı oyunu. Gece, bir cadde, nehrin
üstünde barikatlı bir köprü ve dalga dalga gelen zombiler. Ne kadar dayanabilirsin?

> Erken deneme sürümü (prototip). Ücretsiz indirip oynayabilirsin.

![Cumhuriyet Caddesi](gorseller/maratoncu.png)

## İndir

**[En son sürümü indir](../../releases/latest)**. Sayfanın altındaki **Assets** kısmında:

- **ZombieStreet.apk**: Android telefon için
- **ZombieStreet-Windows.zip**: Windows bilgisayar için

### Android telefona kurulum
1. `ZombieStreet.apk` dosyasını telefonda indir ve aç.
2. Telefon "bu kaynaktan uygulama yüklemeye izin ver" diye sorarsa izin ver.
3. Play Koruma "tanınmayan uygulama" uyarısı verebilir. Oyun Play Store'da olmadığı için bu
   uyarı çıkar; "Yine de yükle" de.
4. Gerekenler: Android 8 veya üstü, 64 bit bir telefon.
5. Yeni sürüm çıkınca yenisini eskisinin üstüne kur. Kayıtların silinmez (eski adı "Zombi Prototip"
   olan sürümün üstüne de kurulur).

### Windows bilgisayara kurulum
1. `ZombieStreet-Windows.zip` dosyasını indir, sağ tıkla ve "Tümünü ayıkla" de.
2. `ZombieStreet` klasöründeki `ZombieStreet.exe` dosyasını aç.
3. Windows "bilgisayarınız korundu" derse "Ek bilgi" ve ardından "Yine de çalıştır" de.

## Nasıl oynanır
- Garajdan silahını seçip kepengi aç ve caddeye çık.
- Sağ üstteki mini haritada sokakları, zombileri (kırmızı noktalar) ve bossu görürsün. Dalga sayacı
  final bossa kalan yolu gösterir: 3/10, 4/10 ...
- Zombiler rögarlardan dalga dalga çıkar. Her dalga daha kalabalık ve daha güçlüdür.
- Her dalgadan sonra bir ödül seçersin. Silahın 2-3 dalgada bir güçlenir; aradaki dalgalarda
  ateş, şok, patlayıcı, doktor ve atılma güçleri, fazladan can, bomba ya da ganimet çıkar.
  Ne zaman neyi alacağını düşün.
- Her 5. dalgada bir boss gelir: USTABAŞI, KASAP, KAFES.
- 10. dalgada final boss **KÖPRÜ BEKÇİSİ** gelir. Onu yenersen köprünün barikatı patlar; karşıya
  geçip **KARŞI YAKA**'ya, ordunun terk edilmiş karantina kampına varırsın. 20. dalgada orada
  yeni bir final boss bekler: **BAŞ DOKTOR**.
- Ölünce garaja dönersin. Kazandığın puanla caddeyi döşersin: patlayıcı varil, ateş varili,
  dikenli tel, kum torbası, hurda araba, mayın, sağlık dolabı, bomba sandığı ve taret. Koyduğun
  her şey kalıcıdır ve her dalgada yenilenir. Atölyede yeni silahlar, tezgâhta kalıcı
  güçlendirmeler açarsın. Her koşuda biraz daha ileri gidersin.
- Caddedeki eşyalar köprüden geçmez. KARŞI YAKA eşyasız başlar; köprüyü bir kez geçtikten sonra
  CADDE ekranındaki **KARŞI YAKA** sekmesinden oraya ayrıca eşya kurarsın.
- İlk koşuda 10. dalgayı geçmek kolay değil: tezgâhı, atölyeyi ve caddeyi kullan.


| | Telefon | Bilgisayar |
|---|---|---|
| Hareket | Sol çubuk | WASD |
| Ateş | ATEŞ tuşu (en yakın zombiye nişan alır; duraklat menüsünden OTO NİŞAN'ı kapatırsan ATEŞ'e basılı tutup parmağını kaydırarak kendin nişan alırsın) | Fare ile nişan al, sol tık |
| Bomba | BOMBA tuşu (en kalabalık zombi grubuna nişan alır) | G ya da sağ tık |
| Atılma | ATIL tuşu (ATEŞ'in üstünde) | Boşluk ya da Shift |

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
| ![CADDE ekranı: puanla caddeye eşya koy](gorseller/cadde_ekrani.png) | ![Final ödülü](gorseller/odul.png) |
| ![Final boss KÖPRÜ BEKÇİSİ](gorseller/kopru_bekcisi.png) | ![KARŞI YAKA: karantina kampı](gorseller/karsi_yaka.png) |
| ![Garaj](gorseller/garaj.png) | ![Mini harita](gorseller/mini_harita.png) |
| ![KARŞI YAKA'nın ayrı eşyaları](gorseller/karsi_yaka_ekrani.png) | ![Uçan mermiler ve namlu alevi](gorseller/mermiler.png) |



## Teşekkürler
- Zombi iskeletleri ve animasyonları: [Quaternius](https://quaternius.com) (CC0)
- Sesler: OpenGameArt.org'daki CC0 paketler (The Free Firearm Sound Library, artisticdude,
  Darsycho, AntumDeluge, ianzazz, Ogrebane, untamedpixels, Kenney, rubberduck, aquinn)
- Unity ile yapıldı.

Bu sayfada yalnızca oyunun kendisi var, kaynak kodu burada değil.
