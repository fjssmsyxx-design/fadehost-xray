# FadeHost 部署配方（未实测）

## 平台（2026-12-03 09:59–10:01 只讀檢查，Environment 1）

- FadeHost（fadehost.com）。首個應用免費永久，256 MB 記憶體，0.25 vCPU，3 GB 磁碟，每日 1 GB 流量（進出合計），超限暫停至 00:00 UTC 後自動恢復。免卡，無每日續用點擊。
- 註冊：Name、Email、Password、Confirm password、Terms 勾選，可選 Discord／Google／GitHub 登入；免費方案文件要求已驗證的信箱。一人一免費帳號。
- 地區：付費可選法國／蒙特婁／俄勒岡／新加坡；免費方案無區域選擇權，平台自選，不可移動，新加坡不保證。無日本／東京。
- **條款（用戶 2026-12-03 10:03 決定照艦隊做法部署，紙面禁令僅供參考、遇執法即收手）**：Terms §5 禁免費方案代理/VPN 出口節點與網址上的代理/隧道；文件稱 "Proxies and tunnels are not allowed on app hosting at all."；"A web address must not do any of these: Serve a proxy, a tunnel or a VPN." **若平台執法（停用部署/帳號），立即收手，不換號繞行。**
- **結構性阻擋（部署時先核實）**：免費出站防火牆為固定允許清單且不可更改（面板 Firewall 頁可見），若清單不含 GitHub，建置期下載即失敗；休眠說法矛盾（主頁稱 always on、定價表與 FAQ 稱免費網址閒置休眠）；WebSocket 全文未提及。

## 部署形態

- GitHub 部署（push 即部署；公開或私人倉庫）；支援 Dockerfile 與預建映像；有部署歷史與回滾。
- **連接埠：$PORT，預設 8080**，須綁 0.0.0.0。
- 免費 HTTPS 子網域：https://<name>.fadehost.app；自訂網域僅付費方案。
- 即時日誌：Live logs、終端機、crash doctor、排程指令。
- 前置層：server.js 監聽 0.0.0.0:$PORT（預設 8080），`/` 與 `/health` 回 200，WSPATH 的 WS Upgrade 透傳給本機 xray（內部 10000）。
- xray 在**建置期**由 download-xray.js 從本掃輪的 GitHub Release 資產下載（裸二進位，>30 MB 驗大小，chmod 755）；server.js 啟動時若本地已有則跳過下載（備援）。
- 環境變數 UUID / WSPATH 在控制台設定。憑據只存本地 600 權限檔案，絕不寫進對話或檔案。
- 檔案：README + server.js + config.json.template + package.json + download-xray.js + .gitignore（local.env、xray、config.json、node_modules 排除）。

## 須實測的三點

1. 平台前置是否透傳 WebSocket Upgrade（文件全文未提 WebSocket）。
2. 建置期/啟動期能否從 GitHub Release 下載二進位檔（先看面板 Firewall 頁的允許清單）。
3. 免費網址閒置休眠時，WebSocket 長連線能否維持。

三點任一失敗即停在該步、回报考點，不硬繞。驗收：generate_204 ×3 + 出口 IP 三庫核對 + 5 MB 下載；手機實測終判。

## 交付時須說明

- 每日 1 GB 流量（進出合計），超限暫停至 00:00 UTC。
- 免費網址可能閒置休眠，長連線不保證常駐。

## 檔案

- `server.js` — 前置層（$PORT，預設 8080）
- `config.json.template` — Xray VLESS+WS 配置模板（內部 10000）
- `package.json` — build: download-xray.js；start: server.js
- `download-xray.js` — 建置期下載 xray（Eurobase Release 資產）
- `.gitignore` — 排除 local.env、xray、config.json、node_modules
