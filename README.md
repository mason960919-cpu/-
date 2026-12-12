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
| 版本回復 | 使用 `git revert`（見下方說明） |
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

## 版本回復（git revert）

我在這次作業中使用 `git revert` 回復某個 commit，原因是嘗試修改頁面標題或樣式測試時，發現該變更不符預期或造成顯示問題。因為這個 commit 已經推送到 `main` 分支，所以我不用 `reset` 改寫歷史，而是用 `git revert` 建立一個反向 commit 把它還原，這樣歷史紀錄仍然完整保留，也方便日後追溯這次測試。


<!-- revert-demo: temporary test marker -->
