# mame photo — まめ便ギャラリーアプリ

まめフォトの撮影納品用ギャラリーアプリです。

---

## 現在の実装状況

| フェーズ | 内容 | 状態 |
|---------|------|------|
| フェーズ1 | まめフォトらしい明るいUIデザイン | 完了 |
| フェーズ2 | GoogleドライブフォルダURLからのfolderId抽出 | 完了 |
| フェーズ3 | Google Drive API連携（フォルダ内画像一覧取得） | 未実装 |
| フェーズ4 | Drive APIから取得した画像をギャラリー反映 | 未実装 |

---

## GitHub Pages へのデプロイ

1. GitHubでリポジトリを作成（Public）
2. このフォルダのファイルを全部アップロード
3. Settings → Pages → main ブランチを選択 → Save
4. https://ユーザー名.github.io/リポジトリ名/ でアクセス可能
5. Safariで開いて「ホーム画面に追加」でPWAとして使用可能

---

## フェーズ3：Google Drive API連携

### 方式の選択

推奨：サービスアカウント方式

まりちゃんのGoogleアカウントで管理するドライブにアプリがアクセスする方式。
お客さんにはGoogleドライブのURLを見せず、まめ便の中だけで写真を表示できます。
ただし、GitHub PagesはサーバーサイドのAPIキーを置けないため、バックエンドサーバーが別途必要です。

代替：APIキー（公開キー）方式

フォルダが「リンクを知っている全員が閲覧可」に設定されている場合、
Google Drive APIの公開APIキーでフォルダ内容を取得できます。
GitHubのコードにAPIキーが見えますが、読み取り専用のキーなので実害は限定的です。

---

### フェーズ3 実装手順（APIキー方式）

1. Google Cloud でAPIキーを取得
   - https://console.cloud.google.com/ にアクセス
   - 新しいプロジェクトを作成（例：mamephoto-gallery）
   - 「APIとサービス」→「ライブラリ」→「Google Drive API」を有効化
   - 「APIとサービス」→「認証情報」→「APIキーを作成」
   - APIキーの制限：HTTPリファラーに https://ユーザー名.github.io/* を追加
   - APIキーをコピー

2. index.html に追加するコード

const GOOGLE_API_KEY = 'あなたのAPIキーをここに';

async function loadPhotosFromDrive(folderId) {
  const url = `https://www.googleapis.com/drive/v3/files?q='${folderId}'+in+parents+and+mimeType+contains+'image/'&fields=files(id,name,mimeType,thumbnailLink,webViewLink,webContentLink)&key=${GOOGLE_API_KEY}`;
  try {
    const res = await fetch(url);
    const data = await res.json();
    return data.files || [];
  } catch (err) {
    console.error('Drive API error:', err);
    return [];
  }
}

3. 取得したファイル情報の構造

{
  "id": "ファイルID",
  "name": "IMG_0001.jpg",
  "mimeType": "image/jpeg",
  "thumbnailLink": "サムネイルURL",
  "webViewLink": "ブラウザで開くURL",
  "webContentLink": "ダウンロードURL"
}

---

### フェーズ4：ギャラリー反映

async function loadPhotosFromFolder() {
  const c = gc();
  if (!c.folderId) { toast('フォルダIDがありません'); return; }
  const files = await loadPhotosFromDrive(c.folderId);
  c.photos = files.map(f => ({
    id:       f.id,
    name:     f.name,
    thumbUrl: f.thumbnailLink,
    dlUrl:    f.webContentLink,
  }));
  save();
  renderEdit();
  toast(files.length + '枚の写真を読み込みました');
}

---

## 環境変数（.env.example）

GOOGLE_API_KEY=

# サービスアカウント方式（バックエンド使用時）
GOOGLE_CLIENT_EMAIL=
GOOGLE_PRIVATE_KEY=
GOOGLE_PROJECT_ID=
GOOGLE_DRIVE_FOLDER_ID=

---

## アイコンについて

icons/ フォルダに以下のサイズのPNG画像を用意してください：
- icon-192.png（192x192px）
- icon-512.png（512x512px）

まめフォトのロゴをリサイズして使うことをおすすめします。
