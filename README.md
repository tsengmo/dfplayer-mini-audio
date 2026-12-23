# DFPlayer Mini 音訊播放

DFPlayer Mini 播放測試（ESP32 Serial2，RX2=16、TX2=17）。

## 使用方式

1. 用 Arduino IDE 開啟對應資料夾內的 `.ino` 檔。
2. 開發板選 ESP32 Dev Module，選對 COM 埠後上傳燒錄。
3. 需要 Wi-Fi／MQTT 的版本，燒錄前先把程式中的 `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD` 改成自己的網路資訊（請勿把真實帳密提交到公開 repo）。
4. 開啟序列埠監控視窗確認感測器輸出與連線狀態。
