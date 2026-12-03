# timetable-diagram

鉄道ダイヤグラム（公開版）のデータ置き場。GitHub Pages で配信し、公開版スペースが実行時に JSON を読みに行く。

## 構成

- `data/catalog.json` 路線一覧（slug、路線名、地域、会社、支社、ラインカラー、平日と土休日の版情報）と全体の版数 dataVersion
- `data/<slug>.json` 平日の路線データ
- `data/holiday/<slug>.json` 土休日の路線データ
- `data/through-links.json` 直通運転の対応表
- `data/overlap-links.json` 二重区間の対応表
- `data/type-colors.json` 路線別の種別色の上書き

データの形式は既存スペース（鉄道ダイヤグラム）の投入形式と同じ。更新はファイル差し替えの push のみで、ページ側の再公開は不要。
