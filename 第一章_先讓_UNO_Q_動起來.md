# 第一章　先讓 UNO Q 動起來

![創客與 Arduino UNO Q 的概念插畫](./書籍圖片/第一章/UNO-Q-移除黃燈-384x256.png)

*圖：創客與 Arduino UNO Q 的概念插畫。開發板參考實物外觀繪製；細節為示意，實際硬體與接線請依官方文件確認。*

第一次使用新板子時，我們最想知道的通常很簡單：它有沒有連上？程式有沒有真的執行？這一章會用板子上的 LED 回答這兩個問題。

完成後，你會擁有自己的閃燈 App：它可以啟動、停止，閃爍速度也能由你調整。後續章節會沿用這個作品，逐漸加入 Python、微控制器和感測資料。

> 本章以電腦連接 UNO Q 的方式示範。操作名稱依 Arduino 官方文件整理；本書範例尚未在實體板子上驗證。若畫面與你的版本不同，請以文末官方設定指南為準。

## 1.1 準備材料

| 物品 | 用途 |
|---|---|
| Arduino UNO Q | 執行 App 並顯示燈號 |
| 可安裝 Arduino App Lab 的電腦 | 編輯與啟動 App |
| 支援資料傳輸的 USB-C 連接線 | 連接電腦與板子 |
| 網路連線 | 下載軟體，以及首次設定和更新所需資源 |

先確認連接線支援**資料傳輸**。外觀相同的線材，有些只能充電；如果板子亮燈、電腦卻找不到裝置，線材就是值得檢查的第一個地方。

電源與連接方式請依 [UNO Q 使用手冊](https://docs.arduino.cc/tutorials/uno-q/user-manual/)確認。若使用轉接器或 USB Hub，也要確認其供電能力與連接方式適合你的設備。

![筆電以 USB 資料線連接 Arduino UNO Q 的水彩示意圖](./書籍圖片/第一章/圖1-1-筆電連接-384.png)

*圖 1-1　筆電與 UNO Q 的連接示意。圖片依照片轉為水彩，實際接頭、供電與線材規格請參照官方文件。*

## 1.2 安裝 Arduino App Lab

Arduino App Lab 是本書主要使用的開發環境。你可以在其中瀏覽範例、修改程式、啟動 App，並查看執行紀錄。

1. 前往 [Arduino UNO Q 入門頁](https://www.arduino.cc/en/uno-q/)，找到 Arduino App Lab 下載項目。
2. 選擇你的電腦作業系統版本，依安裝程式指示完成安裝。
3. 使用支援資料傳輸的 USB-C 線連接 UNO Q 和電腦，啟動 App Lab。
4. 在 App Lab 中選擇板子，依畫面完成初次設定；若提示更新，先閱讀提示並完成必要步驟。

不同作業系統可能需要不同的權限或驅動設定。若沒有看到板子，先查看 [App Lab 設定指南](https://docs.arduino.cc/software/app-lab/setup/overview/)及[板子連線與設定](https://docs.arduino.cc/software/app-lab/configure/config/)。Linux 使用者尤其需要依官方文件確認 USB 裝置權限。

**先停下來檢查：** App Lab 是否顯示已連接的 UNO Q？若尚未連接，先不要急著修改程式。檢查電纜、供電、連接埠和設定訊息；換線或重新連接後，再回到 App Lab 查看狀態。

## 1.3 執行第一個範例

我們使用官方的 **Blink LED from Python** 範例。它的名稱有 Python，但你暫時不需要讀懂程式，先觀察執行結果。

1. 確認 UNO Q 已連接，在 App Lab 左側找到 **Inspirations**。
2. 開啟 **Blink LED from Python**。如果版面有變動，可參考[官方快速入門](https://docs.arduino.cc/software/app-lab/getting-started/quickstart/)尋找範例。
3. 按右上方的 **Run**，等待 App Lab 建置並啟動 App。
4. 觀察板載 LED，並留意下方 Console 的訊息。啟動後，Run 會變成 **Stop**。

如果 LED 規律地亮起、熄滅，第一個 App 就運作了。恭喜你，這個小動作已經讓電腦、板子和程式一起工作。

![Arduino App Lab 的 Run 按鈕及 Console 區域](./書籍圖片/第一章/圖1-2-App-Lab-Run-Console.png)

*圖 1-2　Arduino App Lab 0.12.0 畫面：① Run 按鈕；App 執行時同一位置會顯示 Stop。② Console 區域，用來查看建置及執行訊息。此截圖顯示的是尚未執行的狀態。*

![UNO Q 板載燈號與 App Lab 啟動紀錄](./書籍圖片/第一章/圖1-3-板載燈號與日誌.png)

*圖 1-3　板載 LED 與日誌對照：畫面中的 `App started` 顯示 App 已啟動，板子右上方的紅色 LED 當時亮起。單張照片只能顯示這一瞬間；請再持續觀察，確認 LED 是否規律閃爍。*

## 1.4 做一份自己的 App

內建範例是唯讀的。要修改它，先建立一份自己的副本：

1. 在範例頁面選擇 **Copy and edit App**。
2. 輸入名稱，例如 `my-first-blink`，選擇 **Create new**。
3. 在編輯器的 **Files** 中展開 `python` 資料夾，開啟 `main.py`。
4. 找到下列這一行：

   ```python
   time.sleep(1)
   ```

5. 將括號中的 `1` 改成 `0.1`，然後按 **Run**。若 App Lab 詢問是否停止目前執行的 App，選擇停止並執行新 App。

再看看 LED：它應該比剛才閃得更快。`time.sleep()` 讓程式等待，括號中的數值以秒為單位；`0.1` 秒比 `1` 秒短，所以狀態改變得更頻繁。官方範例與操作流程可參考 [App Lab 快速入門](https://docs.arduino.cc/software/app-lab/getting-started/quickstart/)。

試著把數值改成 `0.5`，先預測速度，再執行看看。一次只改一個數值，會更容易知道是什麼造成了變化。

## 1.5 看懂啟動紀錄

按下 Run 後，App Lab 的 Console 會顯示建置和執行訊息。它像是作品的工作紀錄：成功時，可以確認 App 是否啟動；失敗時，可以從訊息找出卡住的位置。

現在先不用理解每一行。練習找到三件事：

1. 你按下 Run 後，Console 是否出現新訊息？
2. App 最後是否進入執行狀態？
3. 如果出現錯誤，訊息是否指出檔名或位置？

把看到的錯誤訊息和發生步驟記下來，比只記得「它不能用」更有助於下次排查。

## 1.6 請 Agent mode 幫忙看程式

完成手動操作後，如果你想知道程式為什麼這樣運作，可以試用 App Lab 的 Agent mode。它是開發時的助手，可以協助解釋程式；這和之後作品中執行影像或聲音辨識的模型，是不同的用途。

此功能需要先設定受支援的代理，以及相應的帳號或模型供應者。功能、網路要求和費用可能隨選擇與版本改變；設定前請查看 [App Lab 設定說明](https://docs.arduino.cc/software/app-lab/configure/settings/)和[開發 App 說明](https://docs.arduino.cc/software/app-lab/apps/develop-apps/)。沒有設定代理，也可以繼續完成本章。

![Arduino App Lab 中的程式編輯器、Console 與 Agent panel](./書籍圖片/第一章/圖1-4-Agent-panel.png)

*圖 1-4　Arduino App Lab 0.12.0 的 Agent panel 範例：右側是與代理對話的區域，左側可同時查看程式與 Console。*

1. 保留一份目前可以正常執行的 App 副本。
2. 開啟你的 `python/main.py`。在 Windows 或 Linux 按 `Ctrl+L`，macOS 按 `⌘L`，開啟 Agent panel。
3. 試著輸入：

   > 請解釋這個 App 啟動後會發生什麼，並指出改變閃燈節奏的位置。先不要修改程式。

4. 比對它指出的位置和你剛才修改的 `time.sleep()`。如果想讓它提出修改，先說明只改閃燈速度，再檢查實際變更的檔案與內容。
5. 執行 App，觀察 LED 與 Console，確認效果是否符合預期。若結果不對，可回到先前可執行的副本。

Agent 的回答可能有誤，或依你的版本而不同。把它的建議當作可以檢查的線索，不要只看它說「完成」就認定板子已經正常運作。不要把密碼或 API 金鑰貼到對話中。

## 1.7 如果沒有看到預期結果

| 你看到的情況 | 可以先檢查 |
|---|---|
| App Lab 找不到板子 | 線材是否支援資料傳輸、板子是否有適當供電、作業系統是否需要額外權限。 |
| 看得到板子，範例卻找不到 | 是否已完成連線；參考官方快速入門確認目前版本的範例位置。 |
| 按 Run 後沒有閃燈 | Console 是否顯示建置或啟動錯誤；App 是否仍在執行；是否觀察到正確的板載 LED。 |
| 改了數值，速度卻沒變 | 是否修改自己的副本、是否執行了修改後的 App；再打開 `main.py` 核對數值。 |
| 程式修改後出錯 | 查看錯誤指出的檔案和位置；先還原剛才改動的一行，再重新執行。 |

## 1.8 本章檢查與小挑戰

在進入下一章之前，試著不看操作步驟，完成下面四件事：

- 停止 App，再從自己的副本重新啟動。
- 將閃爍速度改成自己喜歡的節奏，並說出修改的位置。
- 找到 Console，確認 App 有啟動訊息。
- 記下板子型號、電腦作業系統、App Lab 版本、使用的連線方式，以及成功啟動的日期。

想再挑戰一下，可以先預測 `time.sleep(2)` 的效果，執行後再與預測比較。完成後，把數值改回容易觀察的速度，保留這份可運作的 App。

下一章，我們會打開這個作品的兩側，看看 Python 和 Arduino Sketch 分別做了哪些工作。

## 本章參考資料

- [Arduino UNO Q User Manual](https://docs.arduino.cc/tutorials/uno-q/user-manual/)
- [Setup Arduino App Lab](https://docs.arduino.cc/software/app-lab/setup/overview/)
- [Tutorial: Using Arduino App Lab](https://docs.arduino.cc/software/app-lab/getting-started/quickstart/)
- [Develop Apps in Arduino App Lab](https://docs.arduino.cc/software/app-lab/apps/develop-apps/)
