# 📖 指令與權限 (Commands & Permissions)

## 💬 指令列表

| 指令 | 說明 | 預設權限 |
|---|---|---|
| `/brewcraft help` | 顯示指令幫助說明選單 | `brewcraft.use` |
| `/brewcraft recipes` (或 `/brew menu`) | 開啟 54 格互動式釀酒圖鑑 GUI 介面 | `brewcraft.use` |
| `/brewcraft titles` (或 `/brew achievements`) | 開啟成就與稱號管理 GUI 介面 | `brewcraft.use` |
| `/brewcraft stats [玩家]` | 查看自己或指定玩家的釀酒與飲酒數據 | `brewcraft.use` |
| `/brewcraft sell` | 出售手中拿著的成品酒（搭配 Vault 品質動態計價） | `brewcraft.use` |
| `/brewcraft reload` | 重載配置文件與配方檔 | `brewcraft.admin` |
| `/brewcraft give <玩家> <配方ID> [星級]` | 給予玩家指定品質 (1-5 星) 的酒品 | `brewcraft.admin` |
| `/brewcraft drunk <玩家> [set\|add] [數值]` | 查看或調整指定玩家的醉酒點數 | `brewcraft.admin` |
| `/brewcraft setsobriety` | 將執行者目前的站立座標設置為斷片醒酒傳送點 | `brewcraft.admin` |

---

## 🔑 權限節點

```yaml
permissions:
  brewcraft.use:
    description: 允許玩家使用基礎釀酒、查看圖鑑、成就稱號與出售酒品
    default: true
  brewcraft.admin:
    description: 允許管理員重載配置、給予酒品、調整醉酒值與設置醒酒點
    default: op
```
