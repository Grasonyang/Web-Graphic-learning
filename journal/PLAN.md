# 平時學習工作日誌：各週進度規劃

雲端學院作業「平時學習工作日誌」（截止 **2027-01-01 12:00**，個人作業）。

## 作業要求（雲端學院原文整理）

1. 每份報告包含：**練習清單、程式、成果、心得**。
2. 存成 PDF，**每兩週一份**，共 8 份：`week1-2_姓名.pdf`、`week3-4_姓名.pdf` … `week15-16_姓名.pdf`。
3. 有用 AI 工具輔助寫程式的話，要簡要說明**提示詞（prompt）**，以及**每一區塊程式的功能與意義**。

## 學習地圖

- FigJam「攀岩地圖 lec00–09」頁：https://www.figma.com/board/8Xci3CmZZOmYBG4unaspig?node-id=24-1152
- 卡片資料：[cards.json](cards.json)。118 張講義重點卡（id、講義、V 等級、路線、頁碼、小練習、完成狀態、先修），另含各講義的作業要求（`homework`）與講義錯誤／過時處（`issues`）。

## 資料來源與判斷方式

- **課程大綱 PDF**：只拿來對日期（週五上課，W1 = 09/18）。大綱的單元名稱跟實際講義對不太上，所以內容以講義為準。
- **雲端學院教材的建立時間**：作為「這週上了什麼」的主要依據。
- **右上角通知**：通知只保留到 11/08 之後，所以只能確認 lec_08、lec_09 是 **11/27** 一起開放的。更早的講義改用教材本身的建立時間。
- 教材裡的 pptx 有些是**去年（2025）上傳的檔案**被重複使用，所以檔案本身的上傳日期不能拿來判斷，只看教材項目的建立/更新時間。

### 教材釋出時間線（台灣時間，2026）

| 日期（週五） | 週次 | 雲端學院動作 | 備註 |
| --- | --- | --- | --- |
| 09/18 | W1 | 建立 lec-00（課程介紹 syllabus）、lec-01 | 第一週 |
| 09/25 | W2 | — | **中秋節放假** |
| 10/02 | W3 | 建立 lec_02；lec-01 換成新版 pptx；開出「平時學習工作日誌」作業 | |
| 10/09 | W4 | — | **國慶日補假**（10/10 是週六） |
| 10/16 | W5 | 一次建立 lec_03、lec_05、lec_06 | 沒有 lec_04 |
| 10/23 | W6 | — | 沒有新講義，延續 lec03/05/06 |
| 10/30 | W7 | lec_06 換成新版 pptx；開出 homework_1&2 | |
| 11/06 | W8 | 建立 lec_07、lec_08（lec_08 當時還沒開放） | 大綱：期中考或期中作業 |
| 11/13 | W9 | — | HW1、HW2 demo |
| 11/20 | W10 | — | homework_1&2 截止（12:00） |
| 11/27 | W11 | lec_08 開放（通知 09:34）、建立 lec_09 | |
| 12/04 | W12 | — | 沒有新講義 |
| 12/11 | W13 | （尚未發生） | |
| 12/18 | W14 | （尚未發生） | |
| 12/25 | W15 | （尚未發生） | |
| 01/01 | W16 | — | **元旦放假**；同時是日誌截止日 |

## 教材總表（docs/）

雲端學院只放 pptx，PDF 是本機用 LibreOffice 轉的（頁數與投影片數一致）。

| 講義 | pptx | PDF | 雲端學院建立 |
| --- | --- | --- | --- |
| lec00 Computer Graphics syllables | ✅ | ✅ 18 頁 | 09/18 |
| lec01 Web Graphics 2D Basics | ✅ | ✅ | 09/18（10/02 換新版） |
| lec02 Web Graphics 2D advanced | ✅ | ✅ | 10/02 |
| lec03 Canvas for the Nature I | ✅ | ✅ | 10/16 |
| lec04 | — | — | 雲端學院沒有 |
| lec05 Math for CG | ✅ | ✅ | 10/16 |
| lec06 Introduction to WebGL with three.js | ✅ | ✅ | 10/16（10/30 換新版） |
| lec06 fireworks with three.js | ✅ | ✅ 12 頁 | 10/16 |
| lec07 3D transformation | ✅ | ✅ 31 頁 | 11/06 |
| lec08 CG Pipeline and Rendering | ✅ | ✅ 28 頁 | 11/06 建立、11/27 開放 |
| lec08 lighting and shading | ✅ | ✅ 42 頁 | 同上 |
| lec08 Cornell_Box.rar | ✅（未解壓） | — | 同上 |
| lec09 Viewing and Projection | ✅ | ✅ 34 頁 | 11/27 |

## 各期日誌規劃

狀態：✅ 已有可用素材、🟡 有部分素材要補、⬜ 還沒開始

### week1-2（09/18、09/25 放假）→ `week1-2_姓名.pdf`

- **講義**：lec00 課程介紹、lec01 Web Graphics 2D Basics
- **主題**：網頁繪圖技術比較（Canvas / SVG / WebGL / CSS3）、Canvas 座標系、路徑 API（`beginPath`、`moveTo`、`lineTo`、`arc`、`fill`、`stroke`）、矩形、漸層、文字、`drawImage`
- **練習清單**：`labs/lec01.html`（夜空漸層 → 月亮 → 星星 → 山 → 地面與標題）
- **狀態**：🟡 lab 已有，要補成果截圖、心得、AI prompt 說明

### week3-4（10/02、10/09 放假）→ `week3-4_姓名.pdf`

- **講義**：lec02 Web Graphics 2D advanced
- **主題**：動畫迴圈 `requestAnimationFrame`、Ball 類別與碰撞、滑鼠/鍵盤事件、2D 變換與齊次座標、`save` / `restore`、時鐘、煙火粒子與重力
- **練習清單**：`labs/lec02-balls.html`、`labs/lec02-clock.html`；HW1 煙火部分的起步
- **狀態**：🟡 lab 已有，要補截圖、心得、prompt

### week5-6（10/16、10/23）→ `week5-6_姓名.pdf`

- **講義**：lec03 Canvas for the Nature I、lec05 Math for CG
- **主題**：遞迴與碎形、遞迴樹、森林（離屏 canvas）；矩陣運算、向量、內積、外積、基底
- **練習清單**：`labs/lec03-forest.html`、`labs/lec05-math.html`；HW1 森林背景
- **狀態**：🟡 lab 和 HW1 已有（`report/HW1-report.md`），要整理成日誌格式

### week7-8（10/30、11/06 期中）→ `week7-8_姓名.pdf`

- **講義**：lec06 Introduction to WebGL with three.js（10/30 新版）、lec06 fireworks with three.js
- **主題**：three.js 的 renderer / scene / camera、Mesh = Geometry + Material、光源種類、響應式畫布、three.js 版煙火
- **練習清單**：`labs/lec06-cubes.html`；HW2 機器人起步
- **狀態**：🟡 lab 已有；**fireworks with three.js 還沒練**

### week9-10（11/13 demo、11/20 截止）→ `week9-10_姓名.pdf`

- **講義**：lec07 3D transformation（11/06 釋出）
- **主題**：HW1、HW2 完成與 demo；3D 平移/旋轉/縮放矩陣、場景圖的父子變換
- **練習清單**：HW1（`src/hw1/`）、HW2（`src/hw2/`）完成版；lec07 練習
- **狀態**：🟡 HW 已完成；**lec07 練習要補**

### week11-12（11/27、12/04）→ `week11-12_姓名.pdf`

- **講義**：lec08 CG Pipeline and Rendering、lec09 Viewing and Projection（兩份都在 11/27 開放）
- **主題**：繪圖管線（頂點處理 → 光柵化 → 片段處理）、相機座標、正交與透視投影、視錐
- **練習清單**：待定（看講義內容決定，例如在 three.js 切換正交/透視相機、調 near/far 觀察裁切）
- **狀態**：⬜ 要補

### week13-14（12/11、12/18）→ `week13-14_姓名.pdf`

- **預估講義**：lec08 lighting and shading、Cornell Box 範例（已在 lec_08 裡）
- **預估主題**：光照模型（ambient / diffuse / specular）、Phong 與 Gouraud shading、Cornell Box 場景
- **狀態**：⬜ 還沒上；上完後依實際釋出的講義調整

### week15-16（12/25、01/01 放假）→ `week15-16_姓名.pdf`

- **預估主題**：依大綱是 Shading / Texture Mapping，可能有新講義（lec10？）
- **狀態**：⬜ 還沒上；01/01 中午就截止，這份要在 12/25 上完課後盡快寫

## 補寫順序建議

1. 先補 week1-2 到 week7-8：lab 都已經做過，主要是截圖和寫心得。
2. 接著補 week9-10：HW 已完成，補 lec07 的練習。
3. week11-12 需要先讀 lec08 pipeline 和 lec09，再做練習。
4. week13-16 跟著上課進度寫，12/25 上完課後馬上收尾，01/01 12:00 前上傳。

## 每份日誌的固定格式（建議）

1. 本期上課內容（日期、講義）
2. 練習清單（每個練習一句話說明目標）
3. 程式（重點片段＋說明）
4. 成果（截圖）
5. 心得
6. AI 使用說明（prompt 原文、AI 產生的區塊各自的功能與意義）
