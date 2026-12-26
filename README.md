# 短片策劃與場景拆分 Video Plan

按片長、故事弧同視覺風格將短片拆成逐場計時結構，節奏同總時長對得上。

## 用途
俾 AI 助手用嘅 Skill（`SKILL.md`）：助手先同你定平台、片長同故事弧，再拆逐場計時表，檢查開頭鈎子同節奏。

## 適用場景
- 短片／Reels／Shorts 由主題開始策劃。
- 旅遊、生活、紀錄短片要逐場結構。
- 得鬆散想法，想先揀方向先寫腳本。

## 點裝
1. 將 `SKILL.md`（同 `skill.yaml`）複製到你助手嘅 custom-skills 目錄下新資料夾，例如 `custom-skills/video_plan/`。
2. 重新載入助手，確認技能清單搵到。
3. 唔需要額外 API Key；涉及第三方服務會先問你。

> 唔同平台技能目錄位置可能唔同，請跟平台文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「我想拍一條 60 秒直式短片介紹屋企附近茶餐廳，幫我拆場。」
- "Plan a 90-second travel short: story arc first, then timed scenes that add up."

## 限制同安全邊界
- 地點、價錢、開放時間等資料待核實先寫入，唔估數。
- 素材授權未明唔當已有；公開發布逐次批准。
- 計劃係藍圖，實拍效果要現場調整。

## 授權
MIT，見 [LICENSE](LICENSE)。本地原創版：只借鑑 agentara/skills「短片策劃」用途概念致謝，內容自行撰寫，唔複製原文。

---

## English

Plan short-form video by duration, story arc and visual style, then split it into timed scenes that actually add up.

**Install:** copy `SKILL.md` (and `skill.yaml`) into a new folder under your assistant's custom-skills directory, then reload. No extra API key required.

**Use:** "Plan a 90-second travel short: story arc first, then timed scenes that add up."

**Limits:** facts such as prices and opening hours are marked unverified until checked; publishing needs approval each time.

**License:** MIT. Original writing; concept source (agentara/skills) credited in `SKILL.md`, no copied text.
