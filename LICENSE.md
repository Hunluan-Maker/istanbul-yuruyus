# Lisans

**Oyunun kodu:** © 2026 Kadir Canyak. Tüm hakları saklıdır. Yazılı izin olmadan kopyalanamaz, değiştirilemez ve yayımlanamaz. Bu not aşağıdaki üçüncü taraf içerikleri ve harita verisini kapsamaz; onlar kendi lisanslarına tabidir.

# Kaynaklar

- **Harita verisi** (`veri/`): © OpenStreetMap katkıda bulunanlar, [ODbL 1.0](https://www.openstreetmap.org/copyright). `veri/kadikoy.json`, `veri/beyoglu.json` ve `veri/*-uzak.json` bu veriden türetilmiştir ve aynı lisansla paylaşılır.
- **Haritada çizilmemiş binalar ve karşı kıyılar** (`veri/*.json`): Overture Maps Foundation, buildings teması, ODbL 1.0 (OpenStreetMap katkıda bulunanlar ve Microsoft ML Buildings).
- **Ağaçların yeri ve boyu** (`veri/*.json`, `agac`): High Resolution Canopy Height Maps v2, Meta ve World Resources Institute, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr) (https://registry.opendata.aws/dataforgood-fb-forestsv2/). Ağaç tepeleri `araclar/derle.py` ile seçildi, duvar ve yola denk gelen gövdeler kaydırıldı.
- **Tescilli tarihi yapılar, çeşmeler ve atık noktaları** (`veri/kadikoy.json`): [Kadıköy Belediyesi Açık Veri Portalı](https://acikveri.kadikoy.bel.tr) (Kültür Varlıkları Envanteri, ambalaj atığı, cam kumbarası, su sebili), CC BY 4.0. Beyoğlu'ndaki tarihi yapı, çeşme ve heykeller: [Wikidata](https://www.wikidata.org), CC0 1.0.
- **Haydarpaşa Garı, Boğa Heykeli, Taksim Camii, Sent Antuan Kilisesi ve Galata Köprüsü modelleri** (`asset/haydarpasa.json`, `boga.json`, `taksimcamii.json`, `antuan.json`, `koprugoz.json` ve dokuları): bu proje için Blender'da kodla kuruldu. Oranlar için Wikimedia Commons fotoğraflarına bakıldı; hiçbir fotoğraf veya hazır model kullanılmadı.
- **Beşiktaş’ın simge yapıları** (`asset/stad.json`, `dolmabahce.json`, `dolcami.json`, `besanit.json` ve dokuları): bu proje için Blender'da kodla kuruldu (`araclar/stad.py`, `dolmabahce.py`, `dolcami.py`, `besanit.py`). İzler OpenStreetMap'ten; oranlar için Wikimedia Commons fotoğraflarına bakıldı, hiçbir fotoğraf, logo veya hazır model kullanılmadı.
- **Cephe parçaları ve sokak nesneleri** (`asset/cephe.json`, `asset/nesne.json` ve dokuları): bu proje için Blender'da kodla kuruldu (`araclar/cephe.py`, `araclar/nesne.py`).
- **İşyeri adları ve türleri** (`veri/*.json`, `isyeri`): OpenStreetMap (ODbL 1.0) ve Overture Maps Foundation, places teması: Meta, Microsoft ve öteki katkıcılar [CDLA Permissive 2.0](https://cdla.dev/permissive-2-0/), AllThePlaces CC0 1.0, Foursquare Open Source Places © 2024 Foursquare Labs, Inc. [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0). Kayıtlar süzüldü, kısaltıldı ve en yakın cepheye yerleştirildi. İşletme adları sahiplerine aittir; oyunun bu işletmelerle bağlantısı yoktur, logo kullanılmaz.
- **Bina gözlemleri** (`veri/gozlem.json`): Kat, renk, pencere düzeni ve dükkân türü, "İstanbul Kadıköy Bustling Streets Walking Tour 4K UHD" (Walking Tours TV, Eylül 2022 çekimi, https://youtu.be/CU_vfGqQmuA) izlenerek elle not alındı. Videodan görüntü, kare veya ses kullanılmadı; proje kanalla bağlantılı değildir.
- **Kadıköy'ün kat, renk ve tabela ölçümleri** (`veri/olcum-kadikoy.json`): Panoramax'taki 360° sokak fotoğraflarından `araclar/kesit.py` ve `araclar/olc.py` ile ölçüldü. Fotoğraflar: p20r4h08zu8 ve Panoramax katkıcıları, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.tr) (https://panoramax.fr). Fotoğrafların kendisi projede yoktur.
- **Yükseklik** (`veri/yukseklik-*.png`): AWS Terrain Tiles (Terrarium), Mapzen/Tilezen. Kaynakları: [atıf listesi](https://github.com/tilezen/joerd/blob/master/docs/attribution.md).
- **Boğa meydanı ve Bahariye** (`veri/gozlem.json`, `js/sokak.js`): Aşağıdaki Wikimedia Commons fotoğraflarına bakılarak not edildi; fotoğrafların kendisi projede yoktur.
  - [Altıyol Tramvay İstasyonu T3 2025.jpg](https://commons.wikimedia.org/wiki/File:Alt%C4%B1yol_Tramvay_%C4%B0stasyonu_T3_2025.jpg)
  - [Altıyol.jpg](https://commons.wikimedia.org/wiki/File:Alt%C4%B1yol.jpg)
  - [Altıyol - panoramio.jpg](https://commons.wikimedia.org/wiki/File:Alt%C4%B1yol_-_panoramio.jpg), M. PINARCI, CC BY-SA 3.0
  - [Kadıköy Boğa Heykeli 1574](https://commons.wikimedia.org/wiki/File:%C4%B0stanbul_-_Kad%C4%B1k%C3%B6y_Bo%C4%9Fa_Heykeli_1574.jpg) ve [1575](https://commons.wikimedia.org/wiki/File:%C4%B0stanbul_-_Kad%C4%B1k%C3%B6y_Bo%C4%9Fa_Heykeli_1575.jpg), Phyrexian, CC BY-SA 4.0
  - [Kadıköy Bahariye Street.jpg](https://commons.wikimedia.org/wiki/File:Kad%C4%B1k%C3%B6y_Bahariye_Street.jpg), Antoloji, CC BY-SA 4.0
- **Beyoğlu'nun simge yapıları ve cephe renkleri** (`js/simge.js`, `js/semt.js`): Kodla modellendi. Oran ve renkler için aşağıdaki Wikimedia Commons fotoğraflarına bakıldı; fotoğrafların kendisi projede yoktur.
  - [Galatasaray Square and Istıklal Avenue during a curfew.jpg](https://commons.wikimedia.org/wiki/File%3AGalatasaray_Square_and_Ist%C4%B1klal_Avenue_during_a_curfew.jpg), Myrat, CC BY-SA 4.0
  - [Istanbul, Turkey (November 2023) - 429.jpg](https://commons.wikimedia.org/wiki/File%3AIstanbul%2C_Turkey_%28November_2023%29_-_429.jpg), Another Believer, CC BY-SA 4.0
  - [Istanbul asv2020-02 img44 Beyoğlu Municipality.jpg](https://commons.wikimedia.org/wiki/File%3AIstanbul_asv2020-02_img44_Beyo%C4%9Flu_Municipality.jpg), A.Savin, FAL
  - [Building at Kuloğlu Faik Paşa Caddesi No. 15.jpg](https://commons.wikimedia.org/wiki/File%3ABuilding_at_Kulo%C4%9Flu_Faik_Pa%C5%9Fa_Caddesi_No._15.jpg), Vano111ru, CC BY-SA 4.0
  - [Arif Bey Apartmanı, Kuloğlu.jpg](https://commons.wikimedia.org/wiki/File%3AArif_Bey_Apartman%C4%B1%2C_Kulo%C4%9Flu.jpg), Özgür Arda BAYRAM</a, CC BY-SA 3.0
  - [Konut — Pürtelaş Hasan Efendi, Lenger, 21.jpg](https://commons.wikimedia.org/wiki/File%3AKonut_%E2%80%94_P%C3%BCrtela%C5%9F_Hasan_Efendi%2C_Lenger%2C_21.jpg), Özgür Arda BAYRAM</a, CC BY-SA 3.0
  - [Galata Kulesi (07052023).jpg](https://commons.wikimedia.org/wiki/File%3AGalata_Kulesi_%2807052023%29.jpg), HuseynAZE99, CC BY-SA 4.0
  - [Galata tower 01 23.jpg](https://commons.wikimedia.org/wiki/File%3AGalata_tower_01_23.jpg), GrandEscogriffe, CC BY-SA 4.0
  - [St. Anthony of Padua Church - Beyoğlu, İstanbul, Turkey - October 10, 2025.jpg](https://commons.wikimedia.org/wiki/File%3ASt._Anthony_of_Padua_Church_-_Beyo%C4%9Flu%2C_%C4%B0stanbul%2C_Turkey_-_October_10%2C_2025.jpg), Giorgio Galeotti, CC BY-SA 4.0
  - [Taksim Square Beyoğlu, İstanbul 2023.05.07.jpg](https://commons.wikimedia.org/wiki/File%3ATaksim_Square_Beyo%C4%9Flu%2C_%C4%B0stanbul_2023.05.07.jpg), Wiki leylek, CC BY 4.0
  - [Taksim Cumhuriyet Anıtı 2018-08-21 12.08.21 1791884879.JPG](https://commons.wikimedia.org/wiki/File%3ATaksim_Cumhuriyet_An%C4%B1t%C4%B1_2018-08-21_12.08.21_1791884879.JPG), Antonina Vyshnevska, CC BY-SA 4.0
  - [İstanbul (20.03.2023) 44.jpg](https://commons.wikimedia.org/wiki/File%3A%C4%B0stanbul_%2820.03.2023%29_44.jpg), Gargarapalvin, CC BY 4.0
  - [Istanbul, Turkey (November 2023) - 659.jpg](https://commons.wikimedia.org/wiki/File%3AIstanbul%2C_Turkey_%28November_2023%29_-_659.jpg), Another Believer, CC BY-SA 4.0
- **Galata Kulesi modeli** (`asset/galata.json`, `asset/doku/galata.webp`): bu proje için Blender'da kodla kuruldu (`araclar/galata.py`); hazır model veya fotoğraf dokusu içermez.
- **Lamba** (`asset/esya.json`): KayKit City Builder Bits, Kay Lousberg, CC0. Bkz. `asset/KAYKIT-LISANS.txt`.
- **Manav kasaları** (`asset/lokanta.json`): KayKit Restaurant Bits, Kay Lousberg, CC0. Bkz. `asset/KAYKIT-LOKANTA-LISANS.txt`.
- **Yüzey dokuları** (`asset/doku/*.jpg`): ambientCG, CC0 1.0: Asphalt009, PavingStones029, PavingStones109, PavingStones001, PavingStones134, PaintedPlaster017, PaintedPlaster012, Bricks012 (https://ambientcg.com, lisans: https://docs.ambientcg.com/license). `araclar/doku.py` ile küçültüldü.
- **İnsanlar** (`asset/kisi.json`, `asset/kisi2.json`, `asset/doku/kisi-*.webp`): Microsoft Rocketbox, Copyright (c) 2020 Microsoft, MIT lisansı (https://github.com/microsoft/Microsoft-Rocketbox). Lisans metni: `asset/ROCKETBOX-LISANS.txt`. İskelet ve ağlar bu oyun için küçültüldü.
- **Yürüme, koşma, durma ve konuşma hareketleri** (`asset/hareket.json`): The data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217. Ticari üründe kullanılabilir; ham hareket verisi tek başına satılamaz. BVH çevirisi: Bruce Hahne (cgspeed.com).
- **Satma, dinleme, alkış, oturma ve bekleme hareketleri** (`asset/hareket2.json`): Microsoft Rocketbox, Copyright (c) 2020 Microsoft, MIT lisansı. `araclar/hareket2.py` ile aktarıldı.
- **Oturma, telefon ve kol kavuşturma duruşları** (`asset/hareket.json`): Quaternius Universal Animation Library 1 ve 2 (Standard), CC0 1.0.
- **Perde ve stor dokusu** (`asset/doku/perde.png`): Quaternius Downtown City MegaKit, CC0 1.0.
- **Levha, grafiti, afiş, reklam ve tabelalar** (`js/etiket.js`): bu proje için kodla çizildi; gerçek marka, afiş veya grafiti kopyası değildir.
- **Otomobiller, taksi, SUV, panelvan, dolmuş ve otobüs** (`asset/arac.json`, `asset/doku/arac-b.webp`): bu proje için Blender'da kodla kuruldu (`araclar/oto.py`). Belirli bir marka veya model kopyalanmadı.
- **Tramvay, vapur, motosiklet ve scooter** (`asset/arac.json`, `asset/doku/arac-a.webp`): mint.gg, CC0 1.0 (https://mint.gg/free-3d-models). `araclar/arac.mjs` ile küçültüldü ve renkleri uyarlandı.
- **Satıcı arabaları, sokak sanatçıları, kediler, köpekler, güvercinler, banklar, saksılar, çocuk parkı, bisikletler, tekneler ve çatı eşyası** (`asset/canli.json`, `asset/doku/canli-*.webp`): mint.gg, CC0 1.0. Model adları `araclar/sokak-liste.mjs` içindedir.
- **Dükkân ve ev içi eşyaları** (`asset/ic.json`, `asset/doku/ic-*.webp`): mint.gg, CC0 1.0. Model adları `araclar/ic-liste.mjs` içindedir; `araclar/pisir.py` ile küçültüldü.
- **Dükkân ve ev içi zemin ve duvarları** (`asset/doku/oda.webp`): ambientCG, CC0 1.0: WoodFloor007, WoodFloor016, WoodFloor010, Tiles014, Terrazzo012, Marble004, Tiles010, Tiles131, Tiles107, Planks014, PaintedPlaster017, Carpet012, Concrete016, Tiles036, Bricks012, Terrazzo005.
- **Raf ürünleri, menüler, afişler, kitap kapakları** (`js/mekan.js`): bu proje için kodla çizildi; ürün adları uydurmadır.
- **Ağaçlar** (`asset/agac.json`, `asset/doku/agac.webp`): ez-tree, Copyright (c) 2024 Daniel Greenheck, MIT lisansı (https://github.com/dgreenheck/ez-tree). Lisans metni: `asset/EZTREE-LISANS.txt`. Kabuk dokusu: Poly Haven, bark_willow_02, CC0.
- **Sokak müziği** (`asset/ses/{akordeon,keman,cello,gitar,saks}.mp3`): `araclar/muzik.py` ile üretildi. Çalgı sesleri: Fluid R3 GM SoundFont, Frank Wen, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/us/) (https://github.com/gleitz/midi-js-soundfonts). Akordeon, gitar ve saksafon parçaları bu oyun için yazıldı; keman Pachelbel'in Re majör Kanon'unu, çello Bach'ın 1. süit prelüdünü çalar (telif süresi dolmuş eserler).
- **Sesler** (`asset/ses/`, müzik dışındakiler): OpenGameArt, CC0 1.0. Adımlar: Fantozzi's Footsteps ve Kenney Impact Sounds (https://kenney.nl/assets/impact-sounds, CC0) birleşimi; martılar: Solo Seagull Sound Effects; şehir: Misc SFX Pack; trafik: 100 CC0 SFX #2; deniz: Sea and River Wave Sounds; kedi: Meow ve Baby Animals Sounds Pack; vapur: Foghorn; menü: Menu Sounds ve 10 Clicks and Switches. Tramvay çanı kodla üretilir.
- **Pencere çizimleri, dükkân içleri, kafe masa ve sandalyeleri, simit ve kestane arabası, tezgâhlar, tablolar, Boğa**: bu proje için kodla üretildi (`js/`).
- **three.js** r147: MIT.

Kaydı olmayan cephelere cadde dokusuna göre dükkân eklenir; bunların tabelasında ad değil tür yazar. Ayarlardaki "Dükkân adları: Uydurma" seçeneği gerçek adların yerine oyunun kendi adlarını koyar.
