# LPC 素材視覺鑑賞器（Universal LPC Asset Viewer）

專為 **iPhone Safari** 觸控操作設計的單頁式 2D 像素素材鑑賞器，即時連線 [LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator](https://github.com/LiberatedPixelCup/Universal-LPC-Spritesheet-Character-Generator) 官方素材庫，方便快速滑動瀏覽全部 657+ 項模組化像素素材。

## 功能特色

- **免建置、免下載巨型圖庫**：自動從官方 GitHub Pages 解析最新分類索引、圖層、調色盤與授權資訊。
- **iPhone 單手瀏覽體驗**：
  - 預覽舞台支援左右滑動切換上／下一個素材。
  - 支援動態島與底部安全區域（Safe Area），可在 Safari 點「分享 → 加入主畫面」全螢幕使用。
  - 下方三欄視覺縮圖網格搭配延遲載入（`IntersectionObserver`）與並發控管。
- **完整鑑賞控制**：
  - 支援四方向（上／左／下／右）、播放／暫停、速度（`0.5x`–`2x`）、像素縮放（`1x`–`4x`）、4 種舞台背景。
  - 支援全部 6 種體型、所有標準與超大尺寸（`64px` / `128px` / `192px`）動畫、以及多通道即時調色盤換色。
- **輔助工具**：
  - **素體參考**：一鍵開關基礎人形素體，方便檢視髮型、帽飾、服裝與武器的配戴效果。
  - **固定疊穿（試穿）**：可鎖定多個部位於角色身上，邊滑動邊搭配。
  - **授權篩選與整圖匯出**：一鍵篩選商用友善（`CC0` / `OGA-BY`）素材、檢視作者授權清單、預覽並下載單動作 Spritesheet PNG。

## 授權說明

本檢視器程式碼可自由修改使用；所有顯示的像素素材版權歸原 Liberated Pixel Cup 創作者所有，請依各素材在「授權」視窗中標示之條款（CC0 / OGA-BY / CC-BY / CC-BY-SA / GPL）遵守署名與授權規範。
