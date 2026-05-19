# Axon · 5 週激進版開發計畫（AI 加速）

> v2 · 假設：Cursor + Claude Code 全程介入
> 範圍：W1 行情 + W2 現貨自家撮合 + W3 合約 + W4 充提多鏈 + OTC + 理財 + W5 跟單 + 灰度上線
> 前提：1 人全棧，每週 60h，週末 part-time（接受 5 週高強度）

> 同目錄 `Axon-5周开发计划.md` 是保守版（合約 / OTC / 理財 / 跟單砍掉、僅 USDT-TRC20）。
> 本版假設 AI 把 CRUD / 前端 / 文檔 / 測試代碼壓縮到 1/3 工時，把省下的時間花在難點：**撮合 / 風控 / 鏈上 / 對帳**。

---

## AI 加速假設（先說清楚）

| 任務類型                                  | AI 提速 | 你的時間佔比 | 備註                                       |
| ----------------------------------------- | ------- | ------------ | ------------------------------------------ |
| DDL → 模型 → CRUD handler → unit test      | **5×**  | 10%          | Claude Code 一輪寫完，你只 review          |
| 前端屏實作（基於已有設計稿 + CSS）         | **5×**  | 10%          | 36 屏已是 HTML，搬 React + 接 API 即可     |
| API 文檔 / OpenAPI / 註釋                   | **8×**  | 5%           | 完全交給 AI                                |
| 配置 / Docker / CI / Helm                  | **3×**  | 20%          | AI 寫八成，你調環境                        |
| **撮合引擎核心邏輯**                       | **1.3×**| 80%          | 對 / 錯只能你判，AI 只能輔助寫框架         |
| **強平 / 風控 / ADL**                       | **1.2×**| 85%          | 同上                                        |
| **對帳邏輯 / 資金安全**                     | **1×**  | 100%         | 不能授權給 AI 決策，必須你自己審            |
| 鏈上簽名 / 節點對接                         | **2×**  | 50%          | 庫好接，邊角案例你親自踩                    |
| **業務決策（保證金率公式、費率梯度）**       | **0×**  | 100%         | AI 無法替你決定                            |
| Telegram bot / admin 後台                  | **8×**  | 5%           | 純粹 AI 出活                                |

**結論**：5 週塞 4 個重模組可行，但你必須花 60–70% 時間在撮合 / 強平 / 對帳 / 鏈上。其他「樣板」全部 AI 速通。

---

## 砍掉的範圍

即使激進版也不做：

- ❌ 多語言（只繁中，i18n 框架留好）
- ❌ iOS / Android App（純 H5，PWA install 算贈品）
- ❌ 公司 KYC（個人 KYC 夠 MVP）
- ❌ 鏈上質押 DeFi（理財只做活期 + 定期）
- ❌ 法幣銀行轉帳通道（OTC 只接卡 + LINE Pay）
- ❌ 高級訂單類型（OCO / TWAP / 冰山）
- ❌ 跨保證金（合約只做逐倉 + 全倉，不做組合保證金）
- ❌ 真正高頻撮合（目標 ms 級即可，不追 μs）

---

## 全局時間表

```
W1  基建 + Auth + 行情 + WS         → 看到 K 線 + 註冊登入
W2  現貨 + 自家撮合 + 充提 TRC20    → 真實成交、真實到帳
W3  合約 + 強平 + 資金費 + ETH 充提  → 永續 BTC_PERP 跑通
W4  OTC + 理財 + 邀請 + ERC20 / BSC  → 法幣入金 + 多鏈
W5  跟單 + 打磨 + 監控 + 灰度上線    → 朋友試用
```

每週同時推進 **3 條軌道**（後端 / 前端 / 鏈上 or 第三方），AI 寫一條你 review 一條，並行最大化。

---

## W1 · 基建 + 帳戶 + 行情 + WS

### 目標
- 後端骨架可部署
- 註冊 / 登入 / KYC L1 + L2 / 2FA / API Key 全部
- 行情代理 + 元數據 + 自選
- WS 公開 + 私有通道框架
- 前端 13 屏聯調（01–13 + 15–17 + 36）
- 對帳腳本框架 + 監控 + CI

### 三條軌道並行

#### 軌道 A · 後端基建（Claude Code 主力）
**Day 1**
- monorepo + chi + sqlc + Goose + zap + Viper + Prometheus + OTEL
- Docker Compose：PG / Redis / Kafka / Pulsar（W3 才用到，先起著）/ MinIO
- GitHub Actions：build → ssh deploy to staging VPS
- AI 任務：給它倉庫骨架描述，讓它生 50% 的 boilerplate

**Day 2–3**
- M1 帳戶全套：DDL → handler → 中間件 → unit test → 整合測試
- argon2id / JWT / TOTP / HMAC 簽名
- 安全日誌中間件、限流（Redis Lua）、冪等中間件
- AI 任務：照 §M1 的端點表逐個寫，你只 review + 補風控細節

**Day 4**
- KYC L1 + L2：文件上傳走 MinIO（W5 切 S3），審核狀態機 PENDING/APPROVED/REJECTED
- API Key CRUD + IP 白名單 + 權限位
- 強驗證中間件（verification_token）

#### 軌道 B · 前端骨架
**Day 1**
- Vite + React 18 + TS + zustand + react-router + tanstack-query
- 把 `min/assets/system.css` 直接搬進來
- HTTP client + WS client 封裝（含 token refresh、重連、心跳）

**Day 2–4**
- 屏 12 登入、13 註冊、15 KYC、16 安全、17 我的、36 設定
- 屏 01 啟動、02 首頁殼（先空）、03 行情列表殼
- 全局狀態：user / preferences / favorites / unread

#### 軌道 C · 行情 + 元數據 + WS
**Day 5**
- `market-svc`：Binance Spot REST 代理 + Redis 緩存
- WS 訂閱 Binance（ticker / depth / kline）→ Kafka topic → WS gateway 扇出
- 增量盤口協議（snapshot + diff）
- 灌 20 個交易對的 `coin_meta` + `symbols`

**Day 6**
- `meta-syncer`：CoinGecko 抓取 + diff + 廣播
- `/v1/meta/manifest` + `/coins` + `/symbols` 全部 ETag
- 前端 manifest 對比 + 灰度 cohort 欄位

**Day 7**
- 前端屏 02 首頁、03 行情、04 總覽、05 K 線（lightweight-charts）、07 盤口
- WS 訂閱自動化（進屏訂閱、離屏退訂）
- 自選 CRUD

### W1 驗收
```
✓ 後端跑在 staging，CI 自動部署
✓ 註冊 → 郵箱驗證 → 登入 → 開 2FA → 拒新設備 → 通過郵箱驗證
✓ KYC L1 提交（無圖）+ L2 上傳 → 管理員後台 approve
✓ 首頁 / 行情 / K 線 / 盤口都實時跳動
✓ Grafana 看得到所有 service 的 QPS / latency / error rate
✓ 對帳框架腳本跑 0 結果（還沒交易）
```

---

## W2 · 現貨自家撮合 + USDT-TRC20 充提

> 本週是技術濃度最高的一週，AI 加速最少。撮合對 / 錯只能你判。

### 目標
- 自家撮合引擎 ms 級單機跑通
- 限價 / 市價 / IOC / FOK / POST_ONLY / STOP_LIMIT 都支持
- 餘額系統強一致 + 帳單流水
- USDT-TRC20 充值（鏈上監聽）+ 提現（人工審核 + 簽名上鏈）
- 前端現貨交易屏全部聯調

### Day 8–9 · 餘額系統 + 撮合預備
**軌道 A**
- DDL：`wallet_balances` / `bills` / `spot_orders` / `spot_trades`（從 §M3 / §M5 抄）
- 餘額服務：所有資產變動走 `BalanceMutator` 介面，內部 PG 事務 + 行鎖 + 寫 bills
- 對帳腳本：`SUM(bills) === balance.total`，每分鐘跑，異常 Telegram 告警
- AI 任務：寫餘額服務 + bills 表 + 對帳腳本骨架，你補事務隔離級別

**軌道 B**
- 前端屏 06 下單（限價 + 市價 + 高級 tab）
- 屏 08 委託列表（當前 / 歷史）
- 屏 14 資產
- 屏 33 帳單

### Day 10–11 · 撮合引擎核心
**自己主寫**
- `match-engine` 獨立 binary，記憶體訂單簿
- 訂單簿：兩個價格優先隊列（bids 降序、asks 升序）+ FIFO 時間優先
- 推薦實作：`*btree.BTree`（github.com/google/btree）按價排序，每個價位掛 list
- 從 Kafka `order.created` 消費，撮合產出 `trade.executed` + `order.updated`
- 啟動恢復：從 PG load 所有 NEW/PARTIAL 訂單 + Kafka offset 重放
- AI 任務：寫單元測試（價格優先、時間優先、市價打深度、IOC 殘量、POST_ONLY 拒絕等），所有 case 都跑

> **重要**：撮合用 fixed-point decimal，全程 `*big.Int` 或 `shopspring/decimal`，**絕對禁止 float64**

### Day 12 · 撮合結算 + WS 推送
- `trade-svc` 消費 `trade.executed`：寫 `spot_trades` + 改 `spot_orders` + 結算雙方 + 扣費 + 寫 bills，整個 PG 事務
- 私有通道：`account.order` / `account.balance`
- 前端訂單實時跳動
- 100 機器人並發下單壓測，撮合無錯亂、對帳零差

### Day 13 · USDT-TRC20 充值
**軌道 C（鏈上）**
- HD 派生：`m/44'/195'/0'/0/{user_id_hash}`，master seed 加密存 env（W5 切 KMS）
- `chain-watcher-tron`：訂閱 Nile testnet → 主網（Tron 用 trongrid 付費節點，備 GetBlock）
- 監聽 USDT TRC20 Transfer event：addr 命中 `deposit_addresses` → 寫 `deposits` PENDING
- 19 個區塊確認 → CREDITED，發 Kafka → trade-svc 入帳
- WS `deposit.received`
- 前端屏 18 充值頁

### Day 14 · USDT-TRC20 提現
- 地址簿：加地址必須郵箱驗證白名單，新地址 24h 冷卻
- 提現申請：2FA + 郵箱 + verification_token，凍結餘額 + 寫 withdrawals PENDING
- 大額 > 1000 USDT → REVIEW
- Admin 後台：5 個 endpoint + 一個簡單 React 頁，AI 寫
- `chain-signer-tron`：消費 approved → 構造 + 簽名 + 廣播 → 鏈上確認回填
- 失敗退款（解凍 + bills 反向）
- 前端屏 19 提現

### W2 驗收
```
✓ 機器人 100 並發下單 1 小時，撮合無錯亂、對帳零差
✓ 真實從 TronLink 打 100 USDT 進來，WS 收到通知，餘額更新
✓ 提現 50 USDT 到外部地址，2FA + 郵箱驗證 → admin approve → 上鏈
✓ 新地址提現被拒（24h 冷卻）
✓ 故意觸發各種錯誤路徑都對得上帳
```

---

## W3 · 合約永續 + 強平 + 資金費 + ETH 充提

> 第二高難度週。合約核心：標記價、強平監控、資金費結算、ADL 排序。

### 目標
- BTC_PERP 永續合約跑通（USDT-M）
- 全倉 + 逐倉 + 1~125× 槓桿
- 標記價 + 指數價 + 強平
- 資金費每 8h 結算
- ADL 排序 + 通知
- ETH 充提（ERC20 USDT）

### Day 15 · 合約資料層 + 訂單
**軌道 A**
- DDL：`futures_orders` / `futures_positions` / `funding_history` / `liquidation_log`
- `POST /v1/futures/order`：校驗槓桿 + 模式 + 凍結保證金 + Kafka order.created
- 改槓桿 / 改模式 / 加保證金 endpoint
- AI 任務：寫 CRUD + DDL + 校驗，你補保證金公式

### Day 16 · 撮合 + 持倉
- 合約訂單復用 `match-engine`（symbol 不同，邏輯一致）
- 成交後更新 `futures_positions`（pos += size、entry_price 加權平均）
- 反向成交：先平倉再開倉（兩條 PnL bills）
- 全倉 / 逐倉的保證金計算不同

### Day 17 · 標記價 + 指數價 + 強平
**自己主寫**
- `index-calc`：每秒從 Binance / OKX / Bybit 拉現貨 mid → 加權中位數 → 寫 Redis `idx:{symbol}`
- `mark-calc`：mark = index + funding_basis（小週期內滑動平均）
- `risk-engine`：每 100ms 掃所有持倉，計算 margin_ratio：
  - `margin_ratio = position_margin / (position_value × MMR)`，MMR 依倉位大小階梯
  - < 100% → 強平觸發
- 強平流程：以 `bankruptcy_price` 平倉 + 寫 `liquidation_log` + WS 通知
- 110% 預警：WS `liquidation.warning`，前端彈追加保證金 modal

### Day 18 · 資金費 + ADL
- 資金費結算：cron 每 8h（00:00 / 08:00 / 16:00 UTC），按 `rate = clamp(premium_avg, ±0.75%)` 計
  - `payment = position_size × mark_price × rate`，多倉付空倉收
  - 寫 `funding_history` + bills
- ADL 排序：每分鐘按 PnL% 排序，前 5% → adl_rank=5
- 觸發 ADL：強平失敗（bankruptcy_price 觸到）→ 找對手方 ADL，按 rank 順序減倉
- WS `liquidation.executed`

### Day 19 · 前端合約屏全部
- 屏 09 永續列表、10 合約下單、11 持倉、27 全/逐、28 ADL、29 資金費、30 槓桿、31 加保證金
- AI 任務：照設計稿寫，接 API
- 強平警告 modal：WS 收到後立即彈

### Day 20 · ETH / BSC 充提
**軌道 C**
- 共用 `chain-watcher` 框架，eth 版用 ethers / go-ethereum
- USDT-ERC20 / USDT-BEP20 Transfer event 監聽
- HD：`m/44'/60'/0'/0/{idx}`（ETH + BSC 共用，addr 相同）
- 提現簽名：local 簽（W5 切 KMS）
- 確認塊數：ETH 12 個、BSC 15 個
- 前端：提現選網路（TRC20 / ERC20 / BEP20）

### Day 21 · 對帳 + 壓測
- 對帳擴展到合約：persons + bills + positions 三方對得上
- 1000 機器人合約下單 + 標記價隨機波動 + 觸發 50 個強平：全部處理正確
- 監控告警：強平延遲、資金費結算延遲

### W3 驗收
```
✓ BTC_PERP 開 20× 多單，標記價跌到強平價，自動強平且帳目正確
✓ 8 小時資金費結算，所有持倉的 funding_history + bills 都有
✓ ETH 充提 USDT-ERC20 + USDT-BEP20 全鏈路成功
✓ 強平壓測 50 並發，無撮合 / 帳目錯
✓ ADL 觸發後正確扣對手方
```

---

## W4 · OTC + 理財 + 邀請

### 目標
- 法幣 OTC：信用卡（TapPay）+ LINE Pay
- 理財：活期階梯 APY + 定期鎖倉
- 邀請返佣兩級
- 消息中心 + 公告
- 客服工單

### Day 22 · 法幣 OTC（TapPay）
**軌道 A**
- DDL：`otc_orders`
- TapPay SDK：信用卡 token → Pay by Prime → webhook
- LINE Pay：Request API → Confirm → webhook
- `POST /v1/otc/quote`：rate 從 Binance ticker + slippage_bps，10s 有效（Redis SETEX）
- 支付成功 webhook → 入帳 USDT
- 前端屏 34 一鍵買幣
- AI 任務：寫 webhook handler + retry 邏輯 + 對接 SDK

### Day 23 · 理財活期
- DDL：`earn_products` / `earn_subscriptions`
- 灌 5 個產品（USDT / BTC / ETH / SOL 活期，USDT 定期 30/60/90）
- 申購 endpoint：轉帳 spot → earn 帳戶（內部 `transfers`）
- 階梯 APY 計算：每日 00:00 UTC cron，按用戶當前 earn 餘額分段計息，寫 bills.EARN_INTEREST
- 贖回：earn → spot 即時

### Day 24 · 理財定期
- 鎖期：subscriptions.matures_at
- 到期：cron 每小時掃，到期則本金 + 利息回 spot + WS earn.maturity
- 提前贖回：罰息（這版可選，先不做）
- 前端屏 35 理財總覽

### Day 25 · 邀請返佣
- DDL：`referrals` / `referral_commission`
- 註冊時傳 `invite_code` 建立關係，自動算 L2（上級的上級）
- 返佣 cron 每小時：掃過去 1h 的 spot_trades / futures_orders.fees，按比例（L1 40% / L2 10%）寫 commission
- 入帳：cron 每天 00:00 把 commission 結算進 wallet
- 前端屏 21 邀請

### Day 26 · 消息中心 + 公告
- DDL：`inbox` / `announcements` / `push_devices`
- WS 私有 `account.notify` 全部接通（之前各模組都已產生通知，本日統一渲染）
- 公告 admin CRUD（AI 寫）
- 前端屏 22 消息中心

### Day 27 · 客服工單 + admin 收尾
- DDL：`support_sessions` / `support_messages`
- 工單 endpoint + admin 後台對話頁
- 智能客服占位：先給靜態 FAQ + 「轉人工」按鈕
- Admin 後台補齊：用戶查詢、KYC 審核、提現審核、公告發佈、commission 查看

### Day 28 · 對帳 + 異常處理
- 對帳擴展到 OTC + earn + commission
- 全鏈路異常測試：支付失敗、回調丟失、定期到期失敗、commission 重複入帳
- 冪等性回歸：所有寫操作的 idempotency-key

### W4 驗收
```
✓ 用真實信用卡買 500 TWD BTC 成功，USDT 入帳
✓ USDT 申購活期，次日 00:00 收到利息
✓ 用邀請碼註冊一個朋友，他下單後我收到返佣
✓ 公告發佈，前端 WS 立即收到，紅點 +1
✓ 對帳全項零誤差
```

---

## W5 · 跟單 + 監控 + 灰度上線

### 目標
- 跟單社交完整鏈路
- 私鑰移到 KMS / Vault
- 監控告警閉環
- H5 版本控制 + 灰度
- 10–30 個朋友灰度試用 1 週

### Day 29 · 跟單後端
- DDL：`copy_relations` / `copy_orders`
- 申請成為交易員（KYC L2 + 自有合約倉位 > $1000 + 30 天勝率 > 50%）
- 跟單關係：principal / profit_share / max_loss / leverage_cap / symbols_filter
- `copy-engine`：消費 `axon/copy/trader_action` topic（交易員下單時觸發），按各跟隨者設定生成 copy_order
- 跟單訂單 source=COPY，走正常撮合鏈路
- 平倉分潤：盈利 × profit_share → 寫 copy_profit bills

### Day 30 · 跟單前端 + 排行
- 排行榜：按 ROI 7d / 30d / 90d 排序，從 `pnl_daily` 聚合
- 交易員主頁：收益曲線（pnl_daily）+ 當前持倉（futures_positions）+ 歷史（脫敏）+ 跟隨者數
- 前端屏 24 跟單列表、屏 25 交易員主頁
- 跟單設置 modal

### Day 31 · 安全加固 + 私鑰
- 所有 master seed 移到 AWS KMS（或 HashiCorp Vault self-hosted）
- 簽名服務只能拿到簽好的 tx，不接觸私鑰
- API Key 強制 IP 白名單
- 密碼策略升級：12 位 + 強度檢查
- 登入失敗 5 次鎖 30 分鐘
- 敏感欄位 AES-GCM（KYC 證件號、API secret 二次加密）
- CSP / HSTS / X-Frame-Options 全部

### Day 32 · 監控告警閉環
- Sentry 前後端
- Grafana alert 全部接 Telegram：
  - 5xx > 10/min
  - 撮合延遲 p99 > 100ms
  - 強平延遲 > 500ms
  - 對帳異常
  - 鏈上節點掉線
  - 提現審核佇列堆積 > 10 筆
- 業務 metric：DAU / 下單量 / 成交量 / 充提量
- 日報：每天早上 9 點 Telegram 推送昨日數據

### Day 33 · H5 版本控制 + CDN
- Cloudflare：HTML no-cache / 靜態 immutable
- Service Worker：跑了再說，可選
- `manifest.json`：force_update + cohort 灰度
- 圖標 / 公告圖走 CDN，URL 帶 hash
- WS `meta.coin_updated` + `version.force_update`

### Day 34 · 全鏈路測試 + 文檔
- 用兩個帳號跑完整流程 ×3 輪：
  - 註冊 → KYC → OTC 買幣 → 現貨 → 合約 → 理財 → 邀請 → 跟單 → 提現
- 故意觸發所有錯誤路徑
- 用戶手冊（Notion）：充提教學、安全建議、合約風險、跟單風險
- 用戶協議 / 風險揭露頁面（律師朋友幫看，或直接抄某交易所改）

### Day 35 · 灰度上線
- **上線 checklist**：
  - [ ] 所有 P0 修完，P1 ≤ 3 個
  - [ ] PG 主備 + 每小時備份到 S3
  - [ ] 對帳腳本 24h 跑零誤差
  - [ ] 監控全綠
  - [ ] master seed 已在 KMS
  - [ ] 限流配置正確
  - [ ] 域名 / SSL / CDN 都對
  - [ ] 用戶手冊已發
  - [ ] Telegram 群 + 客服群已建
  - [ ] 提現審核值班（你 + 1 個朋友備援）
- 邀請 10–30 個朋友，每人限充值 1000 USDT
- 24h 緊盯，48h 後正常

### W5 驗收
```
✓ 10+ 用戶連用 7 天，至少 5 人完成全鏈路（充 → 現貨 → 合約 → 提現）
✓ 至少 1 個跟單成功觸發
✓ 至少 1 個合約強平成功，帳目零差
✓ 監控大盤 7 天無紅色告警
✓ 收到 ≥ 30 條反饋
✓ 沒丟錢、沒丟單
```

---

## 三條軌道並行原則

每天 8–10h 切成：

```
晨間 2h    自己主寫：撮合 / 風控 / 鏈上 / 對帳的核心邏輯（高專注）
午後 4h    Claude Code / Cursor 並行：CRUD / 前端 / 文檔 / 測試
傍晚 1h    review AI 產出 + 整合
晚間 2h    第二輪 AI / 修 bug / 寫整合測試
```

**關鍵：** 早上頭腦最清楚時做難的，AI 不能替你做的事；下午把 AI 當實習生帶。

---

## 風險矩陣

| 風險                                | 概率 | 影響 | 應對                                              |
| ----------------------------------- | ---- | ---- | ------------------------------------------------- |
| 自家撮合對帳出錯，丟錢              | 中   | 致命 | W2 對帳腳本必須上線就跑，異常立刻停服              |
| 強平算法 bug 導致過度強平 / 漏強平   | 中   | 高   | W3 必做 1000 機器人壓測，邊界 case 寫測試           |
| 私鑰洩漏                            | 低   | 致命 | W5 前必上 KMS，5 週內提現全部人工審核              |
| H5 緩存 bug 用戶看不到新版            | 高   | 中   | W1 就把 manifest + force_update 做進去             |
| Tron / Ethereum 節點延遲             | 中   | 中   | 用付費節點 + 備援，watcher 限速重試                 |
| TapPay / LINE Pay 沙箱坑              | 高   | 中   | W4 預留半天踩坑 buffer                              |
| 跟單複製延遲 → 跟隨者虧損              | 中   | 中   | copy-engine 用 key_shared 隊列保持低延遲，5s 內成交  |
| 自己燒掉                            | 高   | 致命 | 每週日強制休息，W3 結束時自評一次「能不能撐到 W5」  |

---

## 自評檢查點

每週日花 1h 做這 5 題，誠實回答：

1. 本週實際完成 vs 計畫，偏差幾天？
2. 我是不是在某個非核心問題上花了 > 1 天？
3. 接下來那週的「自己主寫」清單我有信心嗎？
4. 對帳腳本本週跑了沒？有沒有異常？
5. 我這週睡了幾天 < 6h？（< 3 天才繼續，否則砍範圍）

**砍範圍順序**（如果落後）：
1. 先砍跟單（W5）
2. 再砍理財定期（W4 保留活期）
3. 再砍 BSC（W3 保留 ETH + TRON）
4. 最後砍合約（W3 整週砍掉，跑到 W4 補）

撮合 / 對帳 / 強平 / 私鑰安全 **永遠不能砍**。

---

## 你需要先拍板的 5 個決策（W1 開始前）

1. **撮合用 btree 還是 skip list？** — btree 夠用，AI 已熟，建議 btree
2. **decimal 庫用 shopspring/decimal 還是 big.Rat？** — shopspring 順手，建議
3. **Master seed 用哪個 KMS？** — AWS KMS 最省心，自建 Vault 控制力強。建議 AWS KMS
4. **撮合 binary 跟 trade-svc 通信用 Kafka 還是 NATS？** — Kafka，因為已起來
5. **前端用 tanstack-query 還是 swr？** — tanstack-query，重型 cache 控制好

決策後寫進 `specs/decisions.md`，後面別反覆。

---

## 5 週後的下一個 5 週

| 優先 | 項目                          |
| ---- | ----------------------------- |
| P0   | 性能：撮合上 μs 級              |
| P0   | iOS App（React Native）        |
| P0   | 跨保證金 / 組合保證金          |
| P1   | 期權（複雜，3 週起）            |
| P1   | 法幣多通道（銀行轉帳、SEPA）    |
| P2   | DeFi 質押實接                  |
| P2   | Launchpad 新幣首發              |
| P3   | 機構帳戶 / 子帳戶               |

---

> 本激進版前提是 **AI 不掉鏈子 + 你不生病 + 沒有外部黑天鵝**。
> 任何一條不成立，立刻退回保守版砍模組。
> 不要硬撐，硬撐的代價是 W5 上線後修 bug 修一個月。
