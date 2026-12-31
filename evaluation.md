# 單圖轉 3D 技術評估：套用心鳴念佛機 Demo

來源：@bei351009016 status 2135953484491170135（2026-12-24）
倉庫：https://github.com/Arekejoker/gaussian-turntable（53 stars，2026-12-30 更新）

## 技術方案（評論區+README 核實）
1. GPT Image / Qwen Image 2.1 生成正面定妝圖
2. MiniMax H3 生成 360° 環繞視頻（124 幀，首尾幀約束）
3. 提取 96-98 個訓練視角，自動相機標定
4. 3DGS（3D Gaussian Splatting）訓練 11,600 步，465,247 高斯點
5. 光流對齊優化細節
6. Three.js + Spark WebGL 實時渲染，單 HTML 離線查看器

## 授權（關鍵）
倉庫明示：**未授予開源或商用許可**，代碼/素材/模型再分發或商用需先確認權利。不能直接商用其代碼；方法（H3 環繞+3DGS）本身可自行實現，gsplat/Three.js 各有自身授權需核。

## 套用心鳴評估
- 可行：產品正面圖 → H3 環繞 → 3DGS → 網頁 360 拖動展示，demo 高級感強
- 風險：背面 AI 腦補，產品背面接口/文字可能不準，商用展示需人工核對；模型文件大（PLY 104MB、HTML 142MB，在線版約 31MB），需壓縮/串流
- 成本：H3 生成（作者稱免費）+ GPU 訓練（CUDA PyTorch+gsplat，本機無 GPU 可用 Colab T4 試）
- 替代：img2threejs（Apache-2.0）輕量網頁 3D，精度較低但授權乾淨

## 建議
Demo 先用 img2threejs 或 H3 環繞視頻做 360 展示驗證效果；正式商用自研管線或取得授權。不要直接複製該倉庫代碼商用。
