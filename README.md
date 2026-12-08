# 糖尿病・代謝 臨床計算ツール

既存の「代謝・内分泌 臨床計算・診療支援ツール」から22項目を選択した独立版。医療従事者向け。

## v2 更新（2026年12月8日）
FIB-4 indexとNFSの血小板数はSI単位（×10⁹/L、初期値）または万/μLで入力可能。20万/μL = 200 ×10⁹/L。単位を切り替えると血小板欄と前回の計算結果を消去します。計算式・判定基準は変更していません。既存のGitHub Pages更新時は index.html、service-worker.js、README.md を上書きしてください。

## 収録項目

### 糖尿病・インスリン分泌
- HOMA-β / HOMA-IR（簡易法）
- HOMA2（Oxford DTU検証データに基づく近似）
- Cペプチドインデックス (CPI) ＋ SUIT index
- 75gOGTT判定（一般成人／妊娠糖尿病）
- グルカゴン負荷試験（Cペプチド・インスリン分泌予備能）
- インスリン分泌指数 (Insulinogenic Index)
- GAのHbA1c換算

### 内分泌・副腎
- SIADH診断基準（2023年版）
- 副腎皮質機能低下：身体的ストレス時のステロイドカバー
- ステロイド力価換算

### 脂質・動脈硬化リスク
- LDLコレステロールのリスク分類・管理目標
- 久山町スコア（10年ASCVDリスク）
- 吹田スコア（10年冠動脈疾患リスク）

### 腎機能・尿検査
- eGFR（日本人Cr式）
- 推算クレアチニンクリアランス（Cockcroft–Gault）
- 尿中尿酸排泄率 (FEUA)

### 栄養・体組成
- Harris–Benedict式（BEE / TEE）
- 1日食塩摂取量（田中の式）
- ABSI (A Body Shape Index)

### 肝線維化・鉄代謝
- FIB-4 index
- NAFLD fibrosis score (NFS)
- TSAT（トランスフェリン飽和度）

## GitHub Pages で新規公開
1. https://github.com/new で `clinical-metabolic-calculator` という新しい Public リポジトリを作成（GitHub Freeの場合）。
2. ZIPを展開し、フォルダの中身（index.html、manifest.webmanifest、service-worker.js、iconsフォルダ、README.md、LICENSE.md）をリポジトリ直下へアップロード。ZIP自体や外側のフォルダはアップロードしない。
3. Commit changes を実行。
4. Settings → Pages → Source: Deploy from a branch → main → /(root) → Save。
5. Pagesに表示される公開URLを開く。リポジトリ名が上記の場合、URLは `https://ユーザー名.github.io/clinical-metabolic-calculator/`。

## 端末別利用
- iPhone/iPad: Safariで公開URLを開き、共有 → ホーム画面に追加。
- Android: Chromeのメニュー → アプリをインストール（またはホーム画面に追加）。
- PC/Mac: ブラウザで利用。index.htmlを直接開いて計算を試すことも可能（PWA/オフライン機能はHTTPSまたはlocalhostが必要）。

## データと注意事項
- 入力値はブラウザ内で処理され、外部への送信・永続保存の処理はありません。外部出典リンクを開くとインターネット接続が発生します。
- 元の計算式・判定・測定限界値処理を継承。医学的な再検証や最新ガイドラインとの照合は今回行っていません。診療判断は医師が行い、施設の基準を優先してください。
- HOMA2はOxford DTU検証データを使った双三次補間の非公式近似で、厳密な値には公式Calculatorを利用してください。
- 旧版のマニュアル・QRコードは削除。新しい端末別ガイドを画面内に追加。
- PWAのキャッシュ名とスコープを分離しています。更新時は service-worker.js のバージョンを変更してください。旧アプリのService Workerが同一オリジンの全キャッシュを削除する設計の場合、旧アプリ側の更新で本アプリのオフラインキャッシュが失われる可能性があります。その場合はオンラインで本アプリを再読み込みしてください。

## 著作権
元の著作権表示・CC BY-NC-ND 4.0を維持しています。改変版の公開は著作権者の許可がある場合に限ります。HOMA2検証データ等の第三者資料についても公開前に利用条件をご確認ください。

## 動作確認（作成時）
- ChromiumにHTMLを読み込ませ、22項目のサンプル計算、リセット、HOMA2の3モード、75gOGTTの測定限界値入力を確認。元の21計算定義とHOMA2グリッドの一致を確認。
- Service Workerの構文・同梱ファイルの存在を確認。実際のHTTPS公開・オフライン起動は未確認（公開後に確認してください）。
