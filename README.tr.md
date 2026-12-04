<div align="center">

<img src="app-icon.png" alt="SideInstaller" width="120" />

# SideInstaller

**SideStore ve LiveContainer'ı doğrudan iPhone'una yükleyin. PC gerekmiyor.**

[![Install](https://img.shields.io/badge/Install-SideInstaller-2ea44f?style=for-the-badge)](https://sideinstaller.net/)
[![Version](https://img.shields.io/badge/version-2.4.1-2669ed?style=for-the-badge)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-iOS-lightgrey?style=for-the-badge&logo=apple)](#gereksinimler)
[![License](https://img.shields.io/badge/license-Custom-orange?style=for-the-badge)](LICENSE.md)

🌐 **Language / 语言:** [English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Tiếng Việt](README.vi.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Português](README.pt-BR.md) · [Türkçe](README.tr.md)

</div>

---

> [!CAUTION]
> **SideInstaller'ı yalnızca resmi kaynaktan yükleyin.**
>
> Bu proje açık kaynaklı; yani herkes kodu çatallayabilir, Apple kimliğinizi ve parolanızı kendi sunucusuna yükleyen bir kimlik bilgisi çalma aracı ekleyebilir, yeniden derleyebilir ve aynı ad ve simgeyle yeniden dağıtabilir. Kötü niyetli bir çatal, dışarıdan gerçek uygulamayla birebir aynı görünür.
>
> Yaydığım **tek** derlemeler:
> - **Web sitesi:** https://sideinstaller.net/
> - **Depo:** https://github.com/FrizzleM/SideInstaller
>
> SideInstaller'ı başka bir siteden, AltStore kaynağından, Telegram kanalından, Discord sunucusundan, uygulama deposundan veya aynadan yüklemeyin, ne kadar resmi görünse de. Derlemelerimi açık izin olmadan yeniden dağıtmak da [lisans](LICENSE.md) kapsamında yasaktır.
>
> "sideinstaller.com" adında sahte bir site var. Bu site **meşru değil** ve büyük olasılıkla kötü amaçlı yazılım dağıtıyor. Yukarıda listelenen **resmi kaynaklardan** yalnızca indirdiğinizden emin ol.

> [!NOTE]
> **Bu çatal hakkında — yalnızca belgeler.** Bu çatal yalnızca bu yönergeleri çevirmek ve açıklamak için var; **hiçbir uygulama ikilisi** derlemiyor veya dağıtmaz; her indirme bağlantısı hâlâ yukarıdaki resmi kaynaklara işaret ediyor. Buradaki uygulamanın kaynak kodu değiştirilmemiştir. Gerçek uygulamayı her zaman https://sideinstaller.net/ adresinden alın — asla bir çataldan, aynadan veya yeniden derlenmiş IPA'dan.

---

## Bu uygulama nedir

SideStore ve LiveContainer şu anda iOS'ta yan yüklemenin en iyi yolu. Ancak büyük bir sorun var: bunların kurulumu bir PC gerektiriyor, ki birçok insanın PC'si yok. Bu yüzden SideInstaller'ı yaptım — SideStore ve LiveContainer'ı doğrudan iPhone'una kuran, PC gerektirmeyen ücretsiz ve açık kaynaklı bir iOS uygulaması.

SideInstaller kurulum sürecinin tamamını cihaz üzerinde halleder. Normalde sizi bilgisayara takıp masaüstü araçları çalıştırmaya zorlayan eşleme, provisiyonlama ve yükleme adımlarını, telefonda çalışan tek bir uygulamadan yapar. Bittiğinde kendi uygulamalarınızı yan yüklemeye hazır, tamamen çalışan bir SideStore ve LiveContainer kurulumu elde edersiniz.

Her şey basit olacak şekilde tasarlandı. Karmaşık bir yapılandırma yok, komut satırı yok, altındaki mekanizmaların nasıl çalıştığını anlamanız gerekmiyor. Uygulamayı açıp birkaç adımı izliyorsunuz, gerisini de o yapıyor. Mac ya da PC'si olmadığı için yan yükleme yapmak isteyen herkes için bu, başlamanın önündeki en büyük engeli kaldırıyor.

Açık kaynaklı olduğu için hiçbir şeye sadece sözümü güvenmeniz gerekmiyor. Tam kod herkesin okuyabileceği, denetleyebileceği veya katkıda bulunabileceği şekilde mevcut; cihazınızda tam olarak neyin çalıştığını görebilirsiniz.

## Gereksinimler

- Bir iPhone veya iPad, iOS 27+ (iOS 17.4+ için bilgisayarda oluşturulmuş bir eşleme dosyasıyla; iOS 26.4'ten itibaren bir [uzaktan eşleme dosyası](#ios-264-to-26x-a-remote-pairing-file) gerekir)
- Wi-Fi (yalnızca ilk kez)
- Apple hesabınızın kimlik bilgileri (toplanmaz)

## Nasıl kullanılır

[siboot](https://github.com/FrizzleM/siboot), SideInstaller'ı iPhone'un kendisinden, kendi Apple hesabınızla imzalayarak kurar: ne bilgisayar ne sertifika gerekir. LocalDevVPN bağlıyken a-Shell mini'de (veya a-Shell'de) tek bir komut. iOS 27 veya üzeri, Wi-Fi ve Developer Mode açık olmalı. Aynı adımları [sideinstaller.net](https://sideinstaller.net/install.html) sayfasında da bulabilirsiniz.

1. **Uygulamaları edinin.** [a-Shell mini](https://apps.apple.com/app/id1543537943) ve [LocalDevVPN](https://apps.apple.com/app/id6755608044) uygulamasını App Store'dan ücretsiz olarak kurun. Tam [a-Shell](https://apps.apple.com/app/id1473805438) da çalışır.
2. **Developer Mode'u açın**: Ayarlar › Gizlilik ve Güvenlik › Developer Mode bölümünde, ardından cihazı yeniden başlatın. Henüz orada mı değilsiniz? siboot eşlemeyi beklerken görünür; o zaman açın.
3. **siboot'yu çalıştırın.** LocalDevVPN'e bağlanıp a-Shell mini'yi açın, şunu yapıştırıp Return'e basın:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/FrizzleM/siboot/main/ashell/install.sh | sh
   ```

   siboot'u kurar ve a-Shell'de kendi sayfasını açar. a-Shell yerel ağ için sorarsa **Allow**'a dokunun. Install sekmesinde SideInstaller'ı seçip **Install**'a dokunun. İlk kez iPhone'u kendisiyle eşler: **Start pairing**'e dokun (bir Picture in Picture penceresi siboot'un çalışır kalmasını sağlar ve kodu gösterir), **Settings › Privacy & Security › Developer Mode**'u açın, altına inin, **Pair with siboot**'a dokunup iPhone parolanızı ve 6 haneli kodu girin. Ayarlar eşlendiğini söyleyince a-Shell'e dönün (sonraki çalıştırmalar kaydedilen eşlemeyi kullanır). Sonra Apple hesabınızın e-posta adresini, parolanızı ve doğrulama kodunu girin. İlk kez Apple hesabınızı **Settings › General › VPN & Device Management** altında güven. siboot çalışırken a-Shell'i açık tutun; sonrasında sadece içine `siboot` yazmanız yeterli.
4. **SideInstaller'ı açın.** LocalDevVPN bağlıyken Apple hesabınızla oturum açın ve **SideStore'u yükle** veya **SideStore + LiveContainer yükle**'e dokunun.

### Miras: kurumsal sertifikalar

iOS 27'den önce veya siboot sizin için çalışmıyorsa, yerine [sideinstaller.net/#legacy](https://sideinstaller.net/#legacy) adresindeki kurumsal sertifikalardan biriyle SideInstaller'ı kurup 4. adımdan devam edin.

### Bağlantılar

SideInstaller üç tür `sideinstaller://` bağlantısı açar ve bunlardan herhangi birinde işlem yapmadan önce sorar:

- `sideinstaller://install?url=<percent-encoded https link to an .ipa>` IPA'yı özel .ipa olarak indirir ve yükler; bir web sitesinden tek dokunuşla yükleme içindir.
- `sideinstaller://pairingFile?data=<base64 pairing file>` bir eşleme dosyasını içe aktarır. SideStore, `sidestore://pairing?urlname=sideinstaller` ile istekte bulunduğunda bir tane yanıt olarak gönderir — Eşleme dosyası kartındaki **SideStore'dan al** tam olarak bunu yapar.
- `sideinstaller://certificate?data=<base64 PKCS#12>&password=<password>` Apple, sertifikayı Apple kimliğinizdeki sertifikalar arasında listeledikten sonra SideInstaller'ın bundan sonra o sertifikayla imzalamasını sağlar. SideInstaller'ın **Use SideStore's certificate** düğmesi ("A certificate already exists" açılır penceresinde ve Sertifikalar sayfasında), SideStore'dan kendi sertifikasını şu istekle alır: `sidestore://certificate?callback_template=sideinstaller://certificate?data=$(BASE64_CERT)&password=$(PASSWORD)` (yüzde kodlanmış), böylece ücretsiz bir Apple kimliğinin tek sertifikası iki uygulamaya da hizmet eder. Bu yanıt, tekrar sorulmayan tek bağlantıdır: SideStore az önce onu dışa aktarıp aktarmamasını sormuştur.

Discord ve çoğu sohbet uygulaması yalnızca `https://` bağlantılarını tıklanabilir yapar; oraya bir yükleme bağlantısı paylaşmak için `https://sideinstaller.net/open.html?url=<percent-encoded https link to an .ipa>` adresini kullanın. Bu sayfa IPA'nın nereden indirileceğini gösterir ve bağlantıyı `sideinstaller://install` üzerine devreder; iOS uygulamayı kendiliğinden açmadığında kullanacağınız bir düğme de içerir.

### Kestirmeler

SideInstaller'ın araçları Shortcuts uygulamasında eylemlerdir; böylece bir kısayol, bir otomasyon, Eylem düğmesi veya Siri onları çalıştırabilir:

- **Konum taklidi:** Set Location (haritada seçilen bir yer, bir adres veya başka bir eylemden gelen bir konum), Set Location to Coordinates, Set Location to Saved Place, Reset Location, Get Spoofed Location, Is Location Spoofed, Play GPX Route, Travel to Place (OpenStreetMap üzerinde planlanmış, yürüyerek, bisikletle ya da her yolun hız sınırında araçla gidilen bir rota), Stop Route, Save Place ve Delete Saved Place.
- **Yan yüklenen uygulamalar:** Get Sideloaded Apps (her biri ne zaman sona ereceğini ve kaç gün kaldığını gösterir), Refresh All Apps ve Refresh App.
- **Yükleme:** Install App (SideStore, LiveContainer + SideStore, Madeira veya AltStore; kararlı veya nightly), Install IPA ve Install IPA from URL. Bunlar SideInstaller'ı açar, çünkü yükleme sırasında orada bir şey sormak için durabilir.
- **Eşleme ve diğerleri:** Get Pairing File, Import Pairing File, Install Pairing File into Apps, Show Developer Mode in Settings, Is LocalDevVPN Connected, Connect LocalDevVPN ve Get Activity Log.

Diğer eylemler uygulamanın kendi sayfaları gibi LocalDevVPN üzerinden arka planda çalışır; bu yüzden tünelin açık olması gerekir: onlardan önce bağlayın (Shortcuts'un Set VPN eylemi bunu yapabilir) veya **Gerektiğinde LocalDevVPN'i başlat**'ı açın; eylem, tüneli bağlamak için SideInstaller'da devam etmeyi ister. Kısayoldan ayarlanan bir konum, Reset Location yapılana kadar ayarlı kalır: SideInstaller onu korumak için, uygulamada bir konum ayarladığınızda olduğu gibi arka planda çalışmaya devam eder. Siri "Spoof my location to *saved place* with SideInstaller", "Reset my location with SideInstaller" ve "Refresh my apps with SideInstaller" ifadelerini bilir. Eylemlerin adları İngilizcedir; çalışırken söyledikleri ise SideInstaller'ın dilidir.

## Uyumluluk

| iOS | Uyumlu mu? |
| --- | --- |
| 27+ | ✅ Evet |
| 26.4 - 26.7 | ⚠️ Evet, ancak [uzaktan eşleme dosyası gerekir](#ios-264-to-26x-a-remote-pairing-file) ve bunun için bir PC gerekir |
| 17.4 - 26.3 | ⚠️ Evet, ancak [bir eşleme dosyası gerekir](https://docs.sidestore.io/docs/advanced/alternative#pairing) ve bunun için bir PC gerekir |
| <17.4 | ❌ Hayır |

### iOS 26.4'ten 26.x'e: uzaktan eşleme dosyası

iOS 26.4'ten itibaren iPhone, lockdown eşleme dosyalarını (jitterbugpair, `pymobiledevice3 lockdown pair` veya idevice_pair'in **Lockdown** seçeneğinden gelenler) LocalDevVPN üzerinden bağlandığı anda reddeder; ne kadar yeniler olursa olsun artık iPhone'da kullanılamazlar. Uzaktan eşleme (RPPairing) dosyası hâlâ çalışır:

1. Mac, Windows PC veya Linux bilgisayarda [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases/latest) uygulamasını açın ve iPhone'u takın. İsterse **Trust**'a dokunun.
2. iPhone'u seçin, **Remote pairing** seçeneğini belirleyin, **Create**'e tıklayın ve bitene kadar iPhone'un kilidini açık tutun.
3. **Save to file…**'e tıklayın ve dosyayı AirDrop, iCloud Drive veya bir kabloyla iPhone'a gönderin.
4. SideInstaller'da **Eşleme dosyasını içe aktar**'a (veya **Değiştir**'e) dokunup dosyayı seçin.

[iLoader](https://github.com/nab138/iloader) ile dışa aktarılmış bir eşleme dosyası (**Manage Pairing File** › **Export**) de iki türü de içerir ve aynı şekilde çalışır.

## SideInstaller güvenli mi?

SideInstaller güvenlik ve gizlilik gözetilerek yazıldı. Uygulama tamamen yerel ve açık kaynaklıdır; yani herkes tam olarak ne yaptığını inceleyebilir.

**Apple kimlik bilgileriniz cihazınızdan asla çıkmaz.** Yalnızca yerel olarak, uygulamalarınızı imzalamak ve yüklemek için kullanılır; hiçbir şekilde iletilmez, günlüğe kaydedilmez veya toplanmaz.

**Sunucu yok, analiz yok, hesap yok.** Hiçbir şey toplanmaz; hesap açmak için de bir şey gerekmiyor.

**Tamamen denetlenebilir.** Her satırı kaynak kod üzerinden doğrulanabilir.

> [!WARNING]
> Yukarıdakilerin tamamı **bu** depo ve buradan yayınlanan derlemeler için doğrudur. Bu, çatallara, yeniden imzalanmış IPalara ya da başka bir yerde bulduğunuz kopyalara uygulanan bir güvence **değildir**; bunlar içine yazdığınız Apple kimliğini çalmak üzere değiştirilmiş olabilirler. https://sideinstaller.net/ adresinden almadıysanız kimlik bilgilerinizi ona emanet etmeyin.

## Proje yapısı

| Yol | İçindekiler |
| :-- | :-- |
| `ios-app/` | SwiftUI uygulaması — arayüz, yükleme motoru, sertifika işleme, çeviriler |
| `ios-live-activity/` | Eşleme kodunu Dynamic Island'da ve Kilit Ekranında çizen widget uzantısı |
| `ios-tests/` | Uygulamanın birim testleri (`SideInstallerTests`) |
| `rust-core/` | `SideInstallerFFI.xcframework` içine derlenen Rust çekirdeği |
| `scripts/` | Derleme, kontrol ve yayın betikleri |
| `.github/` | Çekme isteklerini kontrol eden, imzasız IPA'yı derleyen, sürüm olarak yayınlayan ve imzalayana ileten iş akışları |

İmzalı derlemeler ve yükleme sayfası [FrizzleM/SideInstaller-Signed](https://github.com/FrizzleM/SideInstaller-Signed) depoda: her sürümün IPA'sını her sertifikayla imzalar, imzalı IPA'ları kendi sürümü olarak ekler ve [sideinstaller.net](https://sideinstaller.net/) adresini dağıtır. Hiçbir IPA hiçbir depoya asla eklenmez.

SideInstaller'ı [iPhone'un kendisinden kuran](#nasıl-kullanılır) siboot, [FrizzleM/siboot](https://github.com/FrizzleM/siboot) depodadır. 2.0.0'den beri a-Shell için kendi motoruna sahip bir Python programdır, bu yüzden buradaki bir değişiklik ona ulaşmaz. Şimdiye kadar kullanılan rootshell derlemesi bu deponun satıcı crate'lerini, tek bir commit'e sabitlenmiş bir alt modül üzerinden derledi.

## Katkıda bulunma

Sorun ve çekme istekleri memnuniyetle karşılanır. Bir hata bildiriyorsanız lütfen iOS sürümünü, uygulama sürümünü ve hatanın hangi adımda meydana geldiğini ekleyin.

Her çekme isteği `checks` iş akışı tarafından kontrol edilir: Rust testleri ve clippy, uygulamanın birim testleriyle bir simülatör derlemesi ve çeviriler (uygulamaya eklenen her dizenin her `ios-app/*Strings.swift` dosyasında bir girdisi olması gerekir). Aynı kontroller Mac'te `scripts/test-rust.sh`, `scripts/check-ios.sh` (Xcode projesini ürettiği için temiz bir klonda) ve `scripts/check_translations.py` ile çalışır.

## Lisans

[LICENSE.md](LICENSE.md) dosyasına bakın. Kısaca: **kaynak kodu** kaynak göstererek, ticari olmayan amaçlarla okuyabilir, değiştirebilir ve paylaşabilirsiniz. Resmî derlemeleri (IPA'ları) yeniden dağıtmak veya projeyi herhangi bir biçimde ticari olarak kullanmak yazılı izin gerektirir.

<div align="center">

**SideInstaller, [FrizzleM](https://github.com/FrizzleM) tarafından** · Bu çataldaki belge çevirileri topluluk katkılarıdır; uygulamanın telif hakkı © FrizzleM'de kalır.

</div>