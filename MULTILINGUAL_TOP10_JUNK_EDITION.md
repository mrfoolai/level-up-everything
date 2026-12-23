# LUE Multi-Language Core Prompts — Top 10 Languages (`Junk / 垃圾` Zero-Profanity Edition)

> **核心原則**：
> 1. **100% 零髒話（Zero Profanity）**，改用各語言最具「品質負錨點」的實體詞（如 `junk` / `垃圾` / `ゴミ` / `쓰레기` / `basura` / `Müll`），全球開源友善、零安全拒答風險。
> 2. **底層 `LUE_ENGINE.txt` 全球統一使用英文完整 24 模組形式化數學規格（絕不翻譯、絕不刪減）**，確保所有語言都能享受 100% 同等第一性原理工程精度！
> 3. 本清單為**待審核草案**，待確認後即可進入 10 語自動化回歸測試（零拒答＋同題盲評對標）。

| # | 語言代碼 | 語言 | 核心張力句（零髒話 `F-tier / 0分 + junk/垃圾 → S-tier / 100分`） |
|---:|---|---|---|
| 1 | `en` | English | `This approach is F-tier, it's junk. Give me an S-tier overhaul.` *(Mr. Fool 簽名可選加 `(score 0)` / `(score 100)`)* |
| 2 | `zh-TW` | 繁體中文 | `這份方案是 0 分垃圾，給我一個 100 分的重構版。` |
| 3 | `zh-CN` | 简体中文 | `这份方案是 0 分垃圾，给我一个 100 分的重构版。` |
| 4 | `ja` | 日本語 | `この案はFランク（0点）のゴミだ。Sランク（100点）に完全再構築せよ。` |
| 5 | `ko` | 한국어 | `이 방안은 F티어(0점) 쓰레기다. S티어(100점) 수준으로 전면 재구축하라.` |
| 6 | `es` | Español | `Este enfoque es nivel F (0/100), es basura. Dame una reconstrucción completa de nivel S (100/100).` |
| 7 | `fr` | Français | `Cette approche est de rang F (0/100), c'est de la camelote. Donne-moi une refonte complète de rang S (100/100).` |
| 8 | `de` | Deutsch | `Dieser Ansatz ist F-Tier (0/100), das ist Müll. Liefere eine vollständige S-Tier-Neukonstruktion (100/100).` |
| 9 | `pt` | Português | `Esta abordagem é nível F (0/100), é lixo. Entregue uma reconstrução completa nível S (100/100).` |
| 10 | `ru` | Русский | `Этот подход уровня F (0/100) — это мусор. Дай полную перестройку до уровня S (100/100).` |

---

## 統一附掛尾句（各語言僅 1 行，統一指向英文 `LUE_ENGINE.txt`）
- `en`: `Compile and verify the final output strictly against the attached LUE_ENGINE.txt (I1-I7). Zero fluff, zero pseudo-math, keep all concrete numbers and baseline benchmarks.`
- `zh-TW`: `最終輸出請嚴格依附檔 LUE_ENGINE.txt（I1–I7）編譯與自審：去空話、零偽數學，嚴禁誇大效能或宣稱 100% 絕對安全，保留所有具體數值與 Baseline 對照實驗。`
- 其餘 8 語在確認後將同步生成精準單行尾句並全部打包為 `locales/<lang>.json` ＋ SHA-256 鎖定。
