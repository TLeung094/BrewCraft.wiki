# 🚀 快速入門 (Getting Started)

## 📋 環境需求

在安裝 BrewCraft 之前，請確認你的伺服器符合以下條件：
- **Minecraft 版本**：1.21.4+ / 1.21.11+ / 26.2 (Paper 26.2 / DivineMC / Folia)
- **Java 版本**：Java 21 或更高版本 (推薦 Java 25)
- **相容伺服器核心**：
  - Paper 26.2
  - Folia 26.2
  - DivineMC 26.2
  - Purpur 1.21+

---

## 📥 安裝步驟

1. 從 [GitHub Releases](https://github.com/TLeung094/BrewCraft/releases) 下載最新的 `BrewCraft-1.0.0.jar` 檔案。
2. 將下載的 `.jar` 檔案直接放入伺服器的 `plugins/` 資料夾內。
3. （可選）放入軟依賴插件：
   - **Vault**（搭配經濟插件如 EssentialsX）
   - **CraftEngine**（自訂材質/物品/方塊）
   - **PlaceholderAPI**（變數支援）
4. 重啟伺服器。

---

## ⚙️ 配置文件說明 (`config.yml`)

插件首次載入後會自動生成 `plugins/BrewCraft/config.yml` 檔案：

```yaml
options:
  # 語系設定：zh_tw (繁體中文), en (英文)
  language: zh_tw
  # 是否開啟除錯日誌
  debug: false
  # 醉酒點數自然衰減間隔 (秒)
  drunk-decay-interval: 5
  # 每次衰減點數
  drunk-decay-amount: 2

sobriety:
  # 是否開啟斷片醒酒傳送機制
  enabled: true
```

修改完畢後執行 `/brewcraft reload` 即可即時生效。
