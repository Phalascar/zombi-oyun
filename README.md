# Zombie Street

<img src="gorseller/logo.png" alt="Zombie Street" width="280">

Mürekkep noir tarzında, yukarıdan bakışlı bir zombi nişancı oyunu. Bir gece nehirden ışıksız bir
gemi geldi, sabaha şehir zombilerindi. Kalabalıkta kızın Defne'yi kaybettin. "Ayrı düşersek
lunaparkta buluşalım. Dönme dolabın önünde." Lunapark nehrin öbür yakasında; arada bir cadde,
bir köprü, bir karantina kampı, bir metro ve bir liman var.

> Erken erişim sürümü (2.2). Ücretsiz indirip oynayabilirsin.

![Cumhuriyet Caddesi'nin final bossu HURDACI](gorseller/hurdaci.jpg)

## Yeni: 2.2, her şey baştan yapıldı
2.0'ın görüntüsünü yeterli bulmadım, oyunu yeniden modelledim: kahraman, zombiler, bosslar, silahlar,
araçlar, binalar ve pazardaki tezgâha kadar bütün eşyalar. Işık, gölge, kan ve sokak da yenilendi.
Her boss artık kendi giriş sahnesiyle geliyor. Haritalar, kurallar ve kayıtların aynı kaldı.

Solda 2.0, sağda 2.2. Aynı oyun, aynı kamera:

| Önce | Şimdi |
|---|---|
| ![Kahraman, önce](gorseller/kahraman_once.jpg) | ![Kahraman, şimdi](gorseller/kahraman_simdi.jpg) |
| ![HURDACI, önce](gorseller/boss_once.jpg) | ![HURDACI, şimdi](gorseller/boss_simdi.jpg) |
| ![Zombiler, önce](gorseller/zombi_once.jpg) | ![Zombiler, şimdi](gorseller/zombi_simdi.jpg) |
| ![Kamp, önce](gorseller/kamp_once.jpg) | ![Kamp, şimdi](gorseller/kamp_simdi.jpg) |
| ![Metro, önce](gorseller/metro_once.jpg) | ![Metro, şimdi](gorseller/metro_simdi.jpg) |

## İndir

**[En son sürümü indir](../../releases/latest)**. Sayfanın altındaki **Assets** kısmında:

- **ZombieStreet.apk**: Android telefon için
- **ZombieStreet-Windows.zip**: Windows bilgisayar için

### Android telefona kurulum
1. `ZombieStreet.apk` dosyasını telefonda indir ve aç.
2. Telefon "bu kaynaktan uygulama yüklemeye izin ver" diye sorarsa izin ver.
3. Play Koruma "tanınmayan uygulama" uyarısı verebilir. Dosya Play Store dışından
   kurulduğu için bu uyarı çıkar; "Yine de yükle" de.
4. Gerekenler: Android 8 veya üstü, 64 bit bir telefon.
5. Yeni sürüm çıkınca yenisini eskisinin üstüne kur. Kayıtların silinmez (eski adı "Zombi Prototip"
   olan sürümün üstüne de kurulur).
6. Oyunu Play Store'dan kurduysan bu dosyaya gerek yok: güncellemen oradan gelir.

### Windows bilgisayara kurulum
1. `ZombieStreet-Windows.zip` dosyasını indir, sağ tıkla ve "Tümünü ayıkla" de.
2. `ZombieStreet` klasöründeki `ZombieStreet.exe` dosyasını aç.
3. Windows "bilgisayarınız korundu" derse "Ek bilgi" ve ardından "Yine de çalıştır" de.

## Hikâye
Oyun kısa bir çizgi romanla başlar. Her öldüğünde Defne'yle bir anı görürsün ve garajda onun
pastel boyayla çizdiği bir resimle uyanırsın. Kapı içeriden kilitli; seni oraya kimin taşıdığını
bilmiyorsun. Ölümler biriktikçe ipuçları da birikir. Bulduğun anılar garajdaki **HİKÂYE**
düğmesinde durur.

| | |
|---|---|
| ![Salgın](gorseller/salgin.png) | ![Söz](gorseller/soz.png) |

## Haritalar
Haritalar art arda gelir ve her biri ayrı görünür. Her haritanın son dalgasında bir final boss
gelir; onu yenince yol açılır ve bir sonraki haritaya geçersin.

| # | Harita | Dalgalar | Final boss |
|---|---|---|---|
| 1 | **CUMHURİYET CADDESİ**: iki cadde kesişiyor, dört yol ağzı da araçlarla kapalı | 1-10 | HURDACI (bir aracı parçalayıp girer) |
| 2 | **KÖPRÜ**: köprüye çarpmış bir gemi, gişeler, terk edilmiş arabalar | 11-17 | KÖPRÜ BEKÇİSİ |
| 3 | **KARANTİNA KAMPI**: çadırlar, tel örgüler, projektörler (ışıkta durursan siren çalar, fazladan zombi gelir) | 18-24 | ÇAVUŞ |
| 4 | **KARŞIYAKA METROSU**: iki ray hattı, duran son tren, ada peron, turnikeler | 25-31 | MAKİNİST |
| 5 | **LİMAN**: sisli bir konteyner limanı, rıhtımda bir gemi ve bir balıkçı teknesi, dev bir vinç, boşaltılmış bir balık tezgâhı | 32-38 | BALIKÇI |

Metroda raylara düşülmez; mermiler rayların üstünden geçer ama karşıya sadece tahta geçitlerden
yürünür. Zombiler raylardan perona tırmanır. MAKİNİST ölünce metronun servis kapısı açılır ve
kısa bir tünelden limana çıkarsın. Limanda zombiler denizden rıhtıma tırmanır, açık bir
konteynerden de çıkar. Sonrası (karlı orman, lunapark) yeni sürümlerde gelecek; o zamana kadar
limanda dalgalar sürer: ne kadar dayanabilirsin?

## Nasıl oynanır
- Garajdan silahını seçip kepengi aç ve sokağa çık.
- Sağ üstteki mini haritada sokakları, zombileri (kırmızı noktalar) ve bossu görürsün. Dalga sayacı
  final bossa kalan yolu gösterir.
- Zombiler rögarlardan dalga dalga çıkar. Her dalga daha kalabalık ve daha güçlüdür.
- Her dalgadan sonra bir ödül seçersin. Silahın birkaç dalgada bir güçlenir; aradaki dalgalarda
  ateş, şok, patlayıcı, doktor ve atılma güçleri, fazladan can, bomba ya da ganimet çıkar.
- Her haritanın ortasında bir ara boss gelir: USTABAŞI, KASAP ya da KAFES.
- Ölünce garaja dönersin. Kazandığın puanla haritaları döşersin: patlayıcı varil, ateş varili,
  dikenli tel, kum torbası, hurda araba, mayın, sağlık dolabı, bomba sandığı ve taret. Her
  haritanın eşyası ayrıdır (CADDE ekranındaki sekmeler: CADDE, KÖPRÜ, KAMP, METRO, LİMAN). Koyduğun her
  şey kalıcıdır ve her dalgada yenilenir. Atölyede yeni silahlar, tezgâhta kalıcı güçlendirmeler
  açarsın. Her koşuda biraz daha ileri gidersin.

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
| ![CUMHURİYET CADDESİ: 9. dalga, 35'lik seri](gorseller/asit.jpg) | ![Garaj](gorseller/garaj.jpg) |
| ![Final boss KÖPRÜ BEKÇİSİ](gorseller/kopru_bekcisi.jpg) | ![KARANTİNA KAMPI: ara boss KAFES](gorseller/kamp.jpg) |
| ![Final boss ÇAVUŞ](gorseller/cavus.jpg) | ![Kampta metro kepengi açıldı](gorseller/metro_kepengi.jpg) |
| ![KARŞIYAKA METROSU: ara boss USTABAŞI](gorseller/metro.jpg) | ![Final boss MAKİNİST](gorseller/makinist.jpg) |
| ![LİMAN: ara boss KASAP](gorseller/liman.jpg) | ![Final boss BALIKÇI](gorseller/balikci.jpg) |
| ![CADDE ekranı: her haritaya ayrı eşya](gorseller/cadde_ekrani.jpg) | |

## Teşekkürler
- Zombi iskeletleri ve animasyonları: [Quaternius](https://quaternius.com) (CC0)
- Sesler: OpenGameArt.org'daki CC0 paketler (The Free Firearm Sound Library, artisticdude,
  Darsycho, AntumDeluge, ianzazz, Ogrebane, untamedpixels, Kenney, rubberduck, aquinn)
- Unity ile yapıldı.

Bu sayfada yalnızca oyunun kendisi var, kaynak kodu burada değil.
