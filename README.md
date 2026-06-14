# 動画圧縮ツール（指定サイズのMP4に圧縮）

ブラウザだけで動作する動画圧縮アプリです。動画ファイルをアップロード（実際には端末内で処理するだけで、どこにも送信されません）し、目標サイズ（デフォルト3MB）を指定すると、動画の長さから必要なビットレートを自動計算し、[ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) を使ってブラウザ内で `.mp4` に再エンコードします。

サーバー側の処理は一切なく、`index.html` 1ファイルだけで完結する静的サイトです。

## 仕組み

1. 選んだ動画の長さ（秒）を取得
2. `目標サイズ(MB) × 8 × 1024 × 1024 × 0.96 ÷ 動画の長さ` でビット数全体を計算
3. 音声ビットレート（16〜128kbps、全体に応じて自動選択）を引いた残りを映像ビットレートにする
4. `ffmpeg -i input -c:v libx264 -b:v <映像kbps> -c:a aac -b:a <音声kbps> -movflags +faststart output.mp4` を実行
5. 結果のファイルをダウンロード

単一パスエンコードのため、出力サイズは目標値の近似値（多少前後する場合があります）です。

## ローカルで動かす

ブラウザの仕様上、`file://` で直接開くと `SharedArrayBuffer` 等の制約でエラーになる場合があります。簡易サーバーで確認してください。

```bash
cd video-compressor
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` を開きます。

## GitHub Pages で公開する手順

1. GitHubで新しいリポジトリを作成する（例: `video-compressor`）
2. このフォルダの中身（`index.html`, `README.md`）をリポジトリにアップロードする
   - GitHubのWeb UIから「Add file」→「Upload files」でドラッグ＆ドロップでもOK
   - またはコマンドラインの場合:
     ```bash
     git init
     git add .
     git commit -m "Add video compressor app"
     git branch -M main
     git remote add origin https://github.com/<ユーザー名>/<リポジトリ名>.git
     git push -u origin main
     ```
3. リポジトリの **Settings → Pages** を開く
4. 「Build and deployment」の「Source」を **Deploy from a branch** に設定
5. 「Branch」を `main` / フォルダを `/ (root)` にして **Save**
6. 数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` でアプリが公開されます

## トラブルシューティング

### 「エンコード中にエラーが発生しました」と表示される

ほとんどの場合、ffmpeg.wasmが内部で生成する **Worker** をCDN(別オリジン)から読み込もうとして、ブラウザに `SecurityError: Failed to construct 'Worker'` でブロックされることが原因です。本リポジトリの `index.html` では `classWorkerURL` をBlob URL化することで対策済みです。それでも発生する場合は以下を確認してください。

- ページを `file://` で直接開いていないか(`http://` または `https://` で開く必要があります。GitHub Pagesなら自動的にOKです)
- 広告ブロッカーや企業ネットワークのフィルタが `cdn.jsdelivr.net` をブロックしていないか
- 画面下部の「処理ログを表示」にエラーメッセージが出ていないか、ブラウザの開発者ツール(F12)のConsoleタブにエラーが出ていないか

### 目標サイズに対して映像ビットレートが極端に低いと表示される

動画が長い(数分以上)のに目標サイズが数MBだと、映像のビットレートが100kbps未満になり画質が大きく劣化します。この場合、画面に警告が表示されます。目標サイズを大きくするか、短い動画で試してください。

## 注意事項・既知の制限

- 大きな動画ファイル（数百MB〜1GB以上）はブラウザのメモリ制限により処理に失敗、または非常に時間がかかる場合があります。
- 処理速度はCPU性能に依存します（WebAssemblyによるソフトウェアエンコードのため、ネイティブのffmpegより低速です）。
- 初回読み込み時にエンコーダー本体（数十MB）をCDNからダウンロードするため、初回起動は時間がかかります。
- 音声トラックがない動画にも対応しています（自動でスキップされます）。
- 目標サイズを極端に小さくすると、画質が大きく劣化したり、最低ビットレートの都合で目標サイズを超えることがあります。

## カスタマイズ

- デフォルトの目標サイズは `index.html` 内の `<input type="number" id="targetSize" ... value="3">` の `value` を変更すると変えられます。
- 配色やフォントは `<style>` 内の `:root` で定義されているCSS変数を編集すると変更できます。
