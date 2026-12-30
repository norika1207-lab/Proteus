<p align="center"><img src="docs/img/icon.png" width="112" alt="Proteus app icon"></p>
<h1 align="center">Proteus：古い iMac をほかのパソコンのモニターに</h1>
<p align="center">Mac mini、MacBook、Ubuntu のワイヤレス画面として使えます。変換アダプタも分解も不要です。</p>
<p align="center"><a href="https://argonixy.com/ja/proteus/">公式サイト</a> | <a href="#対応機種">対応機種</a> | <a href="#よくある質問">よくある質問</a></p>
<p align="center"><a href="README.md">English</a> | <a href="README.zh-TW.md">繁體中文</a> | 日本語</p>

<p align="center"><img src="docs/img/cover.png" alt="古い iMac をモニターとして使い、Mac mini を表示している画面"></p>

古い iMac は動作が遅くなっても、画面はまだきれいです。Proteus は、その iMac を家にあるほかのパソコンの画面として使うための Mac アプリです。High Sierra や Mojave で止まった iMac でも動き、Apple 純正のターゲットディスプレイモードでは使えない Apple シリコン搭載 Mac にも対応します。

## できること

- 古い Intel iMac を Apple シリコン搭載 Mac のワイヤレスディスプレイにする
- Mac mini や Ubuntu マシンを、モニターを買わずに使う
- 画面上部のバーから複数のパソコンを切り替える。KVM 切替器のような使い方が機器なしでできます
- iMac のキーボードとマウスでそのまま操作する
- 通信は家のネットワーク内だけ。暗号化され、アカウント登録も不要

| バーから切り替え | サムネイルは最後に表示した画面です |
| --- | --- |
| <img src="docs/img/switch.png" alt="iMac の表示を MacBook に切り替えた画面"> | <img src="docs/img/photos.png" alt="iMac の表示を別のパソコンに切り替えた画面"> |

バージョン 0.1 の実際の画面です。中に映っているデスクトップはサンプルです。

## ターゲットディスプレイモードの代わりに

新しい Mac を買ってから、ターゲットディスプレイモードが使えないと気づく方は少なくありません。それぞれの方法が使える範囲は次のとおりです。

|  | ターゲットディスプレイモード | Mac への AirPlay | Proteus |
| --- | --- | --- | --- |
| 画面にできる iMac | 2009 年から 2014 年半ばの多くのモデル | iMac Pro、または 2018 年以降のモデル | macOS 10.9 以降の Intel iMac |
| その iMac の macOS | 10.13.6 以前 | 12 以降 | 10.9 以降 |
| Apple シリコン搭載 Mac | 非対応 | 対応 | 対応（macOS 13 以降） |
| Ubuntu | 非対応 | 非対応 | 対応 |
| 接続 | Thunderbolt または Mini DisplayPort ケーブル | AirPlay | 家のネットワーク（Wi-Fi または有線） |

Apple の条件は公式サポートページ（[ターゲットディスプレイモード](https://support.apple.com/en-us/105126)、[連係機能](https://support.apple.com/en-us/108046)）によるものです。2026 年 12 月 26 日に確認しました。

## 設定は 3 ステップ

1. 古い iMac で Proteus を開きます。初回だけ、購入時のメールアドレスとライセンスキーの最後の 6 文字を入力します。
2. iMac に Web アドレスが表示されます。もう一方のパソコンのブラウザで開き、そのページの手順に従います。
3. もう一方のパソコンの画面が iMac に表示されます。

ダウンロードには、図入りの手順書「Start here」（英語）が付いています。

Mac では「画面収録」と「ローカルネットワーク」の許可を求められます。iMac から操作する場合は「アクセシビリティ」で Proteus Sender もオンにしてください。

## 対応機種

| 用途 | 対応 | 補足 |
| --- | --- | --- |
| 画面にする側 | Intel Mac（macOS 10.9 以降）、Apple シリコン搭載 Mac（macOS 11 以降） | iMac でも MacBook でも使えます |
| 表示する Mac | Apple シリコン搭載 Mac（macOS 13 以降）、Intel Mac（macOS 10.9 以降） | macOS 12 以前では音声は送れず、「同じ画面」のみ使えます |
| 表示する Ubuntu | Ubuntu Desktop（GNOME、Wayland） | 1 行でインストールできます |
| モニターのない Ubuntu | Ubuntu Server 24.04。確認のうえデスクトップを追加します | ARM の仮想マシンでのみ確認 |
| ネットワーク | 同じ家庭内ネットワーク | 有線が最も安定します。Wi-Fi は 5 GHz をおすすめします |

動作確認に使っているのは、2013 年後期の 27 インチ iMac（macOS 10.14.2）です。画面にする側と表示する側の両方で確認しました。10.9 から 10.13 でも動くように作っていますが、実機ではまだ確認していません。お使いの方は、ぜひ結果をお知らせください。

## 同じ画面と拡張デスクトップ

ポインタを画面上部の中央に動かすと、切り替えバーが開きます。各 Mac の下に 2 つのボタンがあります。

- 「Mirror」：その Mac の画面をそのまま表示します。
- 「Extend」：この画面を、その Mac の追加の作業スペースにします。ポインタを左端の外へ動かすと Mac に移るので、ウインドウをドラッグして戻します。

初回は、Mac 本体の画面が数秒ちらつくことがあります。

お使いの iMac で使えるか、[無料で確認できます](https://argonixy.com/ja/imac-as-monitor-checker/)。[Luna Display、Duet Display、AirPlay との比較（英語）](https://argonixy.com/luna-display-alternative/)もあります。

## キーボードショートカット

| キー | 動作 |
| --- | --- |
| control + option + command + 1 から 9 | その番号のパソコンに切り替え |
| control + option + command + 左右矢印 | 前または次のパソコン |
| control + option + command + M | 音声のオンとオフ |

## まだできないこと

- デスクトップを拡張できるのは Mac だけです。Ubuntu は元の画面をそのまま表示します。
- 拡張デスクトップは macOS 26.4 と 26.5 で確認しました。Mac に別のモニターをつないだ状態では未確認です。
- 画面にする側が Retina ディスプレイ（MacBook や 5K iMac など）の場合、すべての macOS で拡張デスクトップを確認したわけではありません。拡張できないときは、Mac と同じ画面を表示します。
- Windows にはまだ対応していません。現在テスト中です。
- ネットワーク経由のため、わずかな遅れがあります。アクションゲームには向きません。

## よくある質問

### 古い iMac を M1、M2、M3、M4 の Mac のモニターにできますか？

できます。Proteus は macOS 13 以降の Apple シリコン搭載 Mac に対応しています。ターゲットディスプレイモードで使えるのは 2019 年以前に発売された Mac だけです。

### iMac が Mojave や Catalina でも使えますか？

使えます。Proteus は 10.9 Mavericks 以降の Intel iMac に対応しています。実機で確認したのは 10.14.2 Mojave です。

### 5K iMac を画面にできますか？

macOS 10.9 以降であれば条件を満たしますが、5K モデルでの動作確認はまだ行っていません。

### iMac を Linux のモニターにできますか？

Ubuntu Desktop（GNOME、Wayland）で使えます。

### Mac mini をモニターなしで使えますか？

使えますが、最初の設定が必要です。初回は Mac mini 側に macOS の許可画面が出るため、モニターやテレビを一時的につなぐなどして、一度デスクトップを表示する必要があります。その後は iMac から表示と操作ができます。

Proteus は Mac mini にログインした後に動作します。再起動後のログイン画面は表示されません。

### インターネット接続は必要ですか？

初回起動時に一度だけ、ライセンスキーの確認に必要です。その後はオフラインでも使えます。接続があるときは、キーが有効かどうかを 1 日 1 回 Polar に確認します。送信するのはキーだけで、画面の内容は送信しません。メールアドレスと 6 文字で有効化する場合、この 2 つはキーを探すために当方のサーバーへ送信されます。メールアドレスは記録しません。

### 画面のデータはサーバーを通りますか？

通りません。家のネットワーク内で 2 台が直接つながり、通信は暗号化されます。

## 購入

30 米ドルの買い切りです。[Proteus を購入](https://buy.polar.sh/polar_cl_VJozyE7l7hm0fcfLUvgvNQWI6plvkNxBtObYP0syP16)。詳しくは [argonixy.com/ja/proteus](https://argonixy.com/ja/proteus/) をご覧ください。Proteus は商用ソフトウェアのため、ソースコードは公開していません。アプリの表示言語は英語と繁体字中国語です。日本語表示にはまだ対応していません。

<sub>Proteus は独立したソフトウェアで、Apple および Canonical とは関係ありません。iMac、MacBook、Mac mini、macOS、AirPlay は Apple Inc. の商標です。Ubuntu は Canonical Ltd. の商標です。</sub>
