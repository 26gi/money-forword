# 家計簿 KAKEIBO - PWA

## ファイル構成
```
kakeibo/
├── index.html    ← メインアプリ
├── manifest.json ← PWA設定
├── sw.js         ← Service Worker（オフライン対応）
└── README.md
```

## 無料デプロイ方法

### 方法1: Vercel（おすすめ・最も簡単）
1. https://vercel.com でアカウント作成（無料）
2. GitHubにこのフォルダをアップロード
3. Vercelで「New Project」→ リポジトリを選択
4. デプロイ完了！（https://yourapp.vercel.app）

### 方法2: GitHub Pages（完全無料）
1. GitHubでリポジトリ作成
2. ファイルをアップロード
3. Settings → Pages → Source: main branch
4. https://username.github.io/kakeibo でアクセス可能

### 方法3: Netlify（ドラッグ&ドロップで即デプロイ）
1. https://netlify.com でアカウント作成
2. kakelboフォルダをブラウザにドラッグ&ドロップ
3. 即座にURLが発行される

## iPhoneにホーム追加する方法
1. Safariでアプリのページを開く
2. 共有ボタン（□↑）をタップ
3. 「ホーム画面に追加」を選択
4. ネイティブアプリのように使える！

## 機能
- ✅ 収入・支出の記録
- ✅ カテゴリ別集計（8カテゴリ）
- ✅ 月次グラフ（棒グラフ）
- ✅ カテゴリ別円グラフ
- ✅ 予算設定とバー表示
- ✅ データはブラウザに保存（localStorage）
- ✅ オフライン対応（Service Worker）
