# vps-status-page

[English](README.md) | [简体中文](README_zh.md) | [繁體中文](README_zh-TW.md) | 日本語 | [한국어](README_ko.md)

極めてシンプルな複数台 VPS ステータスページ：静的 Web ページ 1 枚 + 1 分ごとに走る収集スクリプトで、所有サーバー全部のオンライン状態、CPU 負荷、メモリ、ディスク、当月のトラフィック、主要サービスの死活が一目で分かります。リモート電源オン/オフ/再起動ボタンも任意で有効化できます。

> 本リポジトリは個人用プロジェクトを汎用テンプレートとして公開したものです：サンプル IP はすべてドキュメント用の予約範囲（203.0.113.0/24）で、設定・鍵・トークンは利用者自身が記入します。リポジトリ内に実在の情報は含まれていません。

## 見た目と機能

- カードレイアウト（デスクトップ 4 列、モバイル 2 列）、ダークテーマ、PWA でスマホのホーム画面に追加可能
- マシンごとに 1 枚のカード：状態ドット（オンライン/接続不可）、IP と地域、用途、CPU 負荷、メモリとディスクのバー（70% で黄色、90% で赤）、当月トラフィックと上限のバー、稼働時間
- 任意の TCP サービス死活確認（そのポートがリッスンしているか）、結果はカード上に直接表示
- ページは 60 秒ごとに自動更新、フォアグラウンドに戻ったときも即時更新
- 任意の制御ボタン：指定マシンに電源オン/オフ/再起動を描画し、ローカルの小さい API 経由で事前に設定したコマンドを実行

## 構成

```
.
├── config.example.json     # 設定例：config.json にコピーして自分のサーバーを記入
├── collector/
│   └── check_status.py     # 収集スクリプト：ローカルは直接読み、リモートは SSH 1 本で全指標を取得し status.json を書く
├── web/
│   ├── index.html          # 単一ファイルのステータスページ（スタイルとスクリプト全部インライン、置けば使える）
│   ├── manifest.json       # PWA マニフェスト（アイコン icon-192/512.png は同ディレクトリに各自配置、任意）
│   └── status.example.json # status.json のサンプル、そのままページの描画結果をプレビューできる
├── control/
│   └── control_api.py      # 任意：リモート制御 API（デフォルト無効、トークンは環境変数から読む）
└── deploy/
    ├── nginx-status.conf.example       # nginx サイト例（Basic 認証 + 制御 API のリバースプロキシ）
    ├── crontab.example                 # 毎分収集の cron 例
    └── server-control.service.example  # 制御 API の systemd ユニット例
```

データの流れ：`cron 毎分 → check_status.py → status.json → nginx 静的配信 → ブラウザが fetch して描画`。全コンポーネントが Python 3 標準ライブラリ + システム標準コマンド（free/df/vnstat）のみで、サードパーティ依存はありません。

## クイックスタート

1. **設定を用意**

   ```bash
   cp config.example.json config.json   # .gitignore で除外済み、実値を書いて大丈夫
   ```

   下記「設定の説明」に従って `servers` を自分のマシンに書き換え、`output_path` をサイトのルートに向けます。

2. **ページを配置**：`web/` のファイルをサイトのルート（例：`/var/www/status/`）に置きます。`index.html` と収集で生成される `status.json` が同ディレクトリにあれば OK です。

3. **収集 cron を登録**（`deploy/crontab.example` 参照）：

   ```
   * * * * * VPS_STATUS_CONFIG=/opt/vps-status/config.json /usr/bin/python3 /opt/vps-status/collector/check_status.py >> /var/log/vps-status.log 2>&1
   ```

   リモートマシンは SSH 鍵ログイン：収集を実行するユーザーが config で参照する秘密鍵を持ち、各マシンへ一度手動で接続してフィンガープリントを known_hosts に入れておく必要があります。

4. **（任意）nginx を立てる**：`deploy/nginx-status.conf.example` を参考に、パスワードファイルを生成（`sudo htpasswd -c /etc/nginx/.status_htpasswd ユーザー名`）してサイトを有効化します。純粋に内部ネットワーク用なら、どんな静的ファイルサーバーでも構いません。

5. **（任意）制御ボタンを有効化**：
   - `openssl rand -hex 24` でトークンを生成；
   - config.json で `control.enabled` を true にし、`control.commands` にサーバー id ごとに各アクションのシェルコマンドを設定（公開してよいものだけ。例：ローカルマシンは reboot のみ）；
   - `deploy/server-control.service.example` を使い systemd で `control/control_api.py` を起動、トークンは環境変数 `STATUS_CONTROL_TOKEN` で注入；
   - `web/index.html` 冒頭の `PAGE_CONFIG` で `controlEnabled` を開き、同じトークンを記入。さらに config でサーバーに `control_actions`（例：`["reboot"]`）を加えると、ボタンが表示されます。
   - ⚠️ トークンは静的ページ内に書かれるため半ば公開状態です。サイトには必ず Basic 認証を掛け、制御 API は 127.0.0.1 のみリッスンし、公網へ直接さらさないでください。

## 設定の説明（config.json）

| フィールド | 説明 |
|---|---|
| `output_path` | status.json の出力パス（サイトのルート配下） |
| `display_timezone_offset_hours` | 任意。「更新日時」をこのタイムゾーンオフセットで表示（例：8）。未設定なら収集マシンのローカル時刻 |
| `servers[].id` | マシンの一意な識別子。ページも制御 API もこれを使う |
| `servers[].name` / `location` / `role` | カードに表示する名前、地域、用途 |
| `servers[].host` | IP またはドメイン |
| `servers[].local` | true なら収集スクリプトがそのマシン上で動いており、SSH を使わず直接指標を読む |
| `servers[].ssh` | リモートマシンの `{user, key, port}`。key は秘密鍵のパス |
| `servers[].traffic_quota_gb` | 当月トラフィック上限（GB、送信基準）。null なら未登録で使用量のみ表示 |
| `servers[].traffic_note` | トラフィックバーの下に出る小さい注記 |
| `servers[].checks` | TCP 死活確認リスト：`{type:"tcp", port:443, label:"HTTPS"}` |
| `servers[].state_cmd` | 任意：コマンド 1 つ。出力の 1 行目をクラウド業者の状態として使う（各社 CLI の照会コマンドなど）。未設定なら到達性で RUNNING/UNKNOWN を表示 |
| `servers[].control_actions` | 任意：ページに表示を許可する制御アクションの部分集合 `["start","stop","reset","reboot"]` |
| `control` | 任意の制御コンポーネント設定：`enabled`、`listen`、`port`、`token_env`、`commands`（サーバー id ごとにコマンドテンプレート、`{host}` `{id}` プレースホルダ対応） |

トラフィック統計は各マシンに `vnstat` が必要です。入っていないマシンではトラフィックバーが出ないだけで、他の指標には影響しません。

## セキュリティ

- `config.json`、秘密鍵、トークンはリポジトリにコミットしないでください（`.gitignore` に除外ルールが用意済み）。
- 収集用 SSH 秘密鍵は専用に生成し、監視対象マシンへのログインだけに許可することを推奨。さらに監視対象側の `authorized_keys` で `command=` や読み取り専用アカウントなどで権限を絞ることも検討してください（上級者向け、自己判断で）。
- リポジトリ内のサンプルトークン欄はすべて空、サンプルコマンドは `echo` のプレースホルダで、使用可能な実在の認証情報は一切含まれていません。

## 依存関係

- 収集マシン：Python 3.8+、OpenSSH クライアント；監視対象マシン：OpenSSH サーバー、procps（free/df）、トラフィック統計には任意で vnstat
- 配信：任意の静的ファイルサーバー；制御コンポーネントのリバースプロキシ例は nginx

## License

MIT。[LICENSE](LICENSE) を参照。
