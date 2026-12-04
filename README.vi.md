<div align="center">

<img src="app-icon.png" alt="SideInstaller" width="120" />

# SideInstaller

**Cài đặt SideStore và LiveContainer trực tiếp trên iPhone của bạn. Không cần máy tính.**

[![Install](https://img.shields.io/badge/Install-SideInstaller-2ea44f?style=for-the-badge)](https://sideinstaller.net/)
[![Version](https://img.shields.io/badge/version-2.4.1-2669ed?style=for-the-badge)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-iOS-lightgrey?style=for-the-badge&logo=apple)](#yêu-cầu)
[![License](https://img.shields.io/badge/license-Custom-orange?style=for-the-badge)](LICENSE.md)

🌐 **Language / 语言:** [English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Tiếng Việt](README.vi.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Português](README.pt-BR.md) · [Türkçe](README.tr.md)

</div>

---

> [!CAUTION]
> **Chỉ cài đặt SideInstaller từ nguồn chính thức.**
>
> Dự án này là mã nguồn mở, nghĩa là bất kỳ ai cũng có thể fork mã, chèn một phần mềm đánh cắp thông tin đăng nhập
> để tải Apple ID và mật khẩu của bạn lên máy chủ của họ, dựng lại rồi phát hành lại với cùng tên và biểu tượng. Một fork độc hại
> trông bên ngoài giống hệt ứng dụng thật.
>
> **Những bản dựng duy nhất tôi phát hành là:**
> - **Trang web:** https://sideinstaller.net/
> - **Kho mã:** https://github.com/FrizzleM/SideInstaller
>
> Đừng cài SideInstaller từ bất kỳ trang web nào khác, nguồn AltStore, kênh Telegram, máy chủ Discord,
> kho ứng dụng hay bản mirror nào, dù trông có vẻ chính thức đến đâu. Việc phát hành lại các bản dựng của tôi mà không có sự đồng ý rõ ràng cũng bị
> [giấy phép](LICENSE.md) cấm.
>
> Có một trang web giả mạo tên là “sideinstaller.com”. Trang này **không hợp lệ** và rất có thể đang cung cấp phần mềm độc hại. Hãy đảm bảo
> bạn chỉ tải từ **nguồn chính thức** được liệt kê ở trên.

> [!NOTE]
> **Về fork này — chỉ là tài liệu.** Fork này chỉ tồn tại để dịch và làm rõ các
> hướng dẫn này. Nó build và phát hành **không có bản nhị phân ứng dụng nào**; mọi liên kết tải xuống vẫn trỏ tới
> các nguồn chính thức ở trên. Mã nguồn ứng dụng ở đây không bị sửa đổi. Luôn lấy ứng dụng thật từ
> https://sideinstaller.net/ — không bao giờ từ fork, mirror hay IPA được dựng lại.

---

## SideInstaller là gì

SideStore và LiveContainer hiện là cách tốt nhất để sideload trên iOS. Tuy nhiên, có một vấn đề lớn: cài đặt chúng cần máy tính, trong khi nhiều người không có. Đó là lý do tôi tạo SideInstaller, một ứng dụng iOS miễn phí và mã nguồn mở cài đặt chúng trực tiếp trên iPhone, không cần máy tính.

SideInstaller xử lý toàn bộ quá trình thiết lập ngay trên thiết bị. Ứng dụng lo các bước ghép nối, cấp phát và cài đặt mà trước đây buộc bạn phải cắm vào máy tính và chạy các công cụ trên máy tính để bàn — tất cả trong một ứng dụng duy nhất chạy ngay trên điện thoại. Khi xong, bạn có một cài đặt SideStore và LiveContainer hoàn chỉnh, sẵn sàng sideload ứng dụng của riêng mình.

Toàn bộ được xây dựng để đơn giản. Không có cấu hình rắc rối, không dùng dòng lệnh, và không cần hiểu cách các cơ chế bên dưới hoạt động. Bạn chỉ mở ứng dụng, làm theo vài bước rồi để ứng dụng lo phần còn lại. Với bất kỳ ai từng muốn sideload nhưng không có Mac hay PC, đây là rào cản lớn nhất để bắt đầu mà mình đã gỡ bỏ.

Và vì là mã nguồn mở, bạn không phải tin lời tôi. Toàn bộ mã nguồn đều công khai để bất kỳ ai đọc, kiểm tra hoặc đóng góp, nên bạn có thể thấy chính xác những gì đang chạy trên thiết bị của mình.

## Yêu cầu

- Một iPhone hoặc iPad chạy iOS 27+ (iOS 17.4+ với một tệp ghép nối được tạo trên máy tính; từ
  iOS 26.4, cần một tệp ghép nối từ xa [xem bên dưới](#ios-264-đến-26x-tệp-ghép-nối-từ-xa))
- Wi-Fi (chỉ lần đầu)
- Thông tin đăng nhập tài khoản Apple của bạn (không được thu thập)

## Cách sử dụng

[siboot](https://github.com/FrizzleM/siboot) cài SideInstaller ngay từ iPhone, ký bằng tài khoản Apple của chính bạn: không cần máy tính và không cần chứng chỉ. Chỉ một lệnh trong a-Shell mini (hoặc
a-Shell), với LocalDevVPN đã kết nối. Bạn cần iOS 27 trở lên, Wi-Fi và Chế độ nhà phát triển đã bật.
[sideinstaller.net](https://sideinstaller.net/install.html) trình bày các bước tương tự.

1. **Lấy ứng dụng.** Cài [a-Shell mini](https://apps.apple.com/app/id1543537943) và
   [LocalDevVPN](https://apps.apple.com/app/id6755608044), đều miễn phí trên App Store. Toàn bộ
   [a-Shell](https://apps.apple.com/app/id1473805438) cũng hoạt động.
2. **Bật Chế độ nhà phát triển** trong Cài đặt › Quyền riêng tư & Bảo mật › Chế độ nhà phát triển, rồi khởi động lại. Chưa
   thấy? Nó xuất hiện khi siboot đang chờ ghép nối, nên hãy bật vào lúc đó.
3. **Chạy siboot.** Kết nối LocalDevVPN, rồi mở a-Shell mini, dán đoạn này và nhấn Return:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/FrizzleM/siboot/main/ashell/install.sh | sh
   ```

   Nó cài siboot và mở trang của nó trong a-Shell. Nhấn **Allow** khi a-Shell hỏi quyền truy cập mạng cục bộ. Chọn SideInstaller ở tab
   Install rồi nhấn **Install**. Lần đầu, nó ghép nối iPhone với chính nó: nhấn **Start pairing** (một cửa sổ Picture in Picture giữ siboot chạy và hiển thị
   mã), mở **Cài đặt › Quyền riêng tư & Bảo mật › Chế độ nhà phát triển**, cuộn xuống cuối, nhấn
   **Pair with siboot**, rồi nhập mật mã và mã 6 chữ số. Quay lại a-Shell khi Cài đặt báo đã ghép nối (các lần sau dùng tệp ghép nối
   đã lưu). Sau đó nhập email, mật khẩu và mã xác minh của tài khoản Apple. Lần đầu, tin cậy tài khoản Apple của bạn trong **Cài đặt ›
   Chung › VPN & Quản lý thiết bị**. Giữ a-Shell mở trong khi siboot chạy; các lần sau chỉ gõ
   `siboot` trong đó.
4. **Mở SideInstaller.** Với LocalDevVPN đã kết nối, đăng nhập bằng tài khoản Apple của bạn và nhấn
   **Install SideStore** hoặc **Install SideStore + LiveContainer**.

### Cài đặt cũ: chứng chỉ doanh nghiệp

Trước iOS 27, hoặc nếu siboot không hoạt động với bạn, hãy cài SideInstaller bằng một trong các chứng chỉ doanh nghiệp tại [sideinstaller.net/#legacy](https://sideinstaller.net/#legacy) thay vào đó, rồi tiếp tục từ bước 4.

### Liên kết

SideInstaller mở ba loại liên kết `sideinstaller://` và hỏi trước khi thực hiện bất kỳ liên kết nào:

- `sideinstaller://install?url=<percent-encoded https link to an .ipa>` tải IPA về dưới dạng .ipa tuỳ chọn và cài đặt nó, dùng để cài đặt một chạm từ một trang web.
- `sideinstaller://pairingFile?data=<base64 pairing file>` nhập một tệp ghép nối. Khi được yêu cầu với `sidestore://pairing?urlname=sideinstaller`, SideStore gửi lại một tệp — đây chính là việc **Get it from SideStore** trên thẻ Tệp ghép nối.
- `sideinstaller://certificate?data=<base64 PKCS#12>&password=<password>` khiến SideInstaller ký
  bằng chứng chỉ đó từ nay về sau, sau khi Apple liệt kê nó trong các chứng chỉ của Apple ID của bạn.
  **Use SideStore's certificate** (trong hộp thoại “Đã có một chứng chỉ” và trên trang Chứng chỉ) yêu cầu SideStore gửi chứng chỉ của mình qua
  `sidestore://certificate?callback_template=sideinstaller://certificate?data=$(BASE64_CERT)&password=$(PASSWORD)`
  (đã mã hóa phần trăm), để một chứng chỉ của một Apple ID miễn phí phục vụ cả hai ứng dụng. Đó là liên kết duy nhất không hỏi lại: SideStore vừa hỏi xem có xuất chứng chỉ hay không.

Discord và hầu hết các ứng dụng trò chuyện chỉ cho liên kết `https://` có thể nhấn, nên để đăng liên kết cài đặt ở đó hãy dùng
`https://sideinstaller.net/open.html?url=<percent-encoded https link to an .ipa>`. Trang đó hiển thị
nguồn tải IPA và chuyển nó cho `sideinstaller://install`, kèm một nút bấm cho trường hợp iOS
không tự mở ứng dụng.

### Phím tắt

Các công cụ của SideInstaller là các action trong ứng dụng Phím tắt, nên một phím tắt, một tự động hóa,
nút Action hay Siri đều có thể chạy chúng:

- **Giả lập vị trí:** Set Location (một địa điểm chọn trên bản đồ, một địa chỉ hoặc một vị trí từ
  action khác), Set Location to Coordinates, Set Location to Saved Place, Reset Location, Get
  Spoofed Location, Is Location Spoofed, Play GPX Route, Travel to Place (một tuyến lập trên
  OpenStreetMap, đi bộ, đạp xe hoặc lái xe theo tốc độ giới hạn của từng con đường), Stop Route, Save Place và
  Delete Saved Place.
- **Ứng dụng sideload:** Get Sideloaded Apps (mỗi ứng dụng kèm ngày hết hạn và số ngày còn lại),
  Refresh All Apps và Refresh App.
- **Cài đặt:** Install App (SideStore, LiveContainer + SideStore, Madeira hoặc AltStore, bản ổn định hoặc
  nightly), Install IPA và Install IPA from URL. Các action này mở SideInstaller, vì quá trình cài đặt có thể
  dừng lại để hỏi điều gì đó ở đó.
- **Ghép nối và các tính năng khác:** Get Pairing File, Import Pairing File, Install Pairing File into Apps,
  Show Developer Mode in Settings, Is LocalDevVPN Connected, Connect LocalDevVPN và Get Activity
  Log.

Các action còn lại chạy ở chế độ nền, qua LocalDevVPN như các trang của chính ứng dụng, nên đường hầm của nó phải
đã sẵn: hãy kết nối trước khi chạy (action Set VPN của Phím tắt có thể làm việc đó), hoặc bật
**Bắt đầu LocalDevVPN khi cần**, và action sẽ hỏi để tiếp tục trong SideInstaller cho đến khi kết nối. Một vị trí đặt từ một
phím tắt sẽ giữ nguyên cho đến khi Reset Location: SideInstaller vẫn chạy nền để giữ nó, giống như khi bạn đặt một
vị trí trong ứng dụng. Siri hiểu “Spoof my location to *saved place* with
SideInstaller”, “Reset my location with SideInstaller” và “Refresh my apps with SideInstaller”.
Tên các action bằng tiếng Anh; nội dung chúng nói khi chạy thì theo ngôn ngữ của SideInstaller.

## Khả năng tương thích

| iOS | Có tương thích không? |
| --- | --- |
| 27+ | ✅ Có |
| 26.4 - 26.7 | ⚠️ Có, nhưng [cần một tệp ghép nối từ xa](#ios-264-đến-26x-tệp-ghép-nối-từ-xa), và việc đó cần PC |
| 17.4 - 26.3 | ⚠️ Có, nhưng [cần một tệp ghép nối](https://docs.sidestore.io/docs/advanced/alternative#pairing), và việc đó cần PC |
| <17.4 | ❌ Không |

### iOS 26.4 đến 26.x: tệp ghép nối từ xa

Từ iOS 26.4, iPhone ngắt kết nối với các tệp ghép nối lockdown (từ jitterbugpair,
`pymobiledevice3 lockdown pair` hoặc **Lockdown** của idevice_pair) ngay khi chúng kết nối qua
LocalDevVPN, nên không thể dùng các tệp đó trên iPhone nữa, dù mới đến đâu. Một tệp ghép nối từ xa (RPPairing)
vẫn hoạt động:

1. Trên một máy Mac, PC Windows hoặc máy Linux, mở [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases/latest)
   và cắm iPhone vào. Nhấn **Trust** nếu nó hỏi.
2. Chọn iPhone, chọn **Remote pairing**, bấm **Create** và giữ iPhone mở khóa cho đến
   khi xong.
3. Bấm **Save to file…** rồi gửi tệp sang iPhone qua AirDrop, iCloud Drive hoặc cáp.
4. Trong SideInstaller, nhấn **Import pairing file** (hoặc **Replace**) rồi chọn tệp.

Một tệp ghép nối xuất từ [iLoader](https://github.com/nab138/iloader) (**Manage Pairing File** ›
**Export**) chứa cả hai loại và cũng dùng được.

## SideInstaller có an toàn không?

SideInstaller được xây dựng với sự an toàn và quyền riêng tư trong tâm. Ứng dụng hoàn toàn chạy cục bộ và là mã nguồn mở, nghĩa là
bất kỳ ai cũng có thể kiểm tra chính xác những gì nó làm.

**Thông tin đăng nhập Apple của bạn không bao giờ rời khỏi thiết bị.** Chúng được dùng cục bộ, chỉ để ký và cài đặt
ứng dụng của bạn, và không bao giờ được truyền đi, ghi nhật ký hay thu thập dưới bất kỳ hình thức nào.

**Không có máy chủ, không có phân tích, không cần tài khoản.** Không có gì được thu thập và không có gì để đăng ký.

**Hoàn toàn có thể kiểm chứng.** Mọi dòng mã đều có thể được xác minh trong mã nguồn.

> [!WARNING]
> Tất cả những điều trên đúng với **kho lưu trữ này** và các bản dựng được phát hành từ đó. Đó **không** phải là sự đảm bảo
> áp dụng cho các fork, IPA ký lại hay bản sao bạn tìm thấy ở nơi khác — những bản đó có thể bị sửa để đánh cắp
> Apple ID bạn nhập vào. Nếu bạn không lấy từ
> https://sideinstaller.net/, đừng tin tưởng nó với
> thông tin đăng nhập của bạn.

## Cấu trúc dự án

| Đường dẫn | Nội dung |
| :-- | :-- |
| `ios-app/` | Ứng dụng SwiftUI — giao diện, cơ chế cài đặt, xử lý chứng chỉ, bản dịch |
| `ios-live-activity/` | Tiện ích vẽ mã ghép nối trong Dynamic Island và trên Màn hình khóa |
| `ios-tests/` | Các bài kiểm tra đơn vị của ứng dụng (`SideInstallerTests`) |
| `rust-core/` | Lõi Rust được biên dịch thành `SideInstallerFFI.xcframework` |
| `scripts/` | Tập lệnh build, kiểm tra và phát hành |
| `.github/` | Các workflow kiểm tra pull request, build IPA chưa ký, phát hành nó dưới dạng một release và chuyển cho bên ký |

Các bản dựng đã ký và trang cài đặt nằm trong [FrizzleM/SideInstaller-Signed](https://github.com/FrizzleM/SideInstaller-Signed):
kho này ký IPA của mỗi bản phát hành bằng từng chứng chỉ, đính kèm các IPA đã ký vào một release của riêng nó và
triển khai [sideinstaller.net](https://sideinstaller.net/). Không IPA nào được commit vào một trong hai kho.

siboot, công cụ cài SideInstaller [ngay từ iPhone](#cách-sử-dụng),
nằm trong [FrizzleM/siboot](https://github.com/FrizzleM/siboot). Từ 2.0.0, đây là một chương trình Python cho
a-Shell với bộ engine riêng, nên một thay đổi ở đây không ảnh hưởng đến nó. Bản rootshell đã ngừng phát hành của nó đã biên dịch các crate được vendored trong kho này qua một submodule khóa ở một commit cụ thể.

## Đóng góp

Rất hoan nghênh các issue và pull request. Nếu bạn báo lỗi, hãy kèm phiên bản iOS, phiên bản ứng dụng
và bước mà lỗi xảy ra.

Mọi pull request đều được workflow `checks` kiểm tra: các bài test và clippy của Rust, một bản dựng simulator kèm
các bài test đơn vị của ứng dụng, và bản dịch (một chuỗi thêm vào ứng dụng cần có mục trong từng
`ios-app/*Strings.swift`). Các kiểm tra tương tự chạy trên Mac với `scripts/test-rust.sh`,
`scripts/check-ios.sh` (trong một bản clone sạch, vì tập lệnh này tạo dự án Xcode) và
`scripts/check_translations.py`.

## Giấy phép

Xem [LICENSE.md](LICENSE.md). Tóm lại: bạn có thể đọc, sửa và chia sẻ **mã nguồn**, kèm ghi nhận tác giả,
cho mục đích phi thương mại. Phát hành lại các bản dựng chính thức (IPA) hay kiếm tiền từ dự án dưới bất kỳ
hình thức nào đều cần sự cho phép bằng văn bản.

<div align="center">

**SideInstaller bởi [FrizzleM](https://github.com/FrizzleM)** · Bản dịch tài liệu trong fork này là đóng góp của cộng đồng; ứng dụng vẫn thuộc © FrizzleM.

</div>
