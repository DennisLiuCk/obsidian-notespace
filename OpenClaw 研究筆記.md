# OpenClaw 研究筆記

## 什麼是 OpenClaw？

OpenClaw（前身為 Clawdbot、Moltbot）是由 Peter Steinberger 開發的**開源自主 AI 代理框架**。它不只是聊天機器人，而是一個能在你的裝置上本地運行、透過訊息平台與你互動、並代替你執行任務的 AI 助手系統。

> 核心定位：LLM 提供智慧，OpenClaw 提供作業系統。

---

## 發展時間線

| 時間 | 事件 |
|------|------|
| 2025 年 11 月 | Peter Steinberger 以 **Clawdbot** 名稱發布（源自 Anthropic 的 Claude） |
| 2026 年 1 月 27 日 | 因 Anthropic 商標問題改名為 **Moltbot** |
| 2026 年 1 月 30 日 | 再次改名為 **OpenClaw**（龍蝦主題命名） |
| 2026 年 2 月初 | GitHub 星數突破 100K，一週內吸引 200 萬訪客 |
| 2026 年 2 月 14 日 | Steinberger 宣布加入 OpenAI，專案移交開源基金會 |

---

## 三層架構

OpenClaw 的核心設計將 AI 助手視為**基礎設施問題**，而非單純的 Prompt 工程問題。

### 1. Gateway（閘道 / 控制平面）

- 本地常駐服務，預設綁定 `ws://127.0.0.1:18789`
- 管理 Session、頻道路由、工具調度、事件處理
- 提供 Control UI 與 WebChat 介面

```
訊息進入 → Gateway 路由 → Agent Session → 呼叫 LLM → 執行工具/技能 → 回覆原頻道
```

### 2. Context Assembly（上下文組裝）

發送給 LLM 的上下文包含：
- **基礎 Prompt**：OpenClaw 核心指令
- **Skills Prompt**：可用技能的精簡列表
- **Workspace 上下文**：`AGENTS.md`、`SOUL.md`、`TOOLS.md`
- **Per-run 覆寫**：每次執行的特定覆蓋設定

系統會自動處理不同模型的 context 上限，並保留 compaction reserve 確保回應不會被截斷。

### 3. Skills System（技能系統）

技能是 OpenClaw 最核心的擴展機制：
- 每個 Skill 是一個包含 `SKILL.md` 的資料夾
- 用自然語言描述代理如何處理特定領域任務
- 存放於 `~/.openclaw/workspace/skills/<skill>/SKILL.md`
- 透過 **ClawHub** 註冊表發現和安裝技能
- 提供 100+ 預設 AgentSkills 套件

---

## 核心元件一覽

| 元件 | 功能 |
|------|------|
| **Browser Control** | 專屬 Chrome/Chromium（CDP 協定）控制瀏覽器 |
| **Canvas + A2UI** | Agent 驅動的視覺化工作區 |
| **Voice Wake/Talk** | 語音喚醒與對話（透過 ElevenLabs） |
| **Nodes** | 裝置本地執行器（相機、截圖、定位、通知） |
| **Cron + Webhooks** | 排程自動化與 Gmail Pub/Sub |
| **Skills Platform** | 技能管理平台（內建 / 託管 / 工作區技能） |

---

## 支援平台與頻道

**執行環境：** macOS、iOS、Android、Linux（Node >= 22）

**訊息頻道（50+）：**
- WhatsApp、Telegram、Slack、Discord
- Signal、iMessage、Google Chat、Microsoft Teams
- Matrix、Zalo、WebChat 等

**技術棧：**
- Runtime: Node.js >= 22
- 套件管理: npm / pnpm（推薦）/ bun
- UI: React（Control UI、WebChat）
- 頻道庫: Baileys（WhatsApp）、grammY（Telegram）、Bolt（Slack）、discord.js、signal-cli

---

## 安全注意事項

OpenClaw 擁有 OS 級別的存取權限（檔案讀寫、Shell 命令、瀏覽器控制、Email 存取等），因此安全風險不可忽視：

- **DM 配對模式**：未知發送者需通過驗證碼配對
- **技能生態風險**：ClawHub 上曾有超過 5,700 個技能，但缺乏程式碼簽章與審查流程，研究者估計 12-20% 的技能存在惡意或漏洞
- **已知漏洞**：CVE-2026-25253（CVSS 8.8）允許透過瀏覽器遠端執行程式碼
- **暴露實例**：Bitsight 觀察到超過 30,000 個公開暴露的 OpenClaw 實例

> **使用建議**：謹慎安裝第三方技能、不要將 Gateway 暴露到公網、定期更新版本。

---

## 快速開始

```bash
# 安裝
npm install -g openclaw@latest

# 初始化設定（引導設定 Gateway、Workspace、頻道、技能）
openclaw onboard --install-daemon

# 啟動 Gateway
openclaw gateway --port 18789 --verbose

# 更新
openclaw update --channel stable
```

設定檔位於 `~/.openclaw/openclaw.json`。

---

## 為什麼重要？

OpenClaw 代表了 AI 發展的一個重要趨勢轉變：

1. **從對話到行動**：不再只是回答問題，而是自主執行任務
2. **本地優先**：資料與記憶存儲在本地（Markdown 檔案），保障隱私
3. **模型無關**：支援 Claude、GPT、DeepSeek、Ollama 等多種 LLM
4. **開源生態**：MIT 授權，社群驅動的技能市場

> 本地 Gateway + 代理迴圈 + 技能系統 + 持久記憶的架構模式，可能成為未來個人 AI 代理的藍圖。

---

## 參考資源

- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenClaw Complete Guide 2026 - NxCode](https://www.nxcode.io/resources/news/openclaw-complete-guide-2026)
- [How OpenClaw Works - Medium](https://bibek-poudel.medium.com/how-openclaw-works-understanding-ai-agents-through-a-real-architecture-5d59cc7a4764)
- [What is OpenClaw - DigitalOcean](https://www.digitalocean.com/resources/articles/what-is-openclaw)
- [OpenClaw Architecture Explained - Substack](https://ppaolo.substack.com/p/openclaw-system-architecture-overview)
- [OpenClaw Security - CrowdStrike](https://www.crowdstrike.com/en-us/blog/what-security-teams-need-to-know-about-openclaw-ai-super-agent/)
