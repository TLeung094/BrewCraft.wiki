# 🔌 第三方插件整合 (Integrations)

BrewCraft 無縫支援當前 Bukkit 生態系中的主流插件：

---

## 1. 💰 Vault 經濟系統

- **售價計算公式**：
  $$\text{最終售價} = \text{配方基礎售價} \times \left( \frac{\text{品質星級}}{3} \right) \times \text{數量}$$
  *例如：1 瓶 5 星酒（基礎售價 $90），售出可獲得 $150；3 星酒獲得 $90；1 星酒獲得 $30。*
- **指令**：`/brewcraft sell`

---

## 2. 🎨 CraftEngine 自訂物品與方塊

- **自訂原料**：發酵階段支援輸入 CraftEngine 的自訂原料。
- **自訂成品**：抽取酒液時可套用 CraftEngine 的自訂瓶子模型。
- **自訂木桶**：支援 CraftEngine 的自訂木桶方塊判別木頭品種。

---

## 3. 🧩 PlaceholderAPI 變數列表

若伺服器安裝了 PlaceholderAPI，可於 Scoreboard、TAB、Chat 等插件中使用以下變數：

| 變數 (Placeholder) | 說明 | 範例輸出 |
|---|---|---|
| `%brewcraft_title%` | 玩家目前配戴之稱號 | `<gold>[釀酒大師]</gold>` |
| `%brewcraft_drunk_points%` | 玩家目前醉酒值 (0-100) | `45` |
| `%brewcraft_drunk_state%` | 玩家目前醉酒階段名稱 | `微醺` |
| `%brewcraft_drunk_state_formatted%` | 帶有 MiniMessage 顏色之醉酒階段 | `<yellow>微醺</yellow>` |
| `%brewcraft_crafted_count%` | 玩家釀造總數量 | `12` |
| `%brewcraft_five_star_count%` | 玩家釀造 5 星成品數量 | `3` |
| `%brewcraft_drunk_count%` | 玩家飲酒總數 | `28` |
| `%brewcraft_blackouts_count%` | 玩家斷片總次數 | `1` |
