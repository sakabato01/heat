
# [CHARACTER] Brawler Design

## 1. Character Overview｜角色定位

Brawler 是以近身拳腳、方向性位移重擊與力量釋放為核心的近戰角色。

角色透過基礎拳腳建立攻勢，利用帶有位移的重擊改變自身與敵人的相對位置，並透過追加重擊完成攻擊。玩家可以在攻擊過程中取消至充能動作，將當前的攻擊機會轉換為後續的爆發收益。

### 1.1 Design Pillars｜核心設計特徵

- **Physicality（身體性）**
  - 強調拳腳攻擊的重量、力量傳遞與身體動作。
  - 透過蓄力、重心轉移、加速與打擊表現建立攻擊的力量感。

- **Kinetics（動能）**
  - 將角色位移與攻擊行為結合。
  - 透過不同方向的攻擊處理戰場空間問題。
  - 透過連續攻擊完成水平與垂直位置的轉換。

- **Release（力量釋放）**
  - 透過主動充能累積力量。
  - 將累積的力量轉換為追加重擊的爆發性能。
  - 由玩家決定力量累積與釋放的時機。

### 1.2 Design References｜設計靈感

| Reference | Design Characteristics |
|---|---|
| GGXX Order Sol | 主動充能、攻擊取消充能、資源管理、爆發收益 |
| GGST Sol Badguy | 身體打擊感、方向性重擊、必殺技派生、攻擊承諾 |
| FF16 Ifrit | 攻擊與位移結合、連續攻擊、空間轉換、爆發終結 |

---

## 2. Control Design｜操作設計

角色採用 A、B、C 三鍵操作結構，使用頻率為：

**A > B > C**

| Input | Name | Function |
|---|---|---|
| A | Basic Attack | 基礎拳腳與連續攻擊 |
| B | Kinetic Strike | 帶有方向性位移的重擊 |
| B2 | Impact Finish | B 的追加重擊與力量釋放 |
| C | Charge | 主動累積充能資源 |

A 負責維持基礎攻勢，B 負責戰術性攻擊與空間轉換，B2 負責完成攻擊並釋放力量，C 負責累積後續攻擊所需的資源。

### 2.1 A — Basic Attack

A 由基礎拳擊、踢擊及方向性攻擊構成，具有較低的動作承諾與較高的取消自由度，是角色使用頻率最高的攻擊手段。

| Input | Attack | Function |
|---|---|---|
| A Repeat | 連續拳腳 | 基礎傷害、維持攻勢 |
| Forward A | 踏步拳擊 | 短距離接敵 |
| Up A | 上勾拳 | 對空、浮空 |
| Down A | 低位掃腿 | 地面控制 |
| Air A | 空中連續拳腳 | 空中連段 |
| Air Up A | 向上踢擊 | 空中追擊 |
| Air Down A | 向下踢擊 | 空對地攻擊 |

A 可以透過 Gatling 形成基礎攻擊連段，並取消至 B 或 C，分別進入戰術重擊或資源累積階段。

Cancel：

- A → A
- A → B
- A → C

### 2.2 B — Kinetic Strike

B 是帶有明確方向性位移的重擊。

每一種 B 都具有獨立的運動軌跡與戰術功能，將角色的移動與攻擊整合為同一個行為。

B 本身具有完整的攻擊性能，使用時不消耗 Charge。玩家可以依照戰場狀況自由選擇所需的攻擊方向。

#### Forward B — Rush Punch

向前踏步並揮出重拳，透過攻擊快速接近敵人。

- 水平位移。
- 縮短與敵人的距離。
- 處理前方敵人。
- 建立水平追擊機會。

References：

- GGST Sol — Fafnir
- GGXX Order Sol — Rock It
- FF16 Ifrit — Heat Rush

#### Up B — Rising Uppercut

向上揮出重拳，同時帶動角色跳躍，將地面戰鬥轉換至空中。

- 垂直上升位移。
- 對空攻擊。
- 使敵人浮空。
- 建立空中攻擊機會。

References：

- GGST Sol — Volcanic Viper
- GGXX Order Sol — Storm Viper

#### Down B — Hammer Drop

跳起後向下施展重擊，在空中使用時則直接向下墜擊。

- 垂直下墜位移。
- 攻擊地面敵人。
- 處理地面敵群。
- 完成空中至地面的轉換。

References：

- GGST Sol — Bandit Bringer
- FF16 Ifrit — Pyrosault

#### B Cancel

B 完成攻擊後，可以取消至對應的 B2 追加攻擊，或取消至 C 進行充能。

- B → B2
- B → C

B 是角色的主要戰術轉換節點，同時也是當前攻擊收益與未來資源收益之間的選擇節點。

### 2.3 B2 — Impact Finish

B2 為 B 的專屬追加攻擊，負責完成前置 B 的攻擊意圖，並透過消耗 Charge 強化攻擊性能。

不同 B 具有各自對應的 B2。B2 的動作、攻擊方向與範圍延續前置 B 所建立的運動狀態，形成具有完整性格的兩段式重擊。

| Preceding Attack | B2 | Function |
|---|---|---|
| Forward B | 貫穿重拳 | 延續前進動能，向前吹飛敵人 |
| Up B | 空中爆發重擊 | 利用上升後的位置完成空中攻擊 |
| Down B | 地面爆發重擊 | 延續下墜力量，向地面及周圍釋放衝擊 |

B2 的攻擊性能由前置 B 與 Charge 共同決定。

| Factor | Effect |
|---|---|
| Preceding B | 動作、攻擊方向、攻擊形狀、戰術用途 |
| Charge | 傷害、攻擊範圍、強化表現 |

不同 B2 的充能強化沿著各自原有的戰術方向發展，使力量釋放具有不同的空間特性。

B2 作為攻擊鏈的終結段，透過傷害、吹飛及範圍攻擊改變戰場狀態，並為下一輪攻勢建立條件。

### 2.4 C — Charge

C 為角色專屬的充能操作，本身為非攻擊行為。

玩家透過主動投入行動時間累積 Charge，並將累積的力量儲存至後續 B2 使用。

| Input | Function |
|---|---|
| Hold C | 持續充能 |
| Release C | 結束充能 |
| A → C | 基礎攻擊取消至充能 |
| B → C | 重擊取消至充能 |

C 可以在中立狀態下使用，也可以透過 A 或 B 的攻擊取消進入充能狀態。

---

## 3. Special System — Charge｜角色特殊系統

### 3.1 System Overview

Charge 是 Brawler 專屬的力量累積與釋放系統。

玩家透過 C 主動累積力量，再透過 B2 消耗力量，強化追加重擊的傷害與攻擊範圍。

Charge 將玩家當前投入的行動時間轉換為未來的攻擊收益。

### 3.2 Resource Acquisition｜資源取得

Charge 透過主動充能取得。

- 中立狀態下使用 C。
- A 攻擊取消至 C。
- B 攻擊取消至 C。
- 持續充能以累積更多 Charge。

玩家可以利用攻擊所創造的戰場優勢取得充能時間，包括：

- 敵人受擊硬直。
- 敵人浮空。
- 敵人吹飛。
- 敵人虛弱。
- 攻擊所創造的安全距離。

透過攻擊取消進入充能，資源取得成為戰鬥循環的一部分。

### 3.3 Resource Consumption｜資源消耗

Charge 由 B2 消耗。

A 與 B 維持常態攻擊性能，使玩家能夠自由使用基礎攻擊與戰術工具，並選擇適合的時機透過 B2 釋放力量。

Charge 的累積程度決定 B2 的強化幅度。

主要強化項目：

- Damage（傷害）
- Attack Range（攻擊範圍）
- Attack Presentation（攻擊表現）

### 3.4 Directional Release｜方向性力量釋放

不同 B2 具有各自的充能強化方向。

| B2 | Basic Performance | Charge Enhancement |
|---|---|---|
| Forward B2 | 向前重擊、吹飛 | 水平攻擊距離、敵群覆蓋範圍 |
| Up B2 | 空中重擊 | 空中攻擊範圍、爆發傷害 |
| Down B2 | 地面重擊 | 地面衝擊範圍、周身覆蓋範圍 |

Charge 強化各個 B2 原有的戰術特性，使玩家能夠根據敵人的位置與分布選擇力量釋放的形式。

### 3.5 Resource Decision｜資源決策

B 是 Charge 系統的主要決策節點。

    A → B ─┬─ B2 → Release
           │
           └─ C  → Charge

- B → B2：完成攻擊，取得當前收益。
- B → C：累積力量，取得未來收益。

玩家可以透過不同方向的 B 處理當前的戰場狀況，再決定是否釋放力量或進一步累積資源。

Charge 系統包含三個層次的決策：

1. 何時累積力量。
2. 何時釋放力量。
3. 透過何種攻擊釋放力量。

資源不限制戰術工具的使用，只影響戰術工具的後續發展。

---

## 4. High HEAT — Momentum｜高 HEAT 強化

### 4.1 System Overview

Brawler 的高 HEAT 強化以 Momentum（動能延續）為核心。

HEAT 提升角色的動作銜接效率、攻擊位移性能、攻勢延續能力及充能效率。

隨著 HEAT 提升，角色能夠更流暢地在不同方向的重擊之間轉換，將具有獨立動作承諾的攻擊組合成連續的運動軌跡。

Charge 負責力量釋放的強度，HEAT 負責力量運用的流暢程度。

### 4.2 A Enhancement — Attack Flow

高 HEAT 提升基礎拳腳的動作銜接效率，縮短部分攻擊的收招時間。

- 提升基礎攻擊的連續性。
- 提升 A → B 的銜接效率。
- 提升 A → C 的銜接效率。
- 提升基礎攻擊轉換至其他行動的效率。

A 維持角色主要的攻擊入口定位，並在高 HEAT 下提供更加流暢的攻勢展開。

### 4.3 B Enhancement — Directional Shift

高 HEAT 開放不同方向 B 之間的條件式取消。

玩家可以透過方向輸入決定下一個運動狀態，將水平、上升與下墜攻擊組合成連續的攻擊軌跡。

Normal HEAT：

    Forward B → Recovery
    Up B      → Recovery
    Down B    → Recovery

High HEAT：

    Forward B → Up B → Down B → B2

    Down B → Forward B → B2

    Up B → Air Forward B → B2

Directional Shift 建立於不同方向的 B 之間。

- 透過方向轉換延續攻擊動能。
- 提升攻擊過程中的位置調整能力。
- 提升地面與空中戰鬥的轉換效率。
- 透過連續位移處理不同位置的敵人。
- 透過對應的 B2 完成攻擊。

### 4.4 B2 Enhancement — Follow Through

高 HEAT 提升 B2 完成攻擊後的攻勢延續能力。

玩家可以利用 B2 所創造的吹飛、浮空及敵群分離狀態，透過後續位移與攻擊重新建立攻勢。

主要用途：

- 追擊被吹飛的敵人。
- 延續對浮空敵人的攻擊。
- 轉換攻擊目標。
- 調整自身戰鬥位置。
- 持續處理戰場中的其他威脅。

B2 維持力量釋放與攻擊終結的定位，高 HEAT 提升終結後重新進入戰鬥循環的效率。

### 4.5 C Enhancement — Rapid Charge

高 HEAT 提升 C 的充能效率，使玩家能夠在相同的充能時間內取得更多 Charge。

充能由玩家主動執行，並透過 A → C 或 B → C 的取消路徑融入戰鬥過程。

- 提升單位時間的 Charge 取得量。
- 提升短時間充能的收益。
- 提升攻擊空檔的資源利用效率。
- 提升力量累積與釋放的頻率。

### 4.6 HEAT Enhancement Summary

| System | Normal HEAT | High HEAT |
|---|---|---|
| A | 基礎拳腳與 Gatling | 提升動作銜接效率 |
| B | 獨立方向性重擊 | 提升位移與方向轉換能力 |
| B → B | 獨立攻擊週期 | 不同方向間的條件式取消 |
| B2 | 力量釋放與攻擊終結 | 提升終結後的攻勢延續能力 |
| C | 基礎充能效率 | 提升充能效率 |

---

## 5. Gatling & Cancel System｜取消系統

Brawler 的基礎取消結構具有明確的方向性。

攻擊由基礎拳腳展開，進入戰術重擊，再透過追加攻擊完成力量釋放。充能則作為攻擊過程中的另一個分支。

### 5.1 Normal HEAT Gatling Table

| From / To | A | B | B2 | C |
|---|---|---|---|---|
| A | O | O | X | O |
| B | X | X | O | O |
| B2 | X | X | X | X |
| C | X | X | X | X |

### 5.2 High HEAT Gatling Table

| From / To | A | B | B2 | C |
|---|---|---|---|---|
| A | O | O | X | O |
| B | X | Conditional | O | O |
| B2 | X | X | X | X |
| C | X | X | X | X |

Legend：

- O：允許直接取消。
- X：無直接取消權限。
- Conditional：符合特定方向與狀態條件時允許取消。

High HEAT 的 B → B 取消建立於不同方向的 B 之間。

Gatling Table 定義直接取消權限。角色的完整戰鬥循環同時包含動作完成後的攻擊銜接、移動狀態轉換及敵人受擊狀態所創造的追擊機會。

### 5.3 Cancel Routes

Basic Attack Route：

    A → A → A

Kinetic Strike Route：

    A → B

Impact Finish Route：

    A → B → B2

Charge Route：

    A → C

    A → B → C

High HEAT Directional Shift Route：

    A → Forward B → Up B → Down B → B2

    A → Forward B → Up B → C

### 5.4 Cancel Design Principles

- A 作為基礎攻擊入口，具有較高的取消自由度。
- B 作為戰術轉換節點，具有方向性位移與後續分支。
- B2 作為攻擊終結段，完成力量釋放。
- C 作為資源取得分支，將當前攻擊機會轉換為未來收益。
- High HEAT 透過條件式取消擴展攻擊路徑。
- 攻擊所創造的戰場狀態成為下一輪攻勢的開始條件。

整體設計採用有限的取消鏈與開放的戰鬥循環。

---

## 6. Charge & HEAT Relationship｜雙系統關係

Charge 與 HEAT 分別作用於角色的力量輸出與運動性能，兩者共同決定 Brawler 當前的戰鬥性格。

| Category | Charge | HEAT |
|---|---|---|
| Acquisition | 主動充能 | 戰鬥操作表現 |
| Core Function | 累積與釋放力量 | 延續攻擊動能 |
| Target | B2 | A、B、B2、C |
| Enhancement | 傷害、範圍、爆發表現 | 銜接、位移、充能效率 |
| Payoff | 瞬間爆發 | 持續性戰鬥性能 |

### 6.1 Combat Performance

不同 Charge 與 HEAT 狀態形成不同的戰鬥性能組合。

| HEAT | Charge | Combat Characteristics |
|---|---|---|
| Low | Low | 基礎拳腳與具有重量感的方向性重擊 |
| Low | High | 基礎動能與高爆發力量釋放 |
| High | Low | 高機動性與連續方向性攻擊 |
| High | High | 高動能與高爆發力量釋放 |

低 HEAT 時，角色強調個別重擊的重量與動作承諾。

高 HEAT 時，角色強調連續攻擊、方向轉換與攻勢延續。

高 Charge 則使各種戰鬥狀態下的 B2 具備更強的爆發能力。

---

## 7. Combat Loop｜核心戰鬥循環

### 7.1 Basic Combat Loop

    A — Basic Attack
    │
    ├─ A — Continue Attack
    │
    ├─ C — Charge
    │
    └─ B — Kinetic Strike
       │
       ├─ B2 — Impact Finish
       │       └─ Release Charge
       │
       └─ C — Charge
               └─ Accumulate Charge

    ↓

    Reposition / Enemy Hit Reaction

    ↓

    Re-engage

Brawler 透過 A 建立基礎攻勢，透過 B 改變戰場位置與敵人狀態，再根據當前需求選擇充能或追加重擊。

攻擊所創造的戰場優勢成為下一輪攻擊與資源累積的基礎。

### 7.2 High HEAT Combat Loop

    A — Basic Attack
    │
    └─ B — Kinetic Strike
       │
       ├─ Directional Shift
       │  └─ Different Direction B
       │
       ├─ B2 — Impact Finish
       │  └─ Follow Through
       │
       └─ C — Rapid Charge

    ↓

    Re-engage

隨著 HEAT 提升，角色可以更有效率地連接不同方向的攻擊、累積力量及重新建立攻勢，形成兼具重量感、運動性與爆發力的近身戰鬥循環。

### 7.3 Payoff Curve｜戰鬥收益曲線

Brawler 的收益曲線以主動資源投資與瞬間爆發為核心。

Normal HEAT：

    基礎攻勢 → 戰術重擊 → 充能 → 基礎攻勢 → 爆發釋放

High HEAT：

    連續攻勢 → 方向轉換 → 快速充能 → 連續攻勢 → 爆發釋放

Charge 使玩家能夠主動降低當前的攻擊收益，換取未來更高的爆發收益。

High HEAT 提升基礎攻勢的連續性，縮短資源累積所需的時間，使力量釋放更頻繁地融入戰鬥循環。

玩家透過充能時機、攻擊方向與力量釋放時機，主動決定自身的戰鬥收益曲線。

---

## 8. Design Summary｜角色設計摘要

| Category | Design |
|---|---|
| Character Type | Kinetic Brawler |
| Design Pillars | Physicality / Kinetics / Release |
| Input Frequency | A > B > C |
| A | Basic Attack |
| B | Directional Kinetic Strike |
| B2 | Directional Impact Finish |
| C | Charge |
| Special System | Charge |
| Resource Acquisition | 主動充能、攻擊取消充能 |
| Resource Consumption | B2 力量釋放 |
| Resource Enhancement | B2 傷害、攻擊範圍及攻擊表現 |
| High HEAT System | Momentum |
| High HEAT Enhancement | 攻擊銜接、方向轉換、攻勢延續、充能效率 |
| Core Decision | 攻擊方向、充能時機、力量釋放時機 |
| Payoff Curve | 主動資源投資與瞬間爆發 |
| References | Order Sol / GGST Sol / FF16 Ifrit |

Brawler 透過攻擊產生位移，透過位移建立戰場優勢，透過戰場優勢累積力量，並透過追加重擊釋放力量。

Charge 決定力量釋放的強度，HEAT 決定整體戰鬥循環的運轉效率。
