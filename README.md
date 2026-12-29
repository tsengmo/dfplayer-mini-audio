# DFPlayer Mini 音訊播放

> 驗證狀態：韌體原始碼，未實機驗證（本 repo 無展示頁與 Release 下載，勿誤點舊連結）。

DFPlayer Mini 播放測試（ESP32 Serial2，RX2=16、TX2=17），每 5 秒自動切換下一首。

## 需要的函式庫

- DFPlayerMini_Fast（Arduino IDE 函式庫管理員安裝）
- 其餘為 ESP32 Arduino Core 內建

## 使用方式

1. 記憶卡格式化為 FAT32，音訊檔放在根目錄 `mp3` 資料夾內，檔名如 `0001.mp3`。
2. 用 Arduino IDE 開啟 `dfplayer mini/dfplayer_mini_v1/dfplayer_mini_v1.ino`。
3. 開發板選 ESP32 Dev Module，選對 COM 埠後上傳燒錄（本程式不使用 Wi-Fi）。
4. 開啟序列埠監控視窗（115200）確認 DFPlayer 初始化訊息。
