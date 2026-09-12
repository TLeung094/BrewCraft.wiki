# 💻 開發者 API (API for Developers)

BrewCraft 提供對外 API 與自訂 Bukkit 事件，方便其他插件進行擴展。

---

## 🛠️ 引入 API

### Gradle Dependencies

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.TLeung094.BrewCraft:brewcraft-api:1.0.0")
}
```

---

## 🔌 核心 API 呼叫 (`BrewCraftAPI`)

```java
import net.brewcraft.api.BrewCraftAPI;

BrewCraftAPI api = BrewCraftAPI.get();

// 檢查物品是否為 BrewCraft 酒品
boolean isBrew = api.isBrew(itemStack);

// 讀取酒品 NBT/PDC 數據
Optional<BrewData> data = api.getBrewData(itemStack);

// 獲取玩家當前醉酒點數與狀態
int points = api.getDrunkPoints(player);
DrunkState state = api.getDrunkState(player);

// 設定玩家醉酒點數
api.setDrunkPoints(player, 50);
```

---

## 📢 自訂 Bukkit 事件

你可以透過標準 Bukkit `@EventHandler` 監聽 BrewCraft 的事件：

| 事件名稱 | 觸發時機 | 是否可取消 (`Cancellable`) |
|---|---|:---:|
| `BrewFermentEvent` | 玩家抽取發酵原液時 | ✅ 是 |
| `BrewDistillEvent` | 釀造台蒸餾完成時 | ✅ 是 |
| `BrewAgeEvent` | 木桶陳釀計時與檢驗時 | ✅ 是 |
| `PlayerDrinkBrewEvent` | 玩家飲用酒品時 | ✅ 是 |
| `PlayerDrunkStateChangeEvent` | 玩家醉酒階段發生變更時 | ❌ 否 |
