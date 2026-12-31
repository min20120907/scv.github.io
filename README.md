# SCV Sea-Cycle-Valve 產品網站（scv.github.io）

SCV（Sea-Cycle-Valve）的產品／落地頁（landing page），以純靜態網站形式透過
GitHub Pages 發布。整個網站就是根目錄的 `index.html` 加上 `style.css`，
沒有建置流程、沒有後端、沒有資料庫。

- GitHub Pages 網址：<https://min20120907.github.io/scv.github.io/>
  （repo 內沒有 `CNAME`，未設定自訂網域；實際發布網址以 GitHub Pages
  設定與 workflow 輸出的 `page_url` 為準）
- 原始碼：<https://github.com/min20120907/scv.github.io>

> 注意：頁面文案與圖表目前仍有未更新／未查證之處（見下方「已知限制」），
> 引用站上數字前請先確認來源。

## 頁面結構

`index.html` 是單一頁面，由上而下包含：

1. **頂部列**：SCV logo、搜尋框，手機版另有漢堡選單按鈕。
2. **導覽列**：About、SCV System、Gallery、Languages、Cart、Contact Us；
   手機版（寬度 ≤ 768px）改為右側滑出式側邊選單，含搜尋框與同一組連結。
3. **次選單列**：Savings Overview、Product Types、How It Works、Gallery
   四個圖示項目。
4. **影片區**：內嵌 YouTube 影片（iframe）。
5. **節水比較圖表**：Without SCV 與 With SCV 兩張 Chart.js 折線圖，
   資料為頁面內硬編碼的月度數值（見「已知限制」）。
6. **產品特色區塊**：Wide Integration、Modular、Easier with Mobile App、
   Scalable（Small／Medium／Big 三張專案規模卡片）。
7. **Integrated Places 與 Gallery**：台灣地圖圖示，以及 Gallery 輪播區塊
   （目前為 placeholder）。
8. **頁尾**：聯絡資訊與社群圖示連結（聯絡方式以站上頁尾為準，本 README
   不另行轉載）。

## 技術組成

- **靜態 HTML／CSS／原生 JavaScript**：無框架、無打包工具、無
  `package.json`；JavaScript 直接寫在 `index.html` 內的 `<script>`，
  負責 Chart.js 圖表與手機版側邊選單開關。
- **`style.css`**：單一樣式檔，含桌面版版面與 `max-width: 768px` 的
  手機版 media query；多個區塊以 `1_ASSETS` 的 PNG 作為背景圖。
- **CDN 資源**（需連網才會載入）：
  - [Chart.js](https://www.chartjs.org/)（jsDelivr，未釘版本）
  - [Font Awesome 6.0.0](https://fontawesome.com/)（cdnjs）
  - Google Fonts「Open Sans」
  - YouTube iframe 內嵌影片

## 本地預覽

不需要安裝任何相依套件，在 repo 根目錄啟動任一靜態檔案伺服器即可：

```bash
python3 -m http.server 8000
```

然後開啟 <http://localhost:8000/>。圖表、圖示字型與影片來自 CDN／YouTube，
離線時該部分不會顯示，其餘版面與本地圖片可正常預覽。

## 部署

透過 GitHub Actions workflow
[`.github/workflows/static.yml`](.github/workflows/static.yml)
（「Deploy static content to Pages」）發布到 GitHub Pages：

- **觸發**：push 到 `main` 分支，或在 Actions 頁面手動執行
  （`workflow_dispatch`）。
- **流程**：checkout → `actions/configure-pages` →
  `actions/upload-pages-artifact` 上傳**整個 repo**（`path: '.'`）→
  `actions/deploy-pages` 部署。
- 因為上傳的是整個 repo，未被頁面引用的素材也會一併發布（見下方
  「素材注意事項」），新增檔案前請留意體積。

## 專案結構

```text
.
├── index.html                  # 單頁網站本體（含 inline JavaScript）
├── style.css                   # 全站樣式（含手機版 media query）
├── README.md                   # 本文件
├── .github/workflows/
│   └── static.yml              # GitHub Pages 部署 workflow
├── 1_ASSETS/                   # 設計素材（約 20 MB）
│   ├── PNG/                    # 編號圖示／插圖 PNG 版
│   ├── PNG Transparent/        # 透明底 PNG 版（頁面實際引用的是這組）
│   └── SVG/                    # 同一組素材的 SVG 版
└── images/                     # 其他圖片（約 27 MB，目前未被引用）
```

## 素材注意事項

- **體積**：`1_ASSETS/` 約 20 MB、`images/` 約 27 MB，合計約 47 MB，
  且部署時整包上傳。其中大量素材未被 `index.html`／`style.css` 引用：
  `images/` 的檔案目前完全未引用，`1_ASSETS/` 也只有
  `PNG Transparent/` 的一部分被用到，`PNG/` 與 `SVG/` 兩組同名素材
  未被引用。清理或壓縮前請先確認引用關係。
- **`@2x` PNG 重量**：頁面引用的多為 `@2x` 高解析 PNG，首屏圖片合計
  約 11 MB，且沒有 lazy loading 或尺寸標註，行動網路下載入較慢。
- **路徑含空白**：素材路徑如
  `1_ASSETS/PNG Transparent/8_Saving Overview@2x.png`，目錄與檔名都含
  空白。引用時瀏覽器會自動編碼，但在 shell 指令、腳本或手寫 URL 時需
  加引號或做 URL encode；若要改名，必須同步修改 `index.html` 與
  `style.css` 的所有引用。
- **缺失的背景圖**：`style.css` 有三處引用
  `1_ASSETS/PNG Transparent/24_Website Background_Light@2x.png`，
  但 repo 內沒有這個檔案，該背景不會顯示。

## 相關 repo

SCV 水資源專案的其他部分：

- [SCV-Water-Dashboard](https://github.com/min20120907/SCV-Water-Dashboard)
  — 監控儀表板，線上版：<https://scv.shipaicraft.com>
- [SCV-Water-Services](https://github.com/min20120907/SCV-Water-Services)
  — 後端服務
- [SCV-Water-Emulator](https://github.com/min20120907/SCV-Water-Emulator)
  — 感測器資料模擬器

## 已知限制

以下問題已記錄在
[issue #1](https://github.com/min20120907/scv.github.io/issues/1)
（「Dead interactive elements, Lorem ipsum, unsourced 100% savings claim」），
修正前請勿把本站當作完整可用的產品官網：

- **多數互動元素是死的**：導覽列是沒有連結的 `<li>`、搜尋框沒有
  form／handler、Gallery 是 placeholder、社群連結指向 `#`、
  「TRY IT NOW」與「Check Prices」沒有去向。目前真正能運作的互動只有
  手機版側邊選單開關與 Chart.js 圖表繪製。
- **Lorem ipsum 佔位文**：Wide Integration、Modular、Mobile App 與頁尾
  公司介紹等段落仍是 Lorem ipsum，尚未換上正式文案。
- **節水圖表無來源**：With SCV 圖表的硬編碼數值一路升到 100%，沒有
  來源、方法說明或「示意」標示，不能引用為實測節水率。
- **文案與現行產品不符**：頁面主打雨水回收＋AI 機器學習，與目前產品
  （閥門控制＋數位孿生＋Prophet 預測）不一致；頁尾宣稱的服務地區也與
  僅有台灣的地圖圖示對不起來。
- **基本 SEO／無障礙缺項**：沒有 meta description、Open Graph 標籤與
  favicon；頁面沒有 `<h1>`；圖示按鈕沒有 `aria-label`；Chart.js 由
  CDN 載入但未釘版本、無 SRI。
