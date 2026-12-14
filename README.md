# 垂直農場光照 Vertical Farm Lighting

Beer–Lambert 冠層截光（`I = I0·e^(−k·LAI)`）結合 LED 光譜（R/B/FR）、DLI（PPFD × 時數 × 0.0036）與直角雙曲線光合作用–生長模型，掃描光週期對上電費，找出利潤最佳的照光時數。

## 功能
- 作物預設（萵苣／羅勒／草莓／番茄苗）、PPFD、光週期、LAI、消光係數 k、光譜比例、LED 光效、CO₂、溫度、電價、售價、面積
- 冠層截光剖面圖、光週期×利潤曲線與最佳點標記、一鍵套用最佳光週期
- DLI、截光率、鮮重增量、功率、電費、利潤、每公斤鮮重電費等即時指標
- 單一自包含 `index.html`，零外部相依，`window.__app` 暴露純函數（dli / lightInterception / photosynthesis / evaluate / optimizePhotoperiod 等）

## 免責聲明
非營利教育用途，教學示意模型。所有係數為示意值，不構成栽培、投資或採購建議；實際種植請依品種試驗與現場量測調整。
