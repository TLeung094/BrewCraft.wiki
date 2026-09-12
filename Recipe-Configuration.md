# 📜 配方設定指南 (Recipe Configuration)

BrewCraft 採用數據驅動設計，所有酒品配方皆儲存在 `plugins/BrewCraft/recipes/` 資料夾下的 YAML 檔案中。你可以自由建立無限多個配方檔！

---

## 📄 配方檔標準格式說明

以 `craft_beer.yml` 為範例：

```yaml
id: craft_beer                # 配方唯一 ID
name: 精釀啤酒                 # 酒品顯示名稱 (支援 MiniMessage 格式)
base-abv: 6.5                 # 基礎酒精度 (% ABV)
custom-model-data: 1009       # 原版 CustomModelData (若未搭配 CraftEngine)
color-hex: "#E09520"          # 藥水液體 RGB 顏色 Hex 碼
price: 85.0                   # Vault 出售基礎價格 ($)

# 釀造原料清單
ingredients:
  - material: WHEAT           # 原版 Minecraft Material
    amount: 4
  - custom-item: "craftengine:hops" # CraftEngine 自訂物品
    amount: 2

# （可選）指定 CraftEngine 出售/成品模型物品 ID
craftengine-output: "craftengine:craft_beer_bottle"

# 發酵目標設定
fermentation:
  ideal-time-minutes: 4      # 最佳發酵時間 (分鐘)
  max-time-minutes: 12       # 最長發酵時間 (超過則變質廢酒)

# 蒸餾設定
distillation:
  ideal-runs: 0              # 理想蒸餾次數 (0 代表無需蒸餾)

# 陳釀設定
aging:
  ideal-years: 1             # 理想陳釀年數
  barrel-type: OAK           # 理想木桶品種 (OAK, SPRUCE, DARK_OAK 或 CraftEngine ID)

# 飲用藥水效果 ("效果名稱:等級:持續秒數")
effects:
  - "SPEED:2:400"
  - "HASTE:1:300"
```

---

## 🎨 引入 CraftEngine 自訂物品

BrewCraft 原生深度整合 CraftEngine：

1. **自訂發酵原料**：
   在 `ingredients` 欄位中使用 `custom-item: "craftengine:item_id"` 或 `craftengine: "craftengine:item_id"`。
2. **自訂成品外觀容器**：
   在配方根節點加上 `craftengine-output: "craftengine:output_item_id"`，抽取酒液時將自動生成 CraftEngine 的 3D 模型物品。
