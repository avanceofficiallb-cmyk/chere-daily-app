# Chere.daily 入口ページ

LINEグループ「青山エリア」のアナウンスから開く、Chere.daily の入口ページです。
スマホ1ページで、その日の6項目ブロックと時事ネタラジオが見れます。

- `index.html` … デザインと表示ロジック（固定）
- `data.js` … その日の号の内容（毎朝自動更新）
- `radio.js` … その日の時事ネタラジオ音声（毎朝自動更新）

更新は Muse の毎朝ジョブ（chere-daily-morning-post）が自動で行います。
生成手順は `~/workspace/chere-daily-app/tools/build.py` を参照。
