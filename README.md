# Nebula - Gesture Controlled Particles

一個互動式 3D 粒子視覺化應用，使用手勢辨識控制動畫效果。通過您的網路攝像頭追蹤手部動作，即時操控絢麗的粒子系統。

## ✨ 功能特性

- **實時手勢辨識** - 使用 MediaPipe 追蹤雙手位置和開合狀態
- **互動粒子系統** - 12,000 個粒子組成的動態 3D 形狀
- **多種形狀模板**：
  - 心形 (Heart) - 浪漫的經典形狀
  - 土星 (Saturn) - 行星環系統
  - 蓮花 (Lotus) - 優雅的花卉曲線
  - 冥想者 (Meditator) - 簡化的人形
  - 螺旋星系 (Spiral Galaxy) - 旋臂星系
- **動態控制**：
  - 張開/握拳 - 控制粒子爆發與聚集
  - 雙手距離 - 調整整體大小與縮放
- **自訂顏色** - 色彩選擇器即時變更粒子顏色
- **玻璃態 UI** - 現代化的 Glassmorphism 設計
- **實時攝像頭預覽** - 右下角鏡像顯示

## 🛠 技術框架

### 核心技術棧

| 技術 | 用途 | 版本 |
|------|------|------|
| **Three.js** | 3D 圖形渲染引擎 | 0.154.0 |
| **MediaPipe** | 手部關鍵點偵測 | 0.10.2 |
| **WebGL** | 低層級圖形 API | 原生 |
| **HTML5 Canvas** | 最後輸出渲染 | 原生 |
| **Web APIs** | 攝像頭、媒體流 | 原生 |

### 架構組件

```
Nebula Engine
├── Camera Input
│   └── MediaPipe Hand Landmarker (雙手追蹤)
├── State Management
│   ├── Hand Openness (握拳程度)
│   ├── Hand Distance (雙手距離)
│   └── Selected Shape (當前形狀)
├── GPU 計算 (Shader)
│   ├── 頂點著色器 (Vertex Shader)
│   └── 片段著色器 (Fragment Shader)
└── Rendering
    └── Three.js WebGL Renderer
```

## 🚀 快速開始

### 系統需求

- 現代化瀏覽器 (Chrome、Firefox、Safari、Edge)
- 啟用 WebGL 支援
- 攝像頭設備
- 穩定的網際網路連線 (加載 CDN 資源)

### 使用步驟

1. **開啟應用**
   - 在瀏覽器中打開 `index.html`
   - 允許攝像頭權限提示

2. **初始化**
   - 等待 AI 模型加載完成 (通常 2-5 秒)
   - 確認看到攝像頭預覽

3. **開始互動**
   - 展示您的右手於鏡頭前
   - 張開手掌 → 粒子爆發散開
   - 握拳 → 粒子聚集成形

4. **進階控制**
   - 同時展示雙手 → 改變距離以縮放粒子系統
   - 左側選單選擇不同形狀
   - 色彩選擇器自訂粒子顏色

## 📋 操作指南

### 控制面板 (左上角)

| 控制項 | 功能 |
|--------|------|
| **Form Template** | 選擇 5 種粒子形狀 |
| **Particle Color** | 使用色彩選擇器變更顏色 |
| **Status** | 實時顯示追蹤狀態和數據 |

### 手勢命令

#### 單手控制 - 爆發/聚集

```
張開手掌 (Open Hand)
    ↓
粒子沿表面向外散射
     
握成拳頭 (Closed Fist)
    ↓
粒子緊密聚集
```

#### 雙手控制 - 縮放

```
雙手靠近 → 粒子系統縮小
雙手遠離 → 粒子系統放大
```

### 提示面板 (底部中央)

顯示實時操作提示：
- ✋ 右手張開/握拳：控制爆發與聚集
- ↔ 雙手距離：縮放大小

## 🎨 自訂選項

### 調整粒子密度

編輯 `PARTICLE_COUNT` 常數 (預設 12,000)：
- 更多粒子 = 更精細但效能降低
- 更少粒子 = 效能更好但細節減少

```javascript
const PARTICLE_COUNT = 12000; // 修改此值
```

### 調整粒子大小

修改 `PARTICLE_SIZE` 常數 (預設 0.08)：

```javascript
const PARTICLE_SIZE = 0.08; // 調整粒子基礎大小
```

### 修改相機預設

在 `camera` 初始化中調整：

```javascript
camera.position.z = 12;  // 相機距離
camera.position.y = 2;   // 相機高度
```

### 加入自訂形狀

在 `shapes` 物件中添加新生成函式：

```javascript
const shapes = {
    myShape: (i) => {
        // 返回 THREE.Vector3 位置
        return new THREE.Vector3(x, y, z);
    }
};
```

然後在 HTML 控制面板添加對應按鈕：

```html
<button class="shape-btn" data-shape="myShape">My Shape</button>
```

## ⚙ 技術細節

### 粒子系統實現

**頂點著色器 (GPU 計算)**
- Simplex 雜訊生成浮動動畫
- 根據手勢狀態計算粒子爆發
- 應用雙手距離縮放變換

**片段著色器**
- 圓形粒子形狀
- 加光暈效果
- 透明度漸變

### 手勢辨識流程

1. **媒體串流擷取** - 實時視訊幀 (30 FPS)
2. **關鍵點偵測** - 21 個手部關鍵點 (每隻手)
3. **狀態計算**：
   - **握拳程度** = 手指尖端到手腕的平均距離
   - **雙手距離** = 兩個手腕間的歐氏距離
4. **平滑插值** - 減少抖動的指數移動平均
5. **Uniform 更新** - 傳送到 GPU 著色器

### 效能優化

- **GPU 計算** - 所有粒子動畫在 GPU 著色器中執行
- **粒子池** - 固定的粒子緩衝區，無動態分配
- **LOD 系統** - 自動根據設備調整 dpi
- **加法混合** - 高效的粒子重疊渲染

## 🔧 進階配置

### 修改形狀生成演算法

每個形狀使用參數方程或程序化生成：

- **Heart** - 心形曲線 (2D 參數化 + 隨機深度)
- **Saturn** - 分層球體和環 (概率選擇)
- **Flower** - 玫瑰曲線 (k 值控制花瓣數)
- **Buddha** - 分段基元組合 (頭、軀幹、腿)
- **Galaxy** - 對數螺旋 (多臂星系)

### 調整手勢靈敏度

在 `predictWebcam()` 函式中修改：

```javascript
// 握拳阈值
let openVal = (avgDist - 0.1) * 3.5; // 調整乘數

// 平滑係數 (0-1，越接近 1 越光滑)
state.handOpenness += (avgOpenness - state.handOpenness) * 0.1;

// 縮放範圍
const targetScale = Math.max(0.5, Math.min(3.0, d * 4.0));
```

## 📦 相依套件

所有相依項目通過 CDN 載入：

- **Three.js** - jsDelivr CDN
- **MediaPipe Tasks Vision** - jsDelivr + Google Cloud Storage
- **es-module-shims** - 模組相容性 polyfill

*無需本地 npm 安裝*

## 🎯 使用案例

- 互動式藝術裝置
- 教育展示 (手勢識別、3D 圖形、著色器)
- 身心治療應用 (冥想視覺化)
- 遊戲控制原型
- 實時表演視覺化

## ⚠ 已知限制

- 要求開啟 GPU 加速
- 影像品質取決於攝像頭解析度
- 在低端設備上可能出現效能問題
- 需要穩定的網路連線載入 AI 模型

## 🐛 故障排除

### 問題：攝像頭無法授權
**解決方案**：
- 檢查瀏覽器相機權限設定
- 嘗試使用 HTTPS (部分瀏覽器要求)
- 允許該頁面訪問攝像頭

### 問題：手勢追蹤不穩定
**解決方案**：
- 確保充足的燈光條件
- 保持相機距離 30-100 cm
- 減少背景混亂
- 調整 `handOpenness` 平滑係數

### 問題：粒子系統卡頓
**解決方案**：
- 降低 `PARTICLE_COUNT` 值
- 禁用瀏覽器擴展 (影響效能)
- 清理瀏覽器快取
- 在無其他標籤的情況下執行

### 問題：AI 模型加載失敗
**解決方案**：
- 確認網際網路連線
- 檢查瀏覽器主控台錯誤 (F12)
- 嘗試另一個瀏覽器
- 禁用 VPN 或代理

## 📚 參考資源

- [Three.js 文件](https://threejs.org/docs)
- [MediaPipe 手部追蹤](https://mediapipe.dev/solutions/hands)
- [WebGL 著色器編程](https://webglfundamentals.org/)
- [Perlin/Simplex 雜訊](https://en.wikipedia.org/wiki/Perlin_noise)

## 📄 授權

此專案使用開源相依套件。詳見各套件授權條款。

## 🤝 貢獻

歡迎改進和功能建議！

---

**Nebula** - 將手勢化為粒子藝術 ✨
