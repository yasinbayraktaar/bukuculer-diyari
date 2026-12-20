# Bükücüler Diyarı

3D açık dünya element bükme dövüş oyunu. Dört elementin mabetleriyle dolu adayı keşfet, element tepkimeleri ve kusursuz savuşturmayla rakiplerini alt et, Dört Element Uyanışı'na ulaş.

## Nasıl açılır
`index.html` dosyasına çift tıkla (Chrome veya Edge önerilir). Oyun 3D motoru (`three.js`) ilk açılışta internetten yüklediği için internet bağlantısı gerekir.

## Oyun Modları
- **Açık Dünya:** 4 element biyomu ve kadim mabedi, şelale, yükselen hava akımı, toplanabilir ruh küreleri, mabet muhafızları ve iki evreli boss savaşları.
- **Tapınak Arenası:** Merkez tapınakta giderek zorlaşan çoklu bükücü ve boss dalgalarına karşı hayatta kalma mücadelesi (en yüksek dalga rekoru kaydedilir).
- **Antrenman:** Tüm zirve tekniklerinin açık olduğu, sıfır bekleme süresi ve pasif/saldırgan bot seçenekli serbest kombo ve savuşturma dojosu.

## Kontroller
| Tuş | Ne yapar |
|---|---|
| W A S D | Hareket |
| Fare | Bakış / nişan |
| Boşluk | Zıpla (havada tekrar: çift / üçlü zıplama) |
| Shift | Koş |
| Sol tık | Temel saldırı |
| Sağ tık | Element Kalkanı (basılı tut) / Kusursuz Savuşturma (tam isabet anında) |
| R / Sol Alt / Orta tık | Element Kaçışı (hızlı atılma) |
| Q / E / C | Element yetenekleri |
| F | Zirve tekniği (yetenek ağacında Sv. 5'te açılır; Antrenman'da açık) |
| X | Ulti (%100 olunca) |
| G | Dört Element Uyanışı (%100 olunca tüm elementlerin gücüyle dönüşüm) |
| 1 2 3 4 / Fare tekerleği | Ateş / Su / Toprak / Hava seçimi |
| Tab | Yakındaki rakibe hedef odaklama (Lock-On) |
| T | Yetenek ağacı (istediğin zaman puanları ücretsiz sıfırlayabilirsin) |
| V | Birinci / üçüncü şahıs kamera |
| M | Ses aç/kapat |
| Esc | Duraklat / Ayarlar |

## Yetenekler ve Zirve Teknikleri
| Element | Sol tık | Q | E | C | F (Zirve) | X (Ulti) |
|---|---|---|---|---|---|---|
| Ateş | Alev Topu | Alev Atılışı | Kor Bombası | Alev Duvarı | Patlama Bükme | Gök Ateşi |
| Su | Su Mermisi | Buz Mızrakları | Şifa Pınarı | Dalga Sörfü | Kan Bükme | Gelgit |
| Toprak | Kaya Atışı | Taş Sütun | Taş Duvar | Kaya Zırhı | Lav Bükme | Yer Yarığı |
| Hava | Rüzgâr Bıçağı | Rüzgâr Sıçraması | Hava Atılışı | Hortum | Uçuş | Fırtına Gözü |

## Element Tepkimeleri (Çapraz Kombo Sistemi)
Bir elementten etkilenmiş rakibe **farklı bir elementle** vurduğunda özel bükme tepkimeleri tetiklenir:
- **Ateş + Su → Buhar Patlaması:** Yakıcı buhar bulutu alan hasarı verir, yavaşlatır ve rakibin nişanını bozar.
- **Ateş + Hava → Alev Fırtınası:** Rakibi havaya savurur ve süreli yanma başlatır.
- **Su + Hava → Buz Mührü:** Rakibi kristal buz kütlesine hapseder (üzerine Toprak veya Ateş vurursan **Buz Kırılması** ile ağır ek hasar verir).
- **Toprak + Ateş → Magma Çatlağı:** Zırh delen erimiş kaya patlaması yaratır.
- **Toprak + Su → Bataklık Prangası:** Rakibi yere mıhlar, atılmalarını keser ve ağır yavaşlatır.
- **Toprak + Hava → Kum Fırtınası:** Şiddetli geri itme ve kısa sersemletme uygular.

## Mabetler, Kutsamalar ve Gelişim
Adanın dört köşesindeki **Kor Kalderası (Ateş)**, **Ay Pınarı (Su)**, **Kadim Dikilitaşlar (Toprak)** ve **Rüzgâr Çanları (Hava)** mabetlerinin merkez çemberine adım atarak 45 saniyelik özel **Element Kutsamaları** kazanabilirsin. Adadaki **Ruh Küreleri** can, nefes, deneyim ve uyanış enerjisi verir. Tüm seviye, yetenek ağacı, rekorlar, karakter görünümü ve grafik/gökyüzü/ses ayarları tarayıcıda otomatik kaydedilir.

## Görsel ve his iyileştirmeleri
- **Sinematik görüntü:** renk düzenleme (filmsel kontrast, serin gölgeler / sıcak ışıklar), vinyet, ince film greni.
- **Vuruş hissi:** güçlü vuruşlarda, element tepkimelerinde ve kusursuz savuşturmada kısa darbe duraksaması ve renk kayması.
- **Ağır çekim:** bir rakibi yendiğinde kısa ağır çekim ve yakınlaşma.
- **Hız hissi:** koşarken, atılırken, dalga sörfünde ve uçarken görüş açısı genişler.
- **Canın azalınca** ekran kenarları kırmızı nabızla atar.
- **Yeni rakip modelleri:** her element bükücüsü kendi kıyafeti, başlığı ve parlayan gözleriyle; Morvak boynuzlu başlık ve uzun cübbeyle.

## Online Düello (PvP)
Menüde **⚔ Online Düello** kartını seç ve OYNA'ya bas.
1. Bir oyuncu **ODA KUR**'a basar, ekranda 5 harfli bir oda kodu çıkar.
2. Diğer oyuncu bu kodu **ODAYA KATIL** kutusuna yazıp KATIL'a basar.
3. Bağlanınca iki oyuncunun adıyla bir VS ekranı ve 3-2-1 geri sayım gelir, düello başlar. İlk 5 zafere ulaşan kazanır, sonra yeni maç kendiliğinden başlar.

- İki oyuncuda da bu oyun dosyası ve internet bağlantısı olmalı. Arkadaşına `index.html` dosyasını göndermen yeterli.
- Bağlantı eşler arasıdır (WebRTC, PeerJS). Oda kodu yalnızca iki tarayıcıyı birbirine tanıştırmak için ücretsiz PeerJS sunucusundan geçer, hesap gerekmez.
- Düelloda can 1000'dir ve iki taraf için eşittir; seviye ve yetenek ağacı hasara bonus vermez. Zirve teknikleri yetenek ağacında açtıysan kullanılabilir.
- Akıcılık için her oyuncu kendi karakterini ve canını kendisi hesaplar, rakibin hareketi yumuşatılarak gösterilir.
