<p align="center"><img src="docs/img/icon.png" width="112" alt="Proteus app icon"></p>
<h1 align="center">Proteus：把舊 iMac 變成其他電腦的螢幕</h1>
<p align="center">Mac mini、MacBook、Ubuntu 電腦都能用它當無線螢幕。不用轉接線，不用拆機。</p>
<p align="center"><a href="https://argonixy.com/zh/proteus/">官方網站</a> | <a href="#我的電腦能用嗎">支援的電腦</a> | <a href="#常見問題">常見問題</a></p>
<p align="center"><a href="README.md">English</a> | 繁體中文 | <a href="README.ja.md">日本語</a></p>

<p align="center"><img src="docs/img/cover.png" alt="舊 iMac 當螢幕，正在顯示 Mac mini，上方可以切換電腦"></p>

舊 iMac 跑不動新軟體，螢幕卻還很好。Proteus 是一個 Mac App，讓它變成家裡其他電腦的螢幕。系統停在 High Sierra 或 Mojave 的 iMac 也能用，而且能接 Apple 晶片的 Mac，這是 Apple 自己的「目標顯示器模式」做不到的。

## 可以拿來做什麼

- 把舊 Intel iMac 當成 Apple 晶片 Mac 的無線螢幕
- Mac mini 或 Ubuntu 主機不用另外買螢幕
- 從畫面上方切換好幾台電腦，像 KVM 切換器，但不用買硬體
- 用 iMac 的鍵盤滑鼠直接操作每一台
- 畫面只在家裡的網路傳，有加密，不用註冊帳號

| 從上方切換到任何一台 | 縮圖是每台最後一次看到的畫面 |
| --- | --- |
| <img src="docs/img/switch.png" alt="iMac 切換到 MacBook"> | <img src="docs/img/photos.png" alt="iMac 切換到書房的電腦"> |

這些是 0.1 版的真實截圖，裡面的桌面內容是示範。

## 目標顯示器模式的替代方案

很多人買了新 Mac 才發現目標顯示器模式（Target Display Mode）不能用了。下面是各種做法能用的範圍。

|  | 目標顯示器模式 | AirPlay 到 Mac | Proteus |
| --- | --- | --- | --- |
| 能當螢幕的 iMac | 2009 到 2014 年中的大部分機型 | iMac Pro，或 2018 年以後的機型 | macOS 10.9 以上的 Intel iMac |
| 那台 iMac 的系統 | 10.13.6 以下 | 12 以上 | 10.9 以上 |
| 能接 Apple 晶片的 Mac | 不行 | 可以 | 可以，macOS 13 以上 |
| 能接 Ubuntu | 不行 | 不行 | 可以 |
| 連線方式 | Thunderbolt 或 Mini DisplayPort 線 | AirPlay | 家裡的網路，Wi-Fi 或網路線 |

Apple 的條件取自官方說明：[目標顯示器模式](https://support.apple.com/en-us/105126)與[接續互通](https://support.apple.com/en-us/108046)，查閱日期 2026 年 12 月 26 日。

## 三步就接上

1. 在舊 iMac 打開 Proteus。第一次要輸入付款時的 email，和授權碼的最後 6 個字。
2. iMac 會顯示一個網址。在另一台電腦用瀏覽器打開，照那一頁的步驟做。
3. 另一台電腦的畫面就出現在 iMac 上。

下載檔裡附有完整的圖解說明「Start here」（英文），app 裡有中文版，也寫了常見問題怎麼解決。

Mac 會請你允許「螢幕錄製」和「區域網路」。想從 iMac 操作那台 Mac，再到「輔助使用」打開 Proteus Sender。

## 我的電腦能用嗎

| 用途 | 可以用 | 補充 |
| --- | --- | --- |
| 當螢幕 | Intel Mac，macOS 10.9 以上；Apple 晶片 Mac，macOS 11 以上 | iMac 和 MacBook 都可以 |
| 送畫面的 Mac | Apple 晶片，macOS 13 以上；Intel Mac，macOS 10.9 以上 | macOS 12 以前的系統只有畫面、沒有聲音，也只能用「相同畫面」 |
| 送畫面的 Ubuntu | Ubuntu 桌面版（GNOME、Wayland） | 貼一行就裝好 |
| 沒接螢幕的 Ubuntu | Ubuntu Server 24.04，安裝時會先問，再裝桌面 | 只在 ARM 虛擬機測過 |
| 網路 | 同一個家用網路 | 網路線最穩，Wi-Fi 建議用 5GHz |

我們自己測試用的是 2013 年底的 27 吋 iMac，系統 macOS 10.14.2，當螢幕和送畫面都測過。程式也做成 10.9 到 10.13 能跑，但我們還沒有在這些版本的 Mac 上實際試過。你的電腦剛好是這些版本的話，歡迎告訴我們結果。

## 相同畫面或延伸桌面

滑鼠移到畫面最上方正中央，切換列會出現。每台 Mac 下面有兩顆按鈕。

- 「相同畫面」：顯示那台 Mac 原本的畫面。
- 「延伸桌面」：這個螢幕變成那台 Mac 多出來的空間。滑鼠往左推出畫面就會到那台 Mac，再把視窗拖過來。

第一次開啟時，Mac 自己的螢幕可能會閃幾秒。

不確定你的 iMac 能不能用？[免費檢查](https://argonixy.com/zh/imac-as-monitor-checker/)。還在比較？[Proteus 和 Luna Display、Duet Display、AirPlay 的比較（英文）](https://argonixy.com/luna-display-alternative/)。

## 快捷鍵

| 按鍵 | 功能 |
| --- | --- |
| control + option + command + 1 到 9 | 直接切到那一台 |
| control + option + command + 左右鍵 | 上一台或下一台 |
| control + option + command + M | 聲音開關 |

## 目前還做不到的

- 只有 Mac 能延伸桌面。Ubuntu 電腦顯示的是它原本的畫面。
- 延伸桌面在 macOS 26.4 和 26.5 上測過。Mac 另外接著螢幕的情況還沒測過。
- 如果拿來當螢幕的是 Retina 螢幕（例如 MacBook 或 5K iMac），延伸桌面還沒在所有系統版本上測過。開不起來時，會改成顯示和 Mac 相同的畫面。
- 還不支援 Windows，正在測試。
- 畫面走網路，會有一點延遲，不適合動作遊戲。

## 常見問題

### 舊 iMac 可以當 M1、M2、M3、M4 Mac 的螢幕嗎？

可以。Proteus 支援 macOS 13 以上的 Apple 晶片 Mac。目標顯示器模式只能接 2019 年以前推出的 Mac。

### iMac 是 Mojave 或 Catalina 也能用嗎？

可以。Proteus 支援 10.9 Mavericks 以上的 Intel iMac，我們實際測過的是 10.14.2 Mojave。

### 5K iMac 可以當螢幕嗎？

系統在 macOS 10.9 以上就符合條件，但我們還沒有實際測過 5K 機型。

### iMac 可以當 Linux 的螢幕嗎？

可以，支援 Ubuntu 桌面版（GNOME、Wayland）。

### Mac mini 可以不接螢幕嗎？

可以，但要先設定一次。第一次使用時，macOS 會在 Mac mini 上跳出授權視窗，所以要看得到它的桌面一次，例如先借一台螢幕或電視。之後就能在 iMac 上看到並操作它。

Mac mini 登入之後 Proteus 才會執行，重開機後的登入畫面看不到。

### 需要連網嗎？

第一次打開時要連網一次，檢查授權碼，之後離線也能用。有網路的時候，Proteus 每天會向 Polar 確認一次授權碼是否有效，只送出授權碼，不會送出你的畫面。用 email 和 6 個字啟用時，這兩樣會送到我們自己的伺服器，用來找出你的授權碼。我們不會記錄你的 email。

### 畫面會經過你們的伺服器嗎？

不會。兩台電腦在你家的網路裡直接連線，而且有加密。

## 取得 Proteus

30 美元，買斷一次。[購買 Proteus](https://buy.polar.sh/polar_cl_VJozyE7l7hm0fcfLUvgvNQWI6plvkNxBtObYP0syP16)，詳細介紹在 [argonixy.com/zh/proteus](https://argonixy.com/zh/proteus/)。Proteus 是商業軟體，沒有公開原始碼。介面有英文和繁體中文。

<sub>Proteus 是獨立開發的軟體，和 Apple、Canonical 沒有關係。iMac、MacBook、Mac mini、macOS、AirPlay 是 Apple Inc. 的商標，Ubuntu 是 Canonical Ltd. 的商標。</sub>
