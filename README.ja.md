<div align="center">

<img src="app-icon.png" alt="SideInstaller" width="120" />

# SideInstaller

**iPhone に SideStore と LiveContainer を直接インストール — パソコンは不要です。**

[![Install](https://img.shields.io/badge/Install-SideInstaller-2ea44f?style=for-the-badge)](https://sideinstaller.net/)
[![Version](https://img.shields.io/badge/version-2.4.1-2669ed?style=for-the-badge)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-iOS-lightgrey?style=for-the-badge&logo=apple)](#必要なもの)
[![License](https://img.shields.io/badge/license-Custom-orange?style=for-the-badge)](LICENSE.md)

🌐 **Language / 语言:** [English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Tiếng Việt](README.vi.md) · [Français](README.fr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Português](README.pt-BR.md) · [Türkçe](README.tr.md)

</div>

---

> [!CAUTION]
> **SideInstaller は公式の入手元からのみインストールしてください。**
>
> このプロジェクトはオープンソースです。つまり、誰でもコードを fork し、あなたの Apple ID とパスワードを自分のサーバーに送信する認証情報窃取ツールを仕込み、再ビルドして同じ名前とアイコンで配布できてしまいます。悪意のある fork は、外見上、本物のアプリと見分けがつきません。
>
> 私が公開しているビルドは**以下のものだけ**です。
> - **Web サイト:** https://sideinstaller.net/
> - **リポジトリ:** https://github.com/FrizzleM/SideInstaller
>
> どんなに公式に見えても、他の Web サイト、AltStore のソース、Telegram チャンネル、Discord サーバー、アプリリポジトリ、ミラーから SideInstaller をインストールしないでください。私のビルドを明示的な同意なしに再配布することも[ライセンス](LICENSE.md)で禁じられています。
>
> “sideinstaller.com” という偽サイトがあります。このサイトは**公式ではなく**、マルウェアを配布している可能性があります。**上記の公式の入手元**からのみダウンロードしてください。

> [!NOTE]
> **この fork について — ドキュメントのみ。** この fork は、ただこれらの手順を翻訳し、分かりやすくするためにだけ存在します。この fork は**アプリのバイナリをビルドも配布もしません**。すべてのダウンロードリンクは上記の公式の入手元を指しています。ここにあるアプリのソースコードは未変更です。実際のアプリは必ず https://sideinstaller.net/ から入手してください。fork、ミラー、再ビルドされた IPA からは入手しないでください。

---

## SideInstaller とは

SideStore と LiveContainer は、現在 iOS でサイドロードするための最良の方法です。しかし大きな問題がひとつあります。インストールにはパソコンが必要で、多くの人にはパソコンがないということです。そこで私は SideInstaller を作りました。これは無料でオープンソースの iOS アプリで、パソコンなしでこれらを iPhone に直接インストールできます。

SideInstaller はセットアップ全体をデバイス上で処理します。通常ならパソコンに接続してデスクトップツールを実行しなければならないペアリング、プロビジョニング、インストールの各手順を、iPhone 上で動くひとつのアプリだけで完了させます。完了すると、自分のアプリをサイドロードする準備ができた、完全に動作する SideStore と LiveContainer の環境が得られます。

全体がシンプルに使えるよう作られています。複雑な設定もコマンドラインもなく、裏側の仕組みを理解する必要もありません。アプリを開いて数つの手順に従うだけで、あとはアプリがすべてやります。Mac やパソコンを持っていなくてサイドロードしたかった人にとって、これが最大の障壁を取り除きます。

オープンソースなので、私の言葉を信じる必要もありません。コードは誰でも読んで監査し、貢献できます。デバイス上で何が動いているのかを正確に確認できます。

## 必要なもの

- iPhone または iPad（iOS 27 以降。iOS 17.4 以降でパソコンで作成したペアリングファイルを使う場合、その条件も満たす必要があります。iOS 26.4 以降は[リモートペアリングファイル](#ios-264-から-26x-リモートペアリングファイル)が必要です）
- Wi-Fi（初回のみ）
- Apple アカウントの認証情報（収集されません）

## 使い方

[siboot](https://github.com/FrizzleM/siboot) は iPhone 自身から SideInstaller をインストールします。自分の Apple アカウントで署名されるので、パソコンも証明書も不要です。a-Shell mini（または a-Shell）で、LocalDevVPN につないだ状態で 1 コマンドだけ実行します。iOS 27 以降、Wi-Fi、デベロッパモードが必要です。同じ手順は [sideinstaller.net](https://sideinstaller.net/install.html) にも載っています。

1. **アプリを入手する。** [a-Shell mini](https://apps.apple.com/app/id1543537943) と [LocalDevVPN](https://apps.apple.com/app/id6755608044) をインストールします。どちらも App Store で無料です。[a-Shell](https://apps.apple.com/app/id1473805438) でも構いません。
2. **Developer Mode をオンにする。** 設定 › プライバシーとセキュリティ › Developer Mode でオンにして、再起動します。まだ表示されない場合、siboot がペアリングを待っているときに表示されるので、そのときにオンにしてください。
3. **siboot を実行する。** LocalDevVPN に接続してから a-Shell mini を開き、これを貼り付けて Return を押します。

   ```sh
   curl -fsSL https://raw.githubusercontent.com/FrizzleM/siboot/main/ashell/install.sh | sh
   ```

   siboot がインストールされ、a-Shell でそのページが開きます。a-Shell がローカルネットワークへのアクセスを求めたら **許可** をタップします。インストールタブで SideInstaller を選び、**インストール** をタップします。初回は iPhone 自身とペアリングします: **Start pairing** をタップし（Picture in Picture が siboot を動かし続け、コードを表示します）、**設定 › プライバシーとセキュリティ › Developer Mode** を開いて一番下までスクロールし、**Pair with siboot** をタップしてパスコードと 6 桁のコードを入力します。設定にペアリング済みと表示されたら a-Shell に戻ります（以降の起動では保存されたペアリングが使われます）。続けて Apple アカウントのメールアドレス、パスワード、確認コードを入力します。初回は **設定 › 一般 › VPN とデバイス管理** で Apple アカウントを信頼します。siboot が動いている間は a-Shell を開いたままにし、以後は `siboot` と入力するだけです。
4. **SideInstaller を開く。** LocalDevVPN に接続した状態で Apple アカウントにログインし、**SideStore をインストール** または **SideStore + LiveContainer をインストール** をタップします。

### レガシー: エンタープライズ証明書

iOS 27 より前のバージョンを使う場合や、siboot がうまくいかない場合は、[sideinstaller.net/#legacy](https://sideinstaller.net/#legacy) にあるエンタープライズ証明書のいずれかで SideInstaller をインストールし、そのあと手順 4 から続けてください。

### リンク

SideInstaller は 3 種類の `sideinstaller://` リンクを開き、いずれも実行する前に確認を求めます:

- `sideinstaller://install?url=<percent-encoded https link to an .ipa>` — IPA をカスタムの .ipa としてダウンロードし、インストールします。Web サイトからワンタップでインストールするためのものです。
- `sideinstaller://pairingFile?data=<base64 pairing file>` — ペアリングファイルをインポートします。`sidestore://pairing?urlname=sideinstaller` と尋ねられたとき、SideStore がファイルを返します。これが「ペアリングファイル」カードの **SideStore から取得** が行うことです。
- `sideinstaller://certificate?data=<base64 PKCS#12>&password=<password>` — 以降 SideInstaller がその証明書で署名するようになります（Apple がそれを Apple ID の証明書の一覧に表示した後）。**SideStore の証明書を使う**（「証明書は既に存在します」のポップアップと「証明書」ページ）は、SideStore 自身に `sidestore://certificate?callback_template=sideinstaller://certificate?data=$(BASE64_CERT)&password=$(PASSWORD)`（パーセントエンコード済み）を要求します。これにより、無料の Apple ID の 1 つの証明書を両方のアプリで使えます。この返信だけは再び確認しません。SideStore がそれを書き出すかどうか、ちょうど尋ねたところだからです。

Discord やほとんどのチャットアプリでは `https://` リンクしかタップできないため、インストールリンクを投稿するときは `https://sideinstaller.net/open.html?url=<percent-encoded https link to an .ipa>` を使ってください。そのページは IPA のダウンロード元を表示して `sideinstaller://install` に渡し、iOS が自動でアプリを開かない場合のためのボタンも用意しています。

### ショートカット

SideInstaller のツールは「ショートカット」アプリのアクションなので、ショートカット、オートメーション、アクションボタン、Siri から実行できます。

- **位置情報の偽装:** Set Location（地図で選んだ場所、住所、または別のアクションから取得した位置）、Set Location to Coordinates、Set Location to Saved Place、Reset Location、Get Spoofed Location、Is Location Spoofed、Play GPX Route、Travel to Place（OpenStreetMap 上で計画したルートを、徒歩・自転車・車のいずれでも各道路の制限速度で移動）、Stop Route、Save Place、Delete Saved Place。
- **サイドロード済みアプリ:** Get Sideloaded Apps（それぞれ有効期限と残り日数が表示されます）、Refresh All Apps、Refresh App。
- **インストール:** Install App（SideStore、LiveContainer + SideStore、Madeira、AltStore、安定版または Nightly）、Install IPA、Install IPA from URL。これらは SideInstaller を開きます。インストールはそこで何か確認を待つことがあるためです。
- **ペアリングとその他:** Get Pairing File、Import Pairing File、Install Pairing File into Apps、Show Developer Mode in Settings、Is LocalDevVPN Connected、Connect LocalDevVPN、Get Activity Log。

それ以外のアクションは、アプリ自身のページと同じく LocalDevVPN 経由でバックグラウンドで動くため、そのトンネルが起動している必要があります。実行前に接続してください（ショートカットの Set VPN アクションでも接続できます）。あるいは **必要なときに LocalDevVPN を開始** をオンにすると、接続のために SideInstaller で続行するよう求められます。ショートカットで設定した位置情報は Reset Location されるまで維持されます。アプリ内で設定したときと同じく、SideInstaller がバックグラウンドで動き続けて維持します。Siri は “Spoof my location to *saved place* with SideInstaller”、“Reset my location with SideInstaller”、“Refresh my apps with SideInstaller” を理解します。アクション名は英語で、実行時に表示される文言は SideInstaller の言語です。

## 互換性

| iOS | 互換性はありますか？ |
| --- | --- |
| 27+ | ✅ はい |
| 26.4 - 26.7 | ⚠️ はい、ただし[リモートペアリングファイルが必要](#ios-264-から-26x-リモートペアリングファイル)。そのためパソコンが必要です |
| 17.4 - 26.3 | ⚠️ はい、ただし[ペアリングファイルが必要](https://docs.sidestore.io/docs/advanced/alternative#pairing)。そのためパソコンが必要です |
| <17.4 | ❌ いいえ |

### iOS 26.4 から 26.x: リモートペアリングファイル

iOS 26.4 以降、iPhone は lockdown 形式のペアリングファイル（jitterbugpair、`pymobiledevice3 lockdown pair`、idevice_pair の **Lockdown** で作ったもの）を、LocalDevVPN 経由で接続した瞬間に無効にします。そのため、どんなに新しい形式でも iPhone 上では使えなくなりました。リモートペアリング（RPPairing）ファイルは今でも動作します。

1. Mac、Windows パソコン、Linux コンピュータで [idevice_pair](https://github.com/jkcoxson/idevice_pair/releases/latest) を開き、iPhone を接続します。求められたら **Trust** をタップします。
2. iPhone を選び、**Remote pairing** を選んで **Create** をクリックし、完了まで iPhone のロックを解除したままにします。
3. **Save to file…** をクリックし、AirDrop、iCloud Drive、またはケーブルでファイルを iPhone に送ります。
4. SideInstaller で **Import pairing file**（または **Replace**）をタップし、そのファイルを選びます。

[iLoader](https://github.com/nab138/iloader) から書き出したペアリングファイル（**Manage Pairing File** › **Export**）は両方の形式を含んでいるので、これも使えます。

## SideInstaller は安全ですか？

SideInstaller は安全性とプライバシーを念頭に作られています。アプリは完全にローカルで動作し、オープンソースなので、誰でもその動作を正確に確認できます。

**Apple の認証情報がデバイスから外に出ることはありません。** アプリへの署名とインストールにだけデバイス上で使われ、送信・記録・収集されることは一切ありません。

**サーバーなし、解析なし、アカウントなし。** 収集されるものはなく、登録するものもありません。

**完全に監査可能。** すべての行をソースコードで確認できます。

> [!WARNING]
> 上記のすべてが**この**リポジトリと、ここから公開されているビルドに当てはまります。fork、再署名された IPA、その他どこかで見つけたコピーには当てはまりません。そうしたものは、入力した Apple ID を盗むように改変されている可能性があります。https://sideinstaller.net/ 以外から入手した場合は、認証情報を預けないでください。

## プロジェクトの構成

| パス | 内容 |
| :-- | :-- |
| `ios-app/` | SwiftUI アプリ — UI、インストールエンジン、証明書の処理、翻訳 |
| `ios-live-activity/` | ペアリングコードを Dynamic Island とロック画面に表示するウィジェット拡張 |
| `ios-tests/` | アプリのユニットテスト（`SideInstallerTests`） |
| `rust-core/` | `SideInstallerFFI.xcframework` にコンパイルされる Rust コア |
| `scripts/` | ビルド、チェック、リリース用のスクリプト |
| `.github/` | プルリクエストのチェック、未署名 IPA のビルド、リリースとしての公開、署名者への受け渡しを行うワークフロー |

署名済みビルドとインストールページは [FrizzleM/SideInstaller-Signed](https://github.com/FrizzleM/SideInstaller-Signed) にあります。ここでは各リリースの IPA をすべての証明書で署名し、署名済み IPA を独自のリリースに添付して [sideinstaller.net](https://sideinstaller.net/) をデプロイします。どちらのリポジトリにも IPA はコミットされません。

SideInstaller を [iPhone 自身からインストールする](#使い方) ための siboot は [FrizzleM/siboot](https://github.com/FrizzleM/siboot) にあります。2.0.0 以降、a-Shell 向けの独自エンジンを持つ Python プログラムなので、ここでの変更は siboot に届きません。廃止された rootshell ビルドは、1 つのコミットに固定したサブモジュール経由で、このリポジトリの同梱 crates をビルドしていました。

## プロジェクトへの貢献

Issue とプルリクエストは歓迎します。バグを報告する場合は、iOS のバージョン、アプリのバージョン、失敗した手順を添えてください。

すべてのプルリクエストは `checks` ワークフローでチェックされます。Rust のテストと clippy、アプリのユニットテストを含むシミュレータビルド、そして翻訳です（アプリに文字列を追加した場合は、各 `ios-app/*Strings.swift` へのエントリも必要です）。同じチェックは Mac 上で `scripts/test-rust.sh`、`scripts/check-ios.sh`（Xcode プロジェクトを生成するため、クリーンなクローンで実行します）、`scripts/check_translations.py` で実行します。

## ライセンス

[LICENSE.md](LICENSE.md) をご覧ください。簡単に言えば、**ソースコード**は、出典を明記する限り、非営利目的で読み、変更し、共有できます。公式ビルド（IPA）の再配布や、どのような形でのプロジェクトの収益化にも、書面による許可が必要です。

<div align="center">

**SideInstaller — [FrizzleM](https://github.com/FrizzleM) 制作** · この fork におけるドキュメント翻訳はコミュニティによる貢献です。アプリの著作権は引き続き FrizzleM に帰属します。

</div>
