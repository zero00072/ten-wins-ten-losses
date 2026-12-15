# ten-wins-ten-losses ⚔️ — 十勝十敗：以《官渡之戰》演繹規格驅動 AI 開發工作流

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-black?style=flat-square&logo=agentskills&logoColor=white)](https://agentskills.io)
[![License](https://img.shields.io/github/license/zero00072/ten-wins-ten-losses?style=flat-square)](LICENSE)

`ten-wins-ten-losses` 是一套實踐**規格驅動開發（SDD）**與**漸進式揭露（Progressive Disclosure）**的 AI 代理技能包（Agent Skill），為與 AI 幕僚協作的開發者提供嚴格的規格審查、版本差異增量實作與不變行為重構流程。它以《官渡之戰》四位曹營謀臣宿將分權協作，將需求釐清、架構審定、程式碼實作至重構淬鍊收束為章法井然的工作流。

> 今紹有十敗，公有十勝；紹兵雖盛，不足懼也。 — 郭嘉

<details>
<summary>展開完整〈十勝十敗論〉全文</summary>

1. 紹繁禮多儀，公體任自然，此道勝也。
2. 紹以逆動，公以順率，此義勝也。
3. 桓、靈以來，政失於寬，紹以寬濟，公以猛糾，此治勝也。
4. 紹外寬內忌，所任多親戚，公外簡內明，用人惟才，此度勝也。
5. 紹多謀少決，公得策輒行，此謀勝也。
6. 紹專收名譽，公以至誠待人，此德勝也。
7. 紹恤近忽遠，公慮無不周，此仁勝也。
8. 紹聽讒惑亂，公浸潤不行，此明勝也。
9. 紹是非混淆，公法度嚴明，此文勝也。
10. 紹好為虛勢，不知兵要，公以少克眾，用兵如神，此武勝也。

公有此十勝，於以敗紹無難矣。

</details>

## 安裝（Install）

**首選（透過 `mise` 與 Skills CLI）**：

```bash
mise use -g node@lts pnpm
npx skills add zero00072/ten-wins-ten-losses
```

**備選（手動取得至 AI 代理技能目錄，如 `.agent/skills/ten-wins-ten-losses` 或全域技能庫）**：

使用 `jj`：

```bash
jj git clone https://github.com/zero00072/ten-wins-ten-losses.git .agent/skills/ten-wins-ten-losses
```

使用 `git`：

```bash
git clone https://github.com/zero00072/ten-wins-ten-losses.git .agent/skills/ten-wins-ten-losses
```

## 快速開始（Quick start）

1. 開啟一個已啟用 `jj` 或 `git` 版本控制的專案目錄。
2. 對 AI 幕僚下達開局軍令：

   ```text
   奉孝，魏武揮鞭，為我安營紮寨。專案名為：【您的專案名稱】
   ```

3. 奉孝會在專案 `docs/` 目錄布設四份標準文書（`specification.md`、`wishlist.md`、`questions.md`、`refactoring_notes.md`）；接著於 `docs/wishlist.md` 寫下構想，並依流程呼叫各幕僚推進。

## 點將錄與觸發詞（Personas）

四位名臣宿將各司其職、互不越權，皆由主公（使用者）依觸發詞調遣：

| 幕僚             | 職稱   | 核心職責                                                       | 觸發詞                                                               | SOP 詳規                              |
| :--------------- | :----- | :------------------------------------------------------------- | :------------------------------------------------------------------- | :------------------------------------ |
| **郭嘉（奉孝）** | 設計師 | 籌劃《營陣綱目》、藉《問對錄》釐清需求並負責「安營紮寨」初始化 | `奉孝安在`、`奉孝何在`、`奉孝`、`魏武揮鞭`、`安營紮寨`、`初始化專案` | [fengxiao.md](references/fengxiao.md) |
| **荀彧（文若）** | 審核師 | 依版本差異增量審查規格、批註諍言並執掌唯一「許昌結案」權限     | `文若安善`、`文若`                                                   | [wenruo.md](references/wenruo.md)     |
| **徐晃（公明）** | 執行者 | 嚴守規格疆界與 TDD（若適用），依差異增量鑄兵並驗證綠燈         | `公明聽令`、`公明出擊`、`公明`                                       | [gongming.md](references/gongming.md) |
| **荀攸（公達）** | 重構師 | 實施不更易外顯行為的架構淬鋒，並撰寫《淬鋒劄記》留存驗證實據   | `公達何在`、`公達`、`烏巢轉折`、`火燒烏巢`                           | [gongda.md](references/gongda.md)     |

## 十大戰略階段（Workflow）

| 階段 | 名號     | 執掌 | 核心方略                                                   |
| :--- | :------- | :--- | :--------------------------------------------------------- |
| 0    | 安營紮寨 | 奉孝 | 勘定 `docs/` 軍帳，複製四份範本並定鼎專案標題。            |
| 1    | 魏武揮鞭 | 主公 | 於 `docs/wishlist.md` 親書宏圖大略。                       |
| 2    | 奉孝獻策 | 奉孝 | 剖判軍情、釐清需求，草擬 `docs/specification.md`。         |
| 3    | 軍令如山 | 主公 | 回覆 `docs/questions.md` 疑義，奉孝據此修訂綱目。          |
| 4    | 文若審議 | 文若 | 依版本差異增量審閱規格，批註嚴厲諍言。                     |
| 5    | 謀士辯論 | 奉孝 | 逐條答覆批文，修訂綱目或呈報主公聖裁。                     |
| 6    | 戰略拍板 | 主公 | 裁決重大爭議。                                             |
| 7    | 許昌結案 | 文若 | 複核風險已弭，正式批示結案准行。                           |
| 8    | 公明出擊 | 公明 | 依版本差異鎖定規格增量，測試先行、鑄兵並驗收綠燈。         |
| 9    | 烏巢轉折 | 公達 | 實施不變行為之架構重構，並立 `docs/refactoring_notes.md`。 |

## 核心兵法（Core Principles）

1. **零配置安營紮寨**：奉孝透過 `assets/` 標準範本庫一鍵布陣，自動生成四份固定檔名文書並代入專案名稱。
2. **版本差異增量追蹤（`jj diff` / `git diff`）**：文若審查與公明出擊皆以版本差異為唯一增量標的，不虛耗算力重審已決之局。
3. **謀士辯論與邊界安全閥**：凡遇規格模糊或邊界未明，一律停工並錄入 `docs/questions.md` 請示主公，嚴禁擅自揣度。

## 規範與文件索引（References）

| 文件                                                | 用途                                         |
| :-------------------------------------------------- | :------------------------------------------- |
| [SKILL.md](SKILL.md)                                | 技能入口定義、角色路由表與全局約束           |
| [style_guide.md](references/style_guide.md)         | 文書命名、標題層級、評論串格式與中英混排體例 |
| [tdd_guide.md](references/tdd_guide.md)             | 全新專案 TDD 適用性判準與標準測試指令對照    |
| [specification.md](assets/specification.md)         | 《營陣綱目》標準範本                         |
| [wishlist.md](assets/wishlist.md)                   | 《許願池》標準範本                           |
| [questions.md](assets/questions.md)                 | 《主公問對錄》標準範本                       |
| [refactoring_notes.md](assets/refactoring_notes.md) | 《淬鋒劄記》標準範本                         |

## 開發（Development）

本倉庫以 `mise` 管理 `dprint` 與 `jj`：

```bash
mise install
mise exec -- dprint fmt
mise exec -- dprint check
```

## 授權（License）

[MIT](LICENSE) © 2026 Zhang Xiaowei
