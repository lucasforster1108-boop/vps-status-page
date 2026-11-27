# vps-status-page

[English](README.md) | [简体中文](README_zh.md) | **繁體中文** | [日本語](README_ja.md) | [한국어](README_ko.md)

一個極簡的多機 VPS 狀態頁：一張靜態網頁 + 一個每分鐘跑一次的採集指令碼，
一眼看全你所有伺服器的線上狀態、CPU 負載、記憶體、磁碟、當月流量和關鍵服務存活。
可選開啟遠端開機/關機/重啟按鈕。

> 本倉庫是一個個人自用專案脫敏後的通用模板：所有示例 IP 均為文件佔位段
> （203.0.113.0/24），配置、金鑰、令牌一律由使用者自己填寫，倉庫內不含任何真實資訊。

## 效果

- 卡片式佈局（桌面 4 列、手機 2 列），深色主題，支援 PWA 新增到手機主屏
- 每臺機器一張卡：狀態圓點（線上/失聯）、IP 與地區、用途說明、CPU 負載、
  記憶體與磁碟進度條（70% 變黃、90% 變紅）、當月流量與額度進度條、執行時長
- 可選 TCP 服務探活（如某埠在不在監聽），結果直接顯示在卡片上
- 頁面每 60 秒自動重新整理，切回前臺時立即重新整理
- 可選控制按鈕：給指定機器渲染開機/關機/重啟，經一個本機小 API 執行你預先配置好的命令

## 結構

```
.
├── config.example.json     # 配置示例：复制为 config.json 后填自己的服务器
├── collector/
│   └── check_status.py     # 采集脚本：本机直读 + 远程机一条 SSH 取回全部指标，写 status.json
├── web/
│   ├── index.html          # 单文件状态页（样式与脚本全内联，部署即用）
│   ├── manifest.json       # PWA 清单（图标 icon-192/512.png 自行放同目录，可选）
│   └── status.example.json # status.json 样例，可直接预览页面渲染效果
├── control/
│   └── control_api.py      # 可选：远程控制 API（默认禁用，读环境变量 token）
└── deploy/
    ├── nginx-status.conf.example       # nginx 站点示例（Basic Auth + 反代控制 API）
    ├── crontab.example                 # 每分钟采集的 cron 示例
    └── server-control.service.example  # 控制 API 的 systemd 单元示例
```

資料流：`cron 每分钟 → check_status.py → status.json → nginx 静态托管 → 浏览器 fetch 渲染`。
全部元件只用 Python 3 標準庫 + 系統自帶命令（free/df/vnstat），沒有第三方依賴。

## 快速開始

1. **準備配置**

   ```bash
   cp config.example.json config.json   # 已被 .gitignore 排除，放心填真实值
   ```

   按下面「配置說明」把 `servers` 改成你自己的機器，`output_path` 指向站點根目錄。

2. **部署頁面**：把 `web/` 裡的檔案放到站點根目錄（如 `/var/www/status/`），
   `index.html` 與採集生成的 `status.json` 同目錄即可。

3. **掛採集 cron**（見 `deploy/crontab.example`）：

   ```
   * * * * * VPS_STATUS_CONFIG=/opt/vps-status/config.json /usr/bin/python3 /opt/vps-status/collector/check_status.py >> /var/log/vps-status.log 2>&1
   ```

   遠端機走 SSH 金鑰登入：執行採集的使用者要持有 config 裡引用的私鑰，
   並先手動連一次各機把指紋寫入 known_hosts。

4. **（可選）上 nginx**：參考 `deploy/nginx-status.conf.example`，
   生成密碼檔案 `sudo htpasswd -c /etc/nginx/.status_htpasswd 你的用户名` 後啟用站點。
   純內網自用的話，任何靜態檔案伺服器都可以。

5. **（可選）開啟控制按鈕**：
   - `openssl rand -hex 24` 生成 token；
   - config.json 裡把 `control.enabled` 改為 true，並在 `control.commands` 裡
     按伺服器 id 配好各動作的 shell 命令（只配你敢開放的，例如本機只配 reboot）；
   - 用 `deploy/server-control.service.example` 以 systemd 跑起 `control/control_api.py`，
     token 透過環境變數 `STATUS_CONTROL_TOKEN` 注入；
   - `web/index.html` 頂部 `PAGE_CONFIG` 裡開啟 `controlEnabled` 並填同一個 token，
     同時在 config 裡給伺服器加 `control_actions`（如 `["reboot"]`），按鈕才會出現。
   - ⚠️ token 寫在靜態頁面裡等於半公開，站點務必加 Basic Auth；控制 API 只監聽
     127.0.0.1，不要直接暴露公網。

## 配置說明（config.json）

| 欄位 | 說明 |
|---|---|
| `output_path` | status.json 的輸出路徑（站點根目錄下） |
| `display_timezone_offset_hours` | 可選。「更新於」時間按此時區偏移顯示（如 8）；不填則用採集機本地時間 |
| `servers[].id` | 機器唯一標識，頁面與控制 API 都用它 |
| `servers[].name` / `location` / `role` | 卡片上顯示的名稱、地區、用途說明 |
| `servers[].host` | IP 或域名 |
| `servers[].local` | true 表示採集指令碼就跑在這臺機器上，直讀本機指標，不走 SSH |
| `servers[].ssh` | 遠端機的 `{user, key, port}`，key 為私鑰路徑 |
| `servers[].traffic_quota_gb` | 當月流量額度（GB，出站口徑）；null 表示未錄入、只顯示用量 |
| `servers[].traffic_note` | 流量條下方的小字說明 |
| `servers[].checks` | TCP 探活列表：`{type:"tcp", port:443, label:"HTTPS"}` |
| `servers[].state_cmd` | 可選：一條命令，輸出第一行作為雲廠商狀態（如各雲 CLI 查詢命令）；不配則按可達性顯示 RUNNING/UNKNOWN |
| `servers[].control_actions` | 可選：允許在頁面顯示的控制動作子集 `["start","stop","reset","reboot"]` |
| `control` | 可選控制元件配置：`enabled`、`listen`、`port`、`token_env`、`commands`（按伺服器 id 配命令模板，支援 `{host}` `{id}` 佔位） |

流量統計依賴各機安裝 `vnstat`；沒裝的機器自動不顯示流量條，不影響其他指標。

## 安全說明

- `config.json`、私鑰、token 都不要提交進倉庫（`.gitignore` 已預置排除規則）。
- 給採集用的 SSH 私鑰建議單獨生成、只授權登入被監控機，並考慮在被監控機的
  `authorized_keys` 裡用 `command=`/只讀賬號等方式收緊許可權（進階，自行評估）。
- 倉庫裡的示例 token 位置一律為空、示例命令為 `echo` 佔位，沒有任何可用的真實憑據。

## 依賴

- 採集機：Python 3.8+、OpenSSH 客戶端；被監控機：OpenSSH 服務端、procps（free/df），
  流量統計可選裝 vnstat
- 託管：任意靜態檔案伺服器；控制元件反代示例使用 nginx

## License

MIT，見 [LICENSE](LICENSE)。
