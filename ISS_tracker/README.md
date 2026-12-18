# ISS Tracker for MachiKania

MachiKaniaで国際宇宙ステーション（ISS）の現在位置を世界地図上に表示するプログラムです。

<img width="1005" height="637" alt="ISS_tracker" src="https://github.com/user-attachments/assets/bff01361-b953-4978-8083-2675c45b80f0" />

## 機能

- ISSの現在位置をオレンジ色のマーカーで表示
- 地上からISSが見える範囲（地平線より上にISSがある範囲）をオレンジ色の円で表示
- 過去10分間の軌跡を黄色い点で表示
- 20分先までの予想ルートを水色の線で表示
- 緯度・経度・高度・速度・データ取得時間（日本時間）を表示
- 30秒ごとに自動更新

地図は日本を中心に描かれています。視野範囲の円は地球を球として計算しているため、地図の投影の関係で場所によって歪んで見えます。

画面下部の表示は次の通りです。

- `LAT`: 緯度（北緯が正、南緯が負）
- `LON`: 経度（東経が正、西経が負）
- 時刻: データ取得時間（日本時間）
- `ALT`: 高度（km）
- `VEL`: 速度（km/h）

## 動作環境

- MachiKania Type P / Type PU
- **Pico 2 W が必要です。** データ取得にhttpsを使うため、Pico W（RP2040）では接続できない場合があります。
- Wi-Fi接続環境
- SDカードの `LIB` フォルダに公式クラスライブラリ（JSON、WGETなど）一式

Type P（320×240）とType PU（336×216）の両方に対応しています。機種を判定して地図の幅を自動で調整します。

## 使い方

1. `ISS.BAS` をSDカードにコピーします。
2. MachiKaniaで `ISS.BAS` を開いて実行します（F4）。
3. ネットワークエラーになった場合は、30秒後に自動で再試行します。

## データについて

位置データは [Where the ISS at?](https://wheretheiss.at/) のAPIから取得しています。

- 現在位置: `https://api.wheretheiss.at/v1/satellites/25544`
- 予想ルート: `https://api.wheretheiss.at/v1/satellites/25544/positions`

## ライセンス

BASファイルは、パブリックドメイン。
