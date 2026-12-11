公開手順
1. Googleスプレッドシートを新規作成し、拡張機能→Apps Scriptを開く。Code.gsの内容を貼り付け、setupを実行して権限を許可する。
2. デプロイ→新しいデプロイ→ウェブアプリ。実行ユーザーは自分、アクセスできるユーザーは全員（匿名アクセス可能な設定）。発行された /exec URL をコピーする。
3. index.html の PASTE_APPS_SCRIPT_URL_HERE をそのURLに置換する。
4. GitHubでリポジトリを作成し、index.htmlのみアップロード。Settings→Pages→Deploy from a branch→main / root を選択する。
5. 公開URLをスマートフォンとPCで試し、24試行・シートへの保存・CSV出力を確認してから配布する。テストデータは本番データと区別する。
6. Apps Scriptで exportCSV を実行すると、Google DriveにUTF-8 BOM付きの trials.csv と participants.csv が作成される。参加者用トークンはCSVから除外される。
注意：Google Workspaceの管理設定によって匿名公開ができない場合がある。シートは非公開のままにする。公開APIは第三者からの不正な参加登録を完全には防げない。ブラウザを閉じた場合、未送信データは同じブラウザで次回開始時に再送されるが、実験途中からの再開は非対応。実際のGoogle環境での接続テストは未実施。加速バーは進捗率p²、文章は3等分で切替、練習は5秒の円とした。タブ非表示を検知した試行はvalid=false。端末差は分析時に考慮する。
