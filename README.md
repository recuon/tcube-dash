# T-CUBE DASH 3D

六本木駅（日比谷線／大江戸線）から六本木ティーキューブ（港区六本木3-1-1）11・12Fまでの
道順を、実際の3D地図の上を歩いて覚えるブラウザゲーム。オープンデータ／OSSのみで構成。

- `index.html` … 3D版（MapLibre GL + OpenFreeMap + PLATEAU 3D Tiles + Valhalla歩行ルート）
- `2d.html` … 2Dソニック風ランゲーム版（依存なし・オフライン動作）
- `libs/` … 同梱ライブラリ（MapLibre GL JS / deck.gl / @loaders.gl/3d-tiles、各LICENSE同梱）

## GitHub Pagesでの公開手順

```bash
cd tcube-dash
git init && git add -A && git commit -m "T-CUBE DASH 3D"
gh repo create tcube-dash --public --source=. --push
gh api repos/{owner}/tcube-dash/pages -X POST \
  -f "source[branch]=main" -f "source[path]=/"
# 数分後: https://<owner>.github.io/tcube-dash/
```

（Web UIなら Settings → Pages → Branch: main / root でも同じ）

## 公開前の推奨作業：ルートの焼き込み

ルート線は初回アクセス時にFOSSGISのValhallaデモサーバへ1回問い合わせて生成します。
デモサーバはSLAのないコミュニティ運用のため、公開時は結果を焼き込んでください。

1. ローカルで `index.html` を開き、DevToolsコンソールを確認
2. `const BAKED_ROUTE=[...]` の1行が出力されるのでコピー
3. `index.html` 内の `const BAKED_ROUTE=null;` を置き換え

以後、実行時のルーティングAPI呼び出しは行われません。

## 外部通信先（焼き込み後）

| 接続先 | 用途 | 条件 |
|---|---|---|
| tiles.openfreemap.org | ベース地図（ベクトルタイル） | 無料・無制限・キー不要 |
| plateau.geospatial.jp | PLATEAU 3D Tiles（港区・建物・実写テクスチャ） | 無料・SLA/提供期間の保証なし |
| cyberjapandata.gsi.go.jp | 地理院タイル 航空写真（地表） | 無料・出典表記（表示済み） |
| tile.googleapis.com | Google Photorealistic 3D Tiles（任意） | 要APIキー・従量課金 |

## 写実表示について

- 既定：PLATEAU **フル解像度テクスチャ**の建物 ＋ **地理院 航空写真**の地表（すべてキー不要）。
  重い場合は `?lod=low` でPLATEAU低解像度に、🛰ボタンで写真地表OFFに。
- 本物のフォトグラメトリ：タイトル画面の入力欄（またはURLに `?g3d=<APIキー>`）に
  Google Maps Platformのキーを入れると **Photorealistic 3D Tiles** で歩けます（実験的）。
  - Map Tiles APIを有効化し、キーにHTTPリファラ制限をかけて公開すること
  - 従量課金対象。© Google の帰属表示は画面左下に自動表示
  - 高さ補正は `?g3dz=-67` で調整可（地形メッシュに対する路面合わせ）

PLATEAUが読み込めない場合はOSM由来の建物押し出しに自動フォールバックします
（画面右下の🏙ボタンで手動切替も可能）。

## 現地GPSモード

タイトル画面の「📍 現地GPSモード」をONにして開始すると、スマホの位置情報で
プレイヤーが実際の歩行に追随します（生のGPSはルート上へスナップして表示）。

- **HTTPS必須**：GitHub Pages公開版で使用。ローカルfile://では動きません
- 都心ビル街は精度±10〜50m。HUDに精度とルート逸脱の警告を表示
- ゲーム内の信号は現地では「止めない」仕様（実物の信号に従う前提のリマインドのみ）。
  障害物も現地モードでは出ません
- 通信量注意：PLATEAUストリーミングはモバイル回線だと重いので、
  現地では「軽量」画質＋🏙でOSM建物に落とす運用を推奨
- 歩きスマホにならない範囲で。周囲の安全が最優先です

## クレジット / ライセンス

- 地図データ: © OpenStreetMap contributors（ODbL）/ 配信: [OpenFreeMap](https://openfreemap.org/)
- 建物3D: 国土交通省 [Project PLATEAU](https://www.mlit.go.jp/plateau/) 3D都市モデル（港区）
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja)
- 歩行ルート: [FOSSGIS Valhalla](https://valhalla.openstreetmap.de/)（OSMデータ由来）
- ライブラリ: MapLibre GL JS（BSD-3）/ deck.gl（MIT）/ loaders.gl（MIT）— `libs/` にライセンス同梱

地図右下のattributionは削除しないでください（OSM/ODbLとPLATEAU/CC BYの表示義務）。

## 道順（ゲームで覚える内容）

1. 六本木駅【5番出口】から地上へ（大江戸線は深いので余裕を持つ）
2. 六本木通りを【溜池山王方面】へ直進 ─ 下り坂・約600m・徒歩約7分
3. 首都高高架下 → 六本木三丁目交差点 → 右手に六本木グランドタワー
4. 麻布通りの角のガラス張り高層ビルが六本木ティーキューブ
5. 1F → 館内エスカレーターで2F → エレベーターで11・12F

裏技: 南北線なら「六本木一丁目」駅 西改札 → 1番出口方面でビル1F直結（雨天推奨）。
