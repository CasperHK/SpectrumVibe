# 🧩 SpectrumVibe: 自閉症行為評估 Web App
基於 VibeStack 的極致全端開發實踐
這是一個專為 Mobile-First 設計的專業評估工具。將思宇醫生的 57 條自閉症行為評估題目，轉化為流暢、無感加載、且具備極致型別安全的多國語言 Web App。

## ✨ 核心設計哲學

### 1. 🚶 沉浸式評估體驗 (One Question Per Page)
* 57 關卡挑戰模式：將 57 條複雜題目拆解為單頁單題，降低家長填寫時的心理壓力。
* Zero Friction 交互：點擊選項自動跳轉下一題，專為手機大拇指操作優化的 UI。
* 進度即時同步：利用 Solid.js 的響應式狀態，精準計算 1/57 到 57/57 的每一格進度。

### 2. 🛡️ VibeStack 強力支撐 (AI Vibe Coding)
* Contract-First：由 packages/shared 定義 57 題的 ArkType Schema，確保後端計算邏輯與前端顯示永不脫鉤。
* Eden Treaty：前端調用 /api/evaluate 時，TypeScript 會自動推斷 57 題的答案結構，實踐 Zero-Hallucination。
* Bun + Elysia：毫秒級的評分反饋，即使在網絡不穩定的移動環境也能秒速響應。

## 📂 專案架構
```bash
.
├── apps/
│   └── web/                 # SolidStart (Mobile-Optimized UI + Islands)
│       ├── src/components/  # Step-by-Step 評估組件
│       └── src/server/      # Elysia 評分邏輯 (加權計算與分析)
├── packages/
│   └── shared/              # 🎯 Single Source of Truth
│       └── src/questions.ts # 57 條題目的中英雙語數據與類別定義 (ArkType)
├── .cursor/rules/           # AI 憲法 (強制執行 Contract-First)
└── docker/                  # 單一容器極速部署
```

## 🚀 快速開始
1. 安裝環境
    ```bash
    bun install
    ```

2. 啟動 Vibe 開發
    ```bash
    bun dev          # 啟動全端環境
    bun typecheck    # 確保 AI vibe 出來的代碼符合 57 題的 Schema 規範
    ```

3. 開發鐵律 (每次讓 AI 生成前複製)
    ```test
    你是 VibeStack 專家，請嚴格遵守 Contract-First。先在 shared 定義 57 題的 ArkType，再用 Eden Treaty 連接前端。UI 必須是 Mobile-First 一頁一題。
    ```

## 📊 評估規則說明
本 App 嚴格遵循 思宇醫生 (Dr. Simon Siu) 提供的評分標準：
* 5 級評分制：從不、很少、有時、經常、總是。
* 4 大維度分析：社交、語言、感官、行為。
* 自動化報告：完成第 57 題後，系統會自動生成分值分佈圖與初步建議。

---

## 🛡️ 部署 (Ready for 2026)
```bash
# 一行指令完成生產環境構建
docker build -t spectrum-vibe .
```

