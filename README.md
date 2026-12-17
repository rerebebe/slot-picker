# 今天選哪個

一台可愛的拉霸機，幫你從自己輸入的選項裡隨機抽一個。

線上玩：https://rerebebe.github.io/slot-picker/

## 玩法

- 輸入選項，用頓號、逗號或換行分開可以一次加很多個（最多 60 個）。
- 抽號碼：按範本「抽號碼 1–26」，或自己輸入範圍，例如 `1-30號`。
- 往下拖拉桿，或按「拉一下」。
- 打開「抽到的先拿掉」，抽過的就不會再出現，適合抽順序。
- 點一下選項可以讓它先休息，再點一次放回來。

每個選項的機率都一樣。選項和紀錄只存在自己的瀏覽器裡。

## 開發

整個網站就是一個 `index.html`（加上 `icons/` 和 `manifest.webmanifest`，讓它可以加到手機主畫面），不需要安裝或編譯，用瀏覽器打開就能跑。

## 使用的開源套件

- [lucky-canvas](https://github.com/LuckDraw/lucky-canvas)（Apache-2.0）：轉輪動畫
- [canvas-confetti](https://github.com/catdad/canvas-confetti)（ISC）：彩帶
- [Chiron GoRound TC 昭源環方](https://fonts.google.com/specimen/Chiron+GoRound+TC)：字型，由 Google Fonts 載入
