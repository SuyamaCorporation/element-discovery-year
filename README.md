# 元素発見年タイムライン＆クイズ
- rank: 464
- category: H-education
- track: fun
- 概要: 主要元素 32 種の発見年・発見者をタイムラインで可視化し、4 択クイズ化（発見時代区分 / 発見者 / 発見年→元素 の 3 モード）。

## 使い方
1. `index.html` をブラウザで開く
2. 時代フィルタ（全/古代/錬金術/18世紀/19世紀/20-21世紀）と出題モードを選択
3. 「新しい問題」で出題
4. タイムライン上の点にホバーすると元素名・発見年・発見者がツールチップ表示
5. 直近30問の正答率は `localStorage` に永続化

## 仕様
- 静的 SPA・Tailwind CDN・localStorage 永続化（key: `app-factory-464-element-year-v1:history`）
- 収録元素 32 種（古代9: Au, Ag, Cu, Fe, Pb, Sn, Hg, S, C / 錬金術期3: P, As, Sb / 18世紀7: H, N, O, Cl, Mn, U, Ti / 19世紀9: Na, K, Ca, Mg, Si, Al, Br, He, Ra, Po / 20-21世紀3: Pu, Am, Og）
- 時代区分: ancient / alchemy / c18 / c19 / modern（5区分から4択）
- タイムライン: 紀元前10000年〜2010年・色分け（時代別）・ホバーtooltip
- 元素一覧表: 発見年順ソート表示
- 倫理: パブリックドメイン科学史情報のみ・教科書転載なし
