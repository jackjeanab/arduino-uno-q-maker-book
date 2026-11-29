# Arduino UNO Q：官方教材、Edge AI 訓練與業界應用整理

整理日期：2026-11-29  
搜尋工具：Exa

本文件彙整本次對話已搜尋並提供的資源，涵蓋 UNO Q 入門、Edge AI 模型訓練、可重現專案與業界應用。數據均為來源作者報告，未在本工作區以實體 UNO Q 重現；實際介面、軟體版本、模型與結果可能改變。

## 一、UNO Q 官方文件與入門

| 資源 | 內容 |
|---|---|
| [UNO Q 官方入門頁](https://www.arduino.cc/en/uno-q/) | 介紹 UNO Q、App Lab 及電腦連線、單板電腦與網路連線等使用模式。 |
| [UNO Q 使用手冊](https://docs.arduino.cc/tutorials/uno-q/user-manual/) | 硬體、供電、首次設定、Blink、Linux 與 MCU 的通訊。 |
| [Arduino App Lab 官方文件](https://docs.arduino.cc/software/app-lab/) | 環境設定、Apps、Bricks 與開發方式。 |
| [App Lab 設定指南](https://docs.arduino.cc/software/app-lab/setup/overview/) | 選擇電腦連線或單板電腦模式，設定與更新板子。 |
| [App Lab SBC 模式設定](https://docs.arduino.cc/software/app-lab/setup/standalone/) | 直接在板子上操作 Linux 桌面與 App Lab 的設定。 |
| [Arduino 官方 App 與 Bricks 範例程式庫](https://github.com/arduino/app-bricks-examples) | 範例原始碼與學習文章。 |
| [LED Matrix Painter 官方範例](https://github.com/arduino/app-bricks-examples/tree/main/examples/common/led-matrix-painter) | 利用網頁介面繪製、控制板載 LED 點矩陣。 |
| [Arduino Project Hub：UNO Q 專案](https://projecthub.arduino.cc/?product=d9a35691-8123-4fc3-b2d0-6f16d208dbd8&value=UNO+Q) | UNO Q 官方與社群作品索引；請逐案查看作者及硬體需求。 |
| [UNO Q 官方氣象站專案](https://projecthub.arduino.cc/Arduino_Genuino/arduino-uno-q-local-weather-station-b771ee) | 環境感測、本機資料儲存與網頁儀表板。 |
| [DigiKey：Getting Started with the Arduino UNO Q](https://www.digikey.co.nz/en/maker/tutorials/2025/getting-started-with-the-arduino-uno-q) | 獨立開機、App Lab 與溫濕度監測實作。 |

## 二、繁體中文與影音教材

| 資源 | 內容 |
|---|---|
| [Arduino UNO Q 專欄 01：基礎硬體及軟體簡介](https://omnixri.blogspot.com/2026/05/arduino-uno-q-01.html) | 中文硬體與軟體入門。 |
| [Arduino UNO Q 專欄 02：軟體開發初體驗](https://omnixri.blogspot.com/2026/05/arduino-uno-q-02.html) | 開發操作入門。 |
| [Arduino UNO Q 專欄 03：板載點矩陣 LED 應用](https://hackmd.io/@OmniXRI-Jack/Arduino_Uno_Q_Colum_03) | 點矩陣實作。 |
| [Arduino UNO Q 教學案例整理](https://hackmd.io/@OmniXRI-Jack/Arduino_UNO_Q_Cases) | 中文案例索引，第一篇。 |
| [Arduino UNO Q 教學案例整理 Part 2](https://hackmd.io/@OmniXRI-Jack/Arduino_UNO_Q_Cases_Part2) | 臉部追蹤、語音夜燈、OCR、PID 等案例索引。 |
| [PlayRobot UNO Q 課程專題](https://shop.playrobot.com/blog/categories/%E8%AA%B2%E7%A8%8B%E5%B0%88%E9%A1%8C-uno-q) | 繁中系列，包含氣體監測、入侵警報、智慧交通與語音播報；由商家提供。 |
| [iT 邦幫忙：自己訓練 AI 模型，接攝影機即時辨識](https://ithelp.ithome.com.tw/articles/10419069) | 繁中 App Lab、攝影機、Edge Impulse 與 FOMO 部署步驟；版本資訊須對照新版文件。 |
| [Arduino UNO Q Hands-On Tutorials](https://mjrovai.github.io/ARDUINO-UNO-Q/) | 英文系列，包含設定、影像分類、物件偵測、生成式 AI；部分主題提供書籍、投影片與影片。 |
| [EchoGlow 工作坊 Part 1](https://www.edgeaifoundation.org/livestreams/uno-q-echoglow-workshop-part-1) | 模型資料收集與語音控制燈具工作坊。 |
| [EchoGlow 工作坊 Part 2](https://www.edgeaifoundation.org/livestreams/uno-q-echoglow-workshop-part-2) | 上述工作坊後續內容。 |
| [EchoGlow Workshop Part 1 影片](https://youtu.be/SZlB25hcs20) | 工作坊影音。 |
| [EchoGlow Workshop Part 2 影片](https://youtu.be/6yBef39GDkQ) | 工作坊影音。 |

## 三、Edge AI 訓練與部署

### 官方資料

| 資源 | 內容 |
|---|---|
| [Arduino：Custom AI Models for App Lab](https://docs.arduino.cc/tutorials/uno-q/custom-ai-models) | 蒐集影像或音訊、標註、設計 Impulse、訓練及在 App Lab 部署。 |
| [Edge Impulse：Run Arduino App Lab](https://docs.edgeimpulse.com/hardware/deployments/run-arduino-app-lab) | 以橡皮鴨偵測範例示範訓練與部署；同頁包含新版和歷史流程。 |
| [Edge Impulse：Arduino UNO Q 硬體文件](https://docs.edgeimpulse.com/hardware/boards/arduino-uno-q) | 板子與 Edge Impulse 的連接、攝影機與麥克風資料擷取。 |
| [Arduino：Edge AI 開發流程](https://docs.arduino.cc/learn/edge-ai/eac3-edge-ai-workflow/) | 資料蒐集、標註與應用流程。 |
| [Arduino：App Lab 與 Edge Impulse 整合](https://blog.arduino.cc/2026/03/04/train-and-deploy-your-own-ai-models-in-arduino-app-lab-now-fully-integrated-with-edge-impulse/) | 從 App Lab Brick 啟動模型訓練及匯入流程。 |
| [Edge Impulse：影像分類](https://docs.edgeimpulse.com/tutorials/end-to-end/image-classification) | 通用影像分類的資料、訓練與測試教學，非 UNO Q 專屬。 |
| [Edge Impulse：FOMO 物件偵測](https://docs.edgeimpulse.com/tutorials/end-to-end/object-detection-centroids) | 通用 FOMO 訓練教學；FOMO 著重中心點，不提供完整物件邊界框。 |
| [Edge Impulse：關鍵字偵測](https://docs.edgeimpulse.com/tutorials/end-to-end/keyword-spotting) | 通用音訊資料擷取、特徵與關鍵字模型訓練。 |
| [Edge Impulse 公開資料集](https://docs.edgeimpulse.com/datasets) | 影像、音訊、時序資料與視覺異常偵測資料集；適用範圍及授權應逐一確認。 |

### 典型訓練流程與限制

1. 在 App Lab 開啟或複製適合的範例，於 Brick 的 AI Models 選擇訓練新模型。
2. 在 Edge Impulse 建立專案，從手機、電腦或 UNO Q 蒐集與標註資料。
3. 設定輸入、前處理與學習區塊，訓練模型，再用保留資料檢查錯誤與混淆。
4. 依實際版本選擇 UNO Q 部署目標，匯入 App Lab，於板上推論並測量速度。
5. 使用未用於訓練、選模型及調整閾值的新資料，檢查不同環境、背景或使用者下的結果。

Arduino 官方範例中的 Edge Impulse Studio 訓練通常在雲端，部署後由 UNO Q 本機推論；這不表示所有案例的模型都在雲端訓練。CPU、GPU 或其他加速方式也取決於模型與執行設定，不能一概而論。部分案例使用預訓練模型或遷移學習，「自訂模型」不等於從頭訓練。

### 影像分類

**[UNO Q 影像分類教材](https://mjrovai.github.io/ARDUINO-UNO-Q/6-Image_Classification/)** 與其[原始程式及說明](https://github.com/Mjrovai/ARDUINO-UNO-Q/blob/main/Image_Classification/README.md)使用 Edge Impulse 的 Transfer Learning (Images)，示範 MobileNetV2 160×160、20 個訓練週期及資料增強。教材建議蒐集不同角度、光線的影像並包含背景類別。部分延遲數字是估算，不能視為使用者設備上的端到端實測；本次未確認其完整資料切分與可獨立驗證結果。

### 物件偵測：盒子與輪子

- [物件偵測實驗教材](https://mlsysbook.ai/kits/contents/arduino/uno_q/object_detection/object_detection.html)：以 153 張 320×320 公開影像比較 FOMO 與 YOLO，並部署 UNO Q。
- [公開 Edge Impulse 訓練專案](https://studio.edgeimpulse.com/public/894640/live)：可檢視並複製專案；公開頁的模型與數據可能隨版本變化。
- 教材描述 Linux／MPU 執行推論，MCU 透過 Bridge 呈現計數。作者一次板上實測報告：FOMO 靜態影像端到端約 139 ms、即時約 10 FPS、六張圖計數 2 張正確；YOLO-Pro Small 約 342 ms、3.3 FPS、6 張正確；Nano 約 221 ms、7.6 FPS、6 張正確。測試數量很小，不能推論跨場景表現。
- 教材指示把原始資料集的 validation 與 test 匯入 Edge Impulse 的 Test 類別；若據此選模型或調參，應另留未接觸的最終測試集。FOMO 的 F1 與 YOLO 的 mAP 也不可直接比較。
- 公開專案曾顯示 FOMO float32 驗證集 85.3%、測試集 63.2%；不可假設與教材某次實驗為同一模型或版本。平台延遲不能直接當成攝影機到應用輸出的板上端到端時間。

### 語音模型

- [Foundries.io：語音控制案例](https://www.foundries.io/insights/blog/elf-detector-voice-controlled-tree/)：以 Edge Impulse Transfer Learning (Keyword Spotting) 訓練顏色指令，列出各類訓練與測試樣本數、16 kHz、1 秒視窗、30 cycles、學習率 0.01 和 20% 驗證比例。部署在 UNO Q 的 Linux／MPU。文章中的約 95% 是目標，非已證實測試結果；所用模型檔無法公開散布，需要自行建立。
- [EchoGlow 工作坊程式](https://github.com/ElectronicCats/Qualcomm-Arduino-Edge-WS2026) 與 [EchoGlow 專案說明](https://hackaday.io/project/205386/instructions)：以關鍵字控制燈光。案例使用類比麥克風，需要額外設定；專案說明要求 App Lab 0.5.0 以上。
- [Clawrophyll：UNO Q 喚醒詞偵測](https://docs.edgeimpulse.com/projects/expert-network/clawrophyll-on-device-wake-word-detection-using-keyword-spotting-arduino-unoq)：蒐集喚醒詞、環境噪音與其他語音，訓練並測試。

### 視覺異常與 3D 列印監控

- [3D 列印監控：模型訓練 Part 3](https://raspberry.tips/en/arduino/arduino-uno-q-print-watchdog-part-3)
- [部署至 App Lab Part 4](https://raspberry.tips/en/arduino/arduino-uno-q-print-watchdog-part-4)
- [改善誤報 Part 5](https://raspberry.tips/en/arduino/arduino-uno-q-print-watchdog-part-5)
- [公開程式庫](https://github.com/raspberry-tips/uno-q-3d-print-watchdog)

此 FOMO-AD 案例用正常影像建立基準。作者列出 2,082 張訓練與 525 張測試影像，初始閾值下準確率 74.67%、異常類別 F1 0.23；之後依測試結果調整閾值並重新檢查標註。由於同一批資料參與調參，需要全新測試集才能獨立驗證。後續光線及攝影機位置變化亦造成誤報。文章的 41 ms 來自部署頁性能數據，本次未確認為端到端板上實測。

## 四、業界情境與公開專案

### 汽車內裝檢測：IDT Solution

- **狀態：企業展示／概念驗證**，尚無足夠公開證據證明已在特定客戶產線正式運行。
- [IDT Solution 專案介紹](https://www.idtsolution.com/post/idt-and-arduino-partnering-for-automation-in-the-automotive-sector)：汽車內裝塑膠零件品質檢查。
- [Edge Impulse 展示說明](https://www.linkedin.com/posts/edgeimpulse_edgeai-activity-7475024471683178496-Fmqa)：展示結合協作機器人、UNO Q、操作介面與 FOMO；UNO Q 執行偵測及控制。
- [Arduino 工業視覺文章](https://blog.arduino.cc/2026/05/28/industrial-grade-vision-inspection-made-accessible-by-the-arduino-uno-q-board/)：討論工業視覺原型。文章中的低於 50 ms 為假想配置描述，不應視為 IDT 專案的已證實實測。
- **證據缺口：**訓練資料、模型設定、訓練位置、測試集與準確率未公開確認。

### 電子製造：PCB／PCBA 視覺檢測

- **狀態：開發者原型**；未找到實際工廠採用證據。
- [Edge Impulse 專案文件](https://docs.edgeimpulse.com/projects/expert-network/visual-inspection-system-arduino-unoq) 與 [程式庫及實作指南](https://github.com/MukeshSankhla/Edge-Ai-Vision-Inspection/blob/main/PROJECT_GUIDE.md)：Mukesh Sankhla 製作六槽旋轉檢測站，檢查空槽、裸 PCB、組裝板與元件。
- 大型元件範例為自行拍攝並標註的 44 張影像、264 個框；36 張訓練、8 張測試。YOLO11 Nano 在 RTX 5070 Ti 電腦訓練 80 epochs，匯出 ONNX，經 Edge Impulse BYOM 部署 UNO Q。
- 作者報告驗證 mAP@0.5 為 99.5%、mAP@0.5:0.95 為 89.6%；資料極少，不能推論跨批次表現。所列 ONNX Runtime 約 3.2 ms／張，未充分確認是否為 UNO Q 端到端實測。
- [DesignSpark PCB 檢測教學](https://www.rs-online.com/designspark/automating-pcb-inspection-with-arduino-uno-q-part-3-data-acquisition-model-training-and-testing)：另一個案例，記錄 FOMO 首次測試 27.27%、調整資料與訓練後 96.67%；小資料與反覆調整需要額外獨立測試。

### 設備維護：qSafe

- **狀態：競賽原型**，未證實正式工廠上線。
- [qSafe 公開程式庫](https://github.com/KsbJ3003209/Qsafe) 與 [作者實作報告](https://www.electronicsforu.com/electronics-projects/qsafe-edge-ai-safety-predictive-maintenance-monitor-for-indian-msmes-on-arduino-uno-q-with-multilingual-alerts-sap-btp-integration)：Balkrishna Joshi 以振動與電流監測自製測試馬達，模擬不平衡與摩擦；程式庫列有資料、程式與測試紀錄。
- Random Forest 分類已知狀態，Isolation Forest 以正常狀態建立異常偵測基準。訓練及推論可在 UNO Q Linux 端執行，STM32 負責感測與輸出；主管通知另使用雲端服務。
- 作者報告以不同錄製批次輪流測試，Random Forest 正確率 98.3%，摩擦類 166／180 秒正確；兩模型訓練基準中位數 21.6 ms／次，實際迴圈約 45 ms 中位數。結果只適用該馬達與測試條件，不能直接推論真實工廠成效。

### 工業閘道：Edge Link

- **狀態：模擬產線概念驗證。**
- [Edge Impulse 技術文件](https://docs.edgeimpulse.com/projects/expert-network/industrial-plc-gateway-arduino-unoq)、[Edge Link 程式庫](https://github.com/MukeshSankhla/Edge-Link)、[公開 Edge Impulse 專案](https://studio.edgeimpulse.com/public/1087509/live)、[公開調參記錄](https://studio.edgeimpulse.com/public/1087509/live/tuner/52577492)。
- Mukesh Sankhla 使用 PLC 模擬器產生時序資料，在 Edge Impulse 訓練，再部署 UNO Q；研究既有設備資料連接、邊緣推論與儀表板。
- 資料來自模擬器，不能據此確認對真實設備的有效性。調參紀錄包含未完成實驗；平台估算也不是現場實測。

### 精準農業：NoHerbs

- **狀態：Junction 2026 黑客松桌上原型**，未證實農田長期運行。
- [NoHerbs 公開程式庫](https://github.com/chocoliticekreem/junction26)、[ImageWeeds 資料集](https://doi.org/10.17632/8kjcztbjz2.2)。
- 以空拍農田資料在 Edge Impulse 訓練 YOLO-Pro 320×320 雜草偵測模型；UNO Q Linux／MPU 推論，STM32 控制伺服。桌上示範觀察印刷田地並只噴水。
- 團隊報告約 250–370 ms／影格、驗證 mAP@50 約 0.57；作者指出模型對印刷道具更差。不得將其他商業系統的節藥數據歸因於此原型。

### 零售：Moorcheh 語音問答

- **狀態：產品展示**，未證實特定門店正式部署。
- [Moorcheh 零售問答程式庫](https://github.com/moorcheh-ai/retail-kiosk)、[Arduino Project Hub 教學](https://projecthub.arduino.cc/neelbuilds/build-a-voice-based-kiosk-for-retail-store-using-moorcheh-edge-and-arduino-uno-q-7f3c7b)。
- UNO Q 執行本地向量搜尋、語言模型與語音服務；另一台電腦負責介面、API 與聊天記錄，知識來自載入的商店資料。
- 未確認模型原始訓練位置、獨立問答準確率或端到端延遲；適合教本地推論與檢索，不直接等同自行訓練模型。

### 畜牧監測：Blue Proton Initiative

- **狀態：研究團隊早期開發；未確認商業農場正式部署。**
- [團隊專案介紹](https://blueprotoninitiative.com/project-cattle)、[Arduino 團隊介紹](https://blog.arduino.cc/2026/08/27/blue-proton-initiative-four-17-year-olds-are-building-ai-powered-livestock-monitoring-with-arduino/)：義大利團隊探索以 UNO Q 與自訂 YOLOv8 在本機辨識、計數牲畜與觀察健康。
- 團隊稱資料由內部整理；本次未查到可公開核對的資料集、訓練位置、準確率及實際部署紀錄。

### 工業機器人語音控制：Forgis

- **狀態：企業展示；未確認此 UNO Q 案例已正式上線。**
- [Arduino：從語音指令到機器手臂](https://blog.arduino.cc/2026/09/01/from-voice-command-to-robotic-arm-how-agentic-ai-on-the-edge-is-changing-the-factory-floor/)：瑞士新創 Forgis 展示 UNO Q 上的 AI 代理理解指令並規劃機器人操作。
- 公開介紹未交代完整訓練資料、訓練環境、可重現模型或獨立測試成效；適合作為討論方向，不宜視為已驗證商用成果。

## 五、課程規劃與驗證重點

| 教學方向 | 可選案例 | 學習重點 |
|---|---|---|
| 基礎硬體與軟體 | UNO Q 手冊、App Lab、LED Matrix Painter | 板子設定、Python／MCU、Bridge、LED 顯示。 |
| 自行訓練影像模型 | 影像分類、盒子／輪子、PCB 檢測 | 蒐集、標註、遷移學習、模型比較及未見資料測試。 |
| 聲音與互動 | EchoGlow、Foundries.io | 語音樣本、噪音與 unknown 類別、關鍵字偵測與燈光控制。 |
| 感測器與預測維護 | qSafe、Edge Link | 時序資料、異常偵測、分錄製批次測試、工業通訊。 |
| 實體系統與資料落差 | NoHerbs | 資料來源與現場差異、物件辨識與致動器控制。 |
| 本地生成式 AI | Moorcheh 零售展示 | 本地語音、檢索與問答；與自行訓練小型模型的課程目標不同。 |

備課時應檢查供電、攝影機、麥克風、Hub、感測器和帳號需求，並依當前 App Lab、Edge Impulse 介面核對步驟。所有案例應區分訓練資料、用來選模型或調閾值的驗證資料，以及最後才使用的獨立測試資料。對於安全或現場控制用途，原型結果不能直接代表工業系統已經驗證。
