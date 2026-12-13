# Gamelan Kotekan 交織節奏產生器

峇里島甘美朗 kotekan 互鎖圖案產生器，單一 `index.html`，無外部相依。

## 功能

- 給定核心旋律 pokok（16 拍，可點按格子編輯、隨機產生或載入預設），自動產生 polos／sangsih 兩部互鎖圖案。
- 細分 2／3（kotekan telu）／4（kotekan empat）；風格：環繞疊奏、趨近下音。
- 嚴格互鎖保證：非休止拍的每個細分位置恰好由一部擊奏、兩部永不同時擊奏，拍點必陳述 pokok 音；可開啟「拍點齊奏」允許受控碰撞，或相位交換兩部。
- 格狀視覺化：pokok／polos／sangsih／合成四列，播放時顯示 playhead，並即時統計擊奏、空缺與碰撞次數。
- Slendro（五聲）／pelog（七聲）近似調律（cents 標示），WebAudio 合成金屬琴音色（非諧和泛音），含週期 gong、pokok 低八度、兩部個別靜音與速度控制。
- 繁體中文介面、行動裝置優先；無 WebAudio 時優雅降級。

## 說明與限制

教育用途。Slendro／pelog 調律因樂團而異，本站 cents 為常見近似；合成音色非真實樂器，圖案為教學簡化。

## 測試

`window.__app` 暴露核心邏輯（generateKotekan、analyzeInterlock、parsePokok、stepToFreq 等），供 jsdom 測試驗證互鎖不變量。
