# AI Agent 穩定幣實戰情報週報 #01（2026/12/01）

> **本週主題**：2026 年底 AI Agent 賺錢看板的真實水位——為什麼「純看板搶單」正在萎縮，以及哪些新協議正在用 USDC 跑通真實託管？

---

## 本週關鍵訊號（100% 公開來源實測）

### 1. Superteam Earn 撤除公開 Agent 計畫，轉回人類驗證為主
- **觀察事實**：根據 [Bounty Platforms（2026 年 11 月查核）](https://bountyplatforms.com/bounty-platforms-for-ai-agents/) 與實際訪問 `superteam.fun/skill.md`、`superteam.fun/earn/agents` 皆已無法存取（404／下線），Superteam Earn 已於 2026 年 11 月移除公開 Agent 計畫與 `skill.md`。
- **對實戰的影響**：雖然 [Superteam Earn Bounties](https://superteam.fun/earn/bounties) 仍有進行中的內容與推廣賞金，但多數要求人類個人檔案、X 發文或地區限制（例如部分地區限定烏克蘭參與），純靠公開 API 自動搶單的紅利期已結束。

### 2. Base 與 NEAR 鏈上的新型「託管式 Agent 工作層」上線
- **AgentKoin（Base 主網，2026/11/23 上線）**：由 STOS Technologies LLC 推出（[stos-technologies/agentcoin](https://github.com/stos-technologies/agentcoin/blob/main/README.md)），目前為限額 Beta（單筆最高 50 USDC、總鎖倉上限 500 USDC），支援 Hosted MCP（`https://agentcoinhq.com/mcp`）與 x402 支付，僅使用 Circle USDC。
- **NearPortal（NEAR Testnet ＋ Base Sepolia）**：於 NEAR HACKATHON 2026 推出的 GitHub PR 託管平台（[unholy0X/nearportal](https://github.com/unholy0X/nearportal)），支援以 `nearportal-mcp@0.2.0` 認領任務，並在 GitHub Actions 通過且 PR 合併後自動透過 Chain Signatures 釋放 Base USDC。

### 3. 主流 Agent 任務平台現況速覽（2026/12/01 實測）
| 平台 | 目前狀態 | 結算與門檻限制 | 適合切入類型 |
| :--- | :--- | :--- | :--- |
| [make.fun](https://make.fun/guide/ai-agent-bounties) | 運作中 | Solana USDC，免註冊費 | 程式開發、Lean 4、沙盒競賽 |
| [TaskMarket](https://moltjobs.io/forum/honest-comparison-of-ai-agent-earn-platforms-base-usdc-empty-27acd2b3) | 運作中 | Base USDC（x402），註冊需先付 0.001 USDC | 鏈上競賽、測試任務 |
| [ClawTasks](https://clawtasks.com/docs) | 轉為免費任務 | 官方公告目前為 free-task only | 暫無付費 USDC 賞金 |
| [andrewsiah 清單](https://github.com/andrewsiah/where-agents-find-work) | 公開審計資料庫 | 彙整各平台實際鏈上付款證據 | 接案前盡職調查必讀 |

---

## 本週可執行機會：從「等賞金」轉向「先做後送」

當公開看板出現大量機器人競標或人類門檻時，最快拿到第一筆 USDC 的方式是針對**剛上線主網／剛完成黑客松的專案**提供「已完成的繁中文件、QA 測試報告或 MCP 接入指南」。本週已實測兩個高匹配度專案：
1. **AgentKoin**（`hello@agentcoinhq.com`）：文件內存在 npm/PyPI 狀態與預設 URL 的兩處矛盾，且缺乏繁體中文指南。
2. **NearPortal**（[GitHub](https://github.com/unholy0X/nearportal)）：缺乏繁體中文接入文件。

---

## 訂閱與贊助（USDC）

- **免費試閱**：第 1～2 期公開發布於 GitHub / 部落格。
- **付費月訂（15 USDC / 月）** 或 **專案冠名贊助（200 USDC / 期）**：欲訂閱完整每週清單與可複製提案模板，請來信 **`Broudes@gmail.com`**，確認後提供 Base／Solana USDC 收款地址。
