# 于淳全｜個人簡歷網站

輔仁大學「計算機概論」專案實作：個人簡歷網頁設計與 Git / GitHub 實作驗收。

* 製作方式：本網站由我與 AI 共同協作，內容與需求由我提供，並以 Git / GitHub 管理版本。
* 網站預覽：https://mason960919-cpu.github.io/-/
* Repo:https://github.com/mason960919-cpu/-.git

## 專案結構

```text
index.html        單頁式個人簡歷（About / Skills / Experience / Projects / Contact）
avatar.jpg        個人大頭照（米色暖調履歷頭像）
README.md         專案說明、Git 工作流與 A/B 實驗紀錄
```

## 功能重點

* 響應式設計：含 `<meta name="viewport" content="width=device-width, initial-scale=1.0">`，寬度 `< 600px` 時改為單欄。
* 視覺與互動：採用米色與暖棕主色調，搭配導覽列平滑捲動、聯絡標籤與專案卡片

## Git / GitHub 流程紀錄

| 項目 | 內容 |
| :--- | :--- |
| 功能分支 + PR | `feature/...` → `PR #1`（已合併） |
| A 版（進度條） | `feature/skills-bars` → `PR #2`（已合併） |
| B 版（標籤雲） | `feature/skills-tags` → `PR #3`（未合併 / 已關閉，保留對照） |
| 版本回復示範 | `chore/revert-demo` → `PR #4`（已合併） |
| 部署 | GitHub Pages，來源為 `main` 分支 |

## A/B 版本實驗：Skills 區塊

* A：進度條版（`feature/skills-bars`）
* B：標籤雲版（`feature/skills-tags`）

**採用 A（進度條版）的原因：**

1. 進度條可以直接呈現各項技能的熟悉程度比例，閱讀上較直覺。
2. 比例呈現能清楚區分基礎程式、英文能力與商業策略研究等不同項目的投入程度。
3. 在手機窄螢幕下也能維持整齊的單欄排版。

**未採用 B（標籤雲版）的原因：**

1. 標籤雲僅以關鍵字排列，較難一眼看出不同技能的熟練度差異。
2. 標籤數量增加後容易產生多行換行，視覺重心不如進度條集中。

B 版的 PR 保留未合併（或關閉），作為 A/B 實驗的對照紀錄。

## 版本回復（Revert commit）

為了保留正式網站內容，本次在獨立的 `chore/revert-demo` 分支示範版本回復，不直接回退正式網站的功能。先建立一筆只加入暫時 README 註記的測試 commit，再建立反向 commit，還原該註記。Revert commit 保留在 Git 歷史中，沒有改動網站頁面。

- 測試變更 commit：`6f64c53`
- Revert commit：`958f993`
- Revert 分支：`chore/revert-demo`
- 此分支透過 `PR #4` 合併，讓流程可在 GitHub 上檢視。

這個示範說明：當變更已經提交並需要撤銷時，可以用新的反向 commit 保留歷史，而不是改寫既有提交紀錄。
