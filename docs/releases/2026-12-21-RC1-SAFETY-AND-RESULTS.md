# MorningStar Skill Free Edition 0.1.0-rc.1｜暫停下載與研究更新

**2026-12-21（台灣） · 暫停分發 · 未核准穩定版**

> **安全公告**　即日起暫停提供 RC1 安裝包。請勿使用舊版驗證器的 `--install-root` 功能。這項決定取代 2026-12-02 候選決議中的下載安排，原決議與當時的研究紀錄保留供查考。

## RC1 安裝安全通知

請勿以 `--install-root` 執行 Free Edition 0.1.0-rc.1 內的 `tests/verify_package.py`。使用這個參數時，程式會先刪除指定根目錄下已存在的下列同名 Skill 目錄，再寫入套件。放在其中的自訂檔案也可能遺失。

- `.claude/skills/morningstar-skill-free`
- `.agents/skills/morningstar-skill-free`

僅下載或解壓縮 ZIP 不會執行上述程式。曾執行該安裝功能的使用者，請先保留現況，檢查上述兩個目錄與備份。請勿再次執行舊安裝功能來嘗試復原。

請一併停用指向這份舊安裝包的自動安裝或更新工作。若你仍持有舊副本，請勿從舊連結、快取或歷史版本重新安裝。以下雜湊僅供辨識。

受影響的 RC1 ZIP 的 SHA-256 為 `465184fae7b1102ef4700c33bfff04d8c16308fd598cb184d865fd4681ea83eb`。本通知僅涉及此版本。後續版本的下載與支援範圍以另行發布的公告為準。

## RC1 配對比較研究更新

RC1 的 Codex 配對研究（v2.1 補充稽核）已完成 120 份作答、240 筆 A/B 評分，以及 27 筆必要裁決。20 道題各執行三輪，每輪包含基準組與提供 Skill 的組別，形成 60 組同題同輪配對。A、B 評分與 C 裁決由隔離的 AI 工作階段執行，未採用獨立真人評審。

| 百分制指標 | 結果 |
|---|---:|
| 基準組平均 | 93.875 |
| 提供 Skill 組平均 | 95.250 |
| 提供 Skill 組減基準組的平均差 | +1.375 個百分點 |
| 配對差中位數 | 0 |
| 提供 Skill 組分數較高／相同／較低 | 22／14／24 |

## 2026-12-22 補充｜如何解讀 120 份作答

共嘗試 123 次，3 次失敗未納入計分。120 份成功作答各由 A、B 評分，27 筆必要裁決均已完成。主要比較包含全部 60 組。以下分組依事後觀察到的讀取紀錄劃分，未經隨機分派。

| 提供 Skill 組的讀取證據 | 配對數 | 平均配對差（百分點） |
|---|---:|---:|
| 作答前可確認取得全文 | 13 | +7.308 |
| 無法確認取得全文 | 47 | −0.266 |

確認全文回傳的 13 組（13/60，21.67%）集中於 5 題，全部來自後期執行環境。其餘 47 組有 8 次讀取遭拒、2 次只見檔名、37 次只有清單紀錄，無法據此斷定完全未使用 Skill。60 次均缺乏足以證實平台原生完整注入的紀錄。取得全文也無法證明模型遵循了全部指令。

MSB-020 的三輪合計占整體淨分差的 78.79%。排除這一題後，剩餘 57 組平均差為 +0.307 個百分點。此結果顯示整體平均對單題敏感。

### 證據限制

- **執行環境**　客戶端版本與核准設定在研究期間改變，紀錄也顯示 Web 和 MCP 工具活動。無法確認模型快照、所有生成參數及上下文隔離條件全程一致。
- **評分追溯**　評審 A 的 120 筆評分中，110 筆缺少對應批次日誌列，評分資料仍在。1,589 條非空引文的位置已核對，26 條空引文中仍有 2 條 PARTIAL 缺乏足夠的文字依據。
- **重現範圍**　成功執行紀錄有 86 行出現重複的 id 鍵。Linux 初次逐位元核對因換行差異失敗，統一換行後分析器輸出與封存值相符。未取得外部可驗證簽章或可信時間戳。

**封存資料完整性核對與統計重算均通過（PASS）。原始協議符合性仍待核實（NOT VERIFIED）。RC1 的獨立因果效果尚未確立（NOT ESTABLISHED）。結果只描述本次 RC1 研究，不能推論新版表現或平台認證。**

本批研究與先前公開的早期評估、單頁分析及 Claude 補充樣本分開列示。先前公開紀錄中的 MSB-007 分歧與 Gemini B 分數對帳按各自證據追蹤，本批 27 筆裁決不代替舊案的處理結果。

本頁只發布彙總結果。個別作答、評分對照與工作階段紀錄不隨本公告提供。

## English summary

**Distribution of Free Edition 0.1.0-rc.1 is suspended.** Do not use the RC1 verifier's `--install-root` option. It deletes existing Skill directories at the two relative paths listed above before copying files. Local customizations can be lost. Downloading or extracting the ZIP alone does not run the verifier. If you used this option, preserve the current files and check your backups before any further installation.

The Codex comparison produced 120 answers, 240 AI ratings and 27 AI adjudications. Across 60 pairs, mean scores were 93.875 at baseline and 95.250 with the Skill available. The mean difference was +1.375 percentage points and the median difference was zero. Only 13 of 60 Skill-available runs have evidence of full text retrieval before answering. Native injection and protocol compliance remain unverified. These observations do not establish causality, independent human review, or performance of any subsequent release.

On 22 December 2026 we expanded the study limitations. Of 123 attempts, 120 succeeded. Full-text retrieval was observed in 13 pairs across five questions, all in the later environment. The post hoc mean differences were +7.308 points for those 13 pairs and −0.266 for the other 47. Excluding MSB-020 reduced the overall difference to +0.307 points. Client and approval settings changed, and Web and MCP activity was recorded. Reviewer A has 110 ratings without matching batch log entries. Two partial findings lack sufficient quotation support. The aggregate scores were reproduced, but the study does not establish an independent causal effect.
