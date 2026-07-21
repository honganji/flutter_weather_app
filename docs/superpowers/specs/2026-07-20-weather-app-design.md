# 天気アプリ 設計書(Weather App Design Spec)

- 日付: 2026-07-20(改訂: レイヤ構成のtutorial準拠化・お気に入り機能追加)
- 対象: Flutter製ポートフォリオ用天気アプリ
- デザイン参照: `app_design/Weather App.dc.html`(Claude Designプロトタイプ、デザインシステム "Broadsheet")
- 構成参照: `~/dev/flutter/dart_master/riverpod/tutorial`(レイヤ構成・命名規約の手本)

## 1. コンセプト

エディトリアル(新聞・雑誌)調の、現代的でおしゃれな天気アプリ。セリフ体タイポグラフィ、紙のような背景、太い罫線、大きな気温表示が特徴。天気(快晴/晴れ時々曇り/曇り/雨/雪)と時間帯(朝/昼/夕/夜)で背景写真・色・アニメーションが動的に変化する。

データソースは Open-Meteo(無料・APIキー不要)。

## 2. 確定事項サマリ

| 項目 | 決定内容 |
|---|---|
| プラットフォーム | iOS + Android |
| アーキテクチャ | Clean Architecture(tutorialプロジェクト準拠: domain / application / infrastructure / presentation + configs / constants / core) |
| 状態管理 | Riverpod(flutter_riverpod + riverpod_annotation、コード生成) |
| ナビゲーション | go_router(tutorial準拠)+ 主要4画面はシェル内PageViewスワイプ |
| ロギング | Talker(talker_flutter / talker_dio_logger / talker_riverpod_logger) |
| グラフ | 自作ウィジェット(ライブラリ不使用、デザイン忠実再現) |
| 背景写真 | 場所カテゴリ(5種)× 天気(5種)のハーフトーン加工済みアセットを同梱 |
| お気に入り | 監視したい場所を登録(緯度経度を保存)。デザインの「マイ都市」画面をお気に入りとして実装 |
| 永続化 | すべて sqflite(お気に入り・設定・天気キャッシュ)。shared_preferences は使わない |
| 現在地 | お気に入りリストの先頭に固定表示(削除不可)。拒否時はデフォルト都市(東京) |
| 大気質 | 実装しない(デザインから削除。天気APIのみ使用) |
| デモ機能 | 残す(天気・時間帯の手動上書き、オフラインシミュレート) |
| 単位 | 摂氏/華氏 切替(設定画面) |
| 言語 | 日本語/英語 切替(設定画面、即時反映) |
| 自動更新 | 60秒間隔(フォアグラウンド時のみ) |
| テスト | ユニットテスト + Widgetテスト(mocktail) |

## 3. 画面構成(7画面)

デザインプロトタイプに準拠する。

1. **ホーム**: 都市名・日付、気温(120px)、天気名(イタリック)、H/L/体感、天気アイコン、降水確率グラフ(8時間)、時間別サマリ(5枠)。背景は写真+色ウォッシュ+パーティクルの3レイヤー
2. **時間別**: 降水確率グラフ(24時間、横スクロール)+ 時刻/アイコン/降水確率/気温のリスト
3. **週間予報**: 7日分のリスト(曜日、アイコン、降水確率、最低-最高気温レンジバー)
4. **詳細**: 気温+天気名ヘッダ、指標グリッド(体感/湿度/風速/突風/気圧/視程/露点/UV指数/降水確率 ※大気質は除外)、日の出/日の入り
5. **都市検索**: 検索入力(Geocoding API)、結果リスト(都市名・国・現在気温・追加ボタン)。未入力時は人気都市を表示。追加ボタンでお気に入りに登録
6. **お気に入り**: 登録済み地点リスト(先頭は現在地固定)。タップで表示切替、×で削除、下部に「都市を追加」ボタン。UIはデザインの「マイ都市」画面そのまま
7. **設定**: 温度単位(°C/°F)、言語(日本語/English)、デモ用の天気上書き(自動/快晴/晴れ時々曇り/曇り/雨/雪)、デモ用の時間帯上書き(自動/朝/昼/夕/夜)、オフラインシミュレートトグル、最終更新時刻

### ナビゲーション

- go_router を採用(tutorial準拠)。シェル(`presentation/shell`)がオフラインバナー・サイドバー・トーストを保持
- ホーム/時間別/週間/詳細の4画面: シェル内の `PageView` による横スワイプ + 画面下部のページャードット
- サイドバー: ハンバーガーボタンで開く自作オーバーレイ(左からスライドイン、背景スクリム)。全7画面へのリンク + 現在都市と気温 + 最終更新時刻
- 検索/お気に入り/設定: go_router のルートとしてプッシュ遷移(共通ヘッダ: ハンバーガー + 画面名 + 更新ボタン)

## 4. アーキテクチャ

### 4.1 レイヤ構成(tutorialプロジェクト準拠)

```
lib/
├── main.dart
├── configs/                      # 環境・接続設定
│   ├── api_config.dart           #   Open-Meteo 2エンドポイントのベースURL・タイムアウト
│   └── db_config.dart            #   DB名・スキーマバージョン
├── constants/                    # 定数
│   ├── weather_error_messages.dart
│   ├── preset_cities.dart        #   人気都市リスト・場所カテゴリ手動マッピング表
│   └── refresh_policy.dart       #   自動更新間隔(60秒)など
├── core/
│   └── logging/                  # Talker(tutorial同様の3点セット)
│       ├── talker.dart
│       ├── talker_provider.dart
│       └── weather_failure_log_observer.dart
├── domain/                       # 依存なしの純粋Dart
│   └── entities/
│       ├── weather.dart          #   CurrentWeather / HourlyItem / DailyItem を含む集約
│       ├── favorite_place.dart   #   id・名前(ja/en)・国(ja/en)・緯度経度・場所カテゴリ
│       ├── app_settings.dart     #   単位・言語
│       ├── weather_condition.dart#   enum: sunny/partly/cloudy/rain/snow
│       ├── day_part.dart         #   enum: morning/day/evening/night
│       └── place_category.dart   #   enum: mountain/coast/city/desert/snow
├── application/                  # 抽象と失敗型(tutorial準拠)
│   ├── failures/
│   │   ├── weather_failure.dart  #   freezed: network/timeout/api/unknown
│   │   ├── location_failure.dart #   freezed: denied/disabled/unknown
│   │   └── favorite_failure.dart #   freezed: database/duplicate/unknown
│   └── repositories/
│       ├── weather_repository_base.dart    # 予報取得(キャッシュフォールバック込み)
│       ├── geocoding_repository_base.dart  # 都市名検索
│       ├── favorite_repository_base.dart   # お気に入りCRUD
│       ├── settings_repository_base.dart   # 設定の読み書き
│       └── location_repository_base.dart   # 現在地取得・権限状態
├── infrastructure/
│   ├── dto/
│   │   ├── forecast/             #   ForecastResponseDto ほか(freezed + json_serializable)
│   │   └── geocoding/            #   GeocodingResponseDto ほか
│   ├── network/
│   │   ├── api_client_providers.dart
│   │   ├── interceptors/
│   │   │   └── error_interceptor.dart
│   │   ├── mappers/
│   │   │   ├── forecast_mapper.dart        # DTO → Weather エンティティ
│   │   │   ├── geocoding_mapper.dart       # DTO → FavoritePlace 候補
│   │   │   └── weather_failure_mapper.dart # DioException → WeatherFailure
│   │   └── utils/
│   │       └── dio_factory.dart
│   ├── local/                    # sqflite
│   │   ├── app_database.dart     #   DB初期化・テーブル定義・マイグレーション
│   │   └── daos/
│   │       ├── favorites_dao.dart
│   │       ├── settings_dao.dart
│   │       └── weather_cache_dao.dart
│   └── repositories/             # application抽象の実装
│       ├── weather_repository_impl.dart
│       ├── geocoding_repository_impl.dart
│       ├── favorite_repository_impl.dart
│       ├── settings_repository_impl.dart
│       └── location_repository_impl.dart
└── presentation/
    ├── router/
    │   └── app_router.dart       # go_router定義
    ├── shell/
    │   ├── app_shell.dart        # PageView・サイドバー・バナー・トーストの土台
    │   └── sidebar.dart
    ├── theme/                    # Broadsheetトークン・ThemeData・ThemeExtension
    ├── home/       (state/ widgets/)
    ├── hourly/     (state/ widgets/)
    ├── weekly/     (state/ widgets/)
    ├── details/    (state/ widgets/)
    ├── search/     (state/ widgets/)
    ├── favorites/  (state/ widgets/)
    └── settings/   (state/ widgets/)
```

- 依存の向き: presentation → application ← infrastructure、entityはdomainに集約
- repository抽象は `application/repositories`(`*_base.dart` 命名)、実装は `infrastructure/repositories`(`*_impl.dart` 命名)— tutorialの規約に一致
- 画面の状態は `presentation/<feature>/state/` のRiverpodコントローラ(`@riverpod` アノテーション)が担い、repository baseを呼ぶ
- 多言語ARBは `lib/l10n/`(flutter gen-l10n標準配置)

### 4.2 主要パッケージ

| パッケージ | 用途 |
|---|---|
| flutter_riverpod / riverpod_annotation / riverpod_generator | 状態管理(コード生成) |
| go_router | ナビゲーション |
| dio | HTTP通信 |
| freezed / json_serializable | イミュータブルモデル・JSON変換 |
| sqflite | お気に入り・設定・天気キャッシュの永続化 |
| geolocator | 位置情報取得 |
| connectivity_plus | オフライン検知 |
| talker_flutter / talker_dio_logger / talker_riverpod_logger | ロギング |
| flutter_localizations / intl | 多言語(ja/en) |
| mocktail | テスト用モック |

shared_preferences は使用しない。

## 5. データ設計

### 5.1 API(Open-Meteo、キー不要)

**Forecast API** `https://api.open-meteo.com/v1/forecast` — 1地点1リクエスト:

- `current`: temperature_2m, apparent_temperature, relative_humidity_2m, wind_speed_10m, wind_gusts_10m, pressure_msl, weather_code
- `hourly`(48時間取得、表示は24時間): temperature_2m, precipitation_probability, weather_code, visibility, dew_point_2m
- `daily`(7日): temperature_2m_max, temperature_2m_min, precipitation_probability_max, weather_code, sunrise, sunset, uv_index_max
- `timezone=auto`(地点ローカル時刻を取得。時間帯テーマ判定に使用)

**Geocoding API** `https://geocoding-api.open-meteo.com/v1/search` — 都市名検索。`name`, `language`(ja/en), `count=10`。緯度経度・国名・標高・タイムゾーンを返す。

### 5.2 ドメイン変換(constants / 純粋関数、ユニットテスト対象)

- **WMOコード→5条件**: 0=快晴 / 1-2=晴れ時々曇り / 3,45,48=曇り / 51-67,80-82,95-99=雨 / 71-77,85-86=雪
- **時間帯判定**: 地点ローカル時刻と日の出/日の入りから判定。日の出±1時間=朝、日の入り±1時間=夕、その間の昼側=昼、夜側=夜。デモ上書きがあれば優先
- **場所カテゴリ判定**: 山/海沿い/都市/砂漠/雪国 の5カテゴリ。主要都市(プラハ・東京・ニューヨーク・レイキャビク・ロンドン・パリ・ドバイ・シドニー・シンガポール・カイロ・サンフランシスコ)は `constants/preset_cities.dart` の手動マッピング表、それ以外はGeocoding APIの標高・緯度・国からのヒューリスティック(標高800m超=山、緯度60度超=雪国、乾燥帯の国=砂漠、それ以外=都市)で決定

### 5.3 永続化(sqflite)

DB名・バージョンは `configs/db_config.dart` で管理。テーブルは3つ:

**favorites** — お気に入り(監視したい場所)
| カラム | 型 | 説明 |
|---|---|---|
| id | INTEGER PK AUTOINCREMENT | |
| name_ja / name_en | TEXT | 表示名(Geocoding APIから両言語取得) |
| country_ja / country_en | TEXT | 国名 |
| latitude / longitude | REAL | 緯度経度(天気取得キー) |
| category | TEXT | 場所カテゴリ(背景写真選択用) |
| sort_order | INTEGER | 表示順 |
| created_at | INTEGER | 登録日時(epoch ms) |

- 同一地点の重複登録は(latitude, longitude)のUNIQUE制約で防止
- 現在地はDBに保存しない(リスト先頭に動的に合成する擬似エントリ)

**settings** — key-value形式(unit: C/F、language: ja/en)

**weather_cache** — 地点ごとの最新予報
| カラム | 型 | 説明 |
|---|---|---|
| cache_key | TEXT PK | 緯度経度を丸めたキー(例: "35.68,139.69") |
| payload | TEXT | Forecast APIレスポンスJSON |
| fetched_at | INTEGER | 取得日時(epoch ms) |

### 5.4 更新フロー

- ホーム表示中、60秒間隔の `Timer` で選択中地点を再取得(`AppLifecycleListener` でフォアグラウンド時のみ)
- 更新ボタン: スピナー回転 → 成功時トースト「更新しました」
- お気に入り画面: 表示時に登録地点を並行取得
- 最終更新時刻は「たった今」「◯分前」形式でサイドバー・設定に表示

## 6. エラー処理・オフライン

Failure型は `application/failures`(freezed)で定義し、`weather_failure_mapper` がDioExceptionから変換、Talkerのobserverが記録する(tutorialと同じパターン)。

| 状況 | 挙動 |
|---|---|
| オフライン検知(connectivity_plus またはシミュレート) | 画面上部に黒バナー「オフライン — 接続してください」を常時表示。キャッシュデータを表示継続 |
| オフライン中の更新操作 | トースト「オフラインです。インターネットに接続してください」 |
| APIエラー(タイムアウト/5xx) | キャッシュ表示を維持し、トーストで通知 |
| キャッシュなし + 初回取得失敗 | リトライボタン付きエラー表示 |
| 位置情報の許可拒否 | デフォルト都市(東京)で起動。お気に入り先頭の現在地スロットに「位置情報を許可」ボタンを表示し、再許可を誘導 |
| DBエラー(お気に入り操作失敗) | FavoriteFailureに変換しトーストで通知 |

## 7. UI・テーマ

### 7.1 デザイントークン(Broadsheetから移植、`presentation/theme`)

- 背景: `#f3f2f2` / テキスト: `#201e1d` / 罫線: テキスト16%透過
- アクセント1(シアン): `#0088b0`(100:`#e9f8ff` 〜 900:`#0a303e` の階調)— 降水グラフ、アイコン、選択状態
- アクセント2(ピンク): `#d6006c`(100:`#fff1f4` 〜 900:`#4b1528` の階調)— 気温レンジバーのグラデーション終端
- ニュートラル: `#f8f4f4` 〜 `#201e1d` の9階調
- 角丸2px、影は控えめ。`ThemeData` + `ThemeExtension` で定義

### 7.2 タイポグラフィ

- 欧文・数字: Source Serif 4 / 日本語: Noto Serif JP(いずれもアセット同梱)
- 気温120px(ホーム)/ 56px(詳細)、天気名はイタリック、見出しは大文字+レタースペーシング

### 7.3 天気ビジュアル(ホーム背景3レイヤー)

1. **写真レイヤー**: 場所カテゴリ5種 × 天気5種 = 25枚のハーフトーン加工済み風景写真アセット(事前加工して同梱)
2. **色ウォッシュレイヤー**: 時間帯グラデーション。朝=ピンク系(accent-2-200)、昼=シアン系(accent-100)、夕=イエロー系、夜=ダークブルー系(accent-300)。上部が濃く下部で紙色に溶ける
3. **パーティクルレイヤー**: 雨=落下する細線16本、雪=漂う点18個。`AnimationController` + `CustomPaint` で実装。デザインのアニメーション時間・遅延値を移植

### 7.4 自作グラフウィジェット

- **降水確率棒グラフ**: 確率に応じた高さ、50%以上はアクセント濃色+太字ラベル、未満は淡色。ホーム=8本、時間別=24本(横スクロール)
- **気温レンジバー**: 週間の最低〜最高を全体レンジに対する位置と幅で表現。シアン→ピンクのグラデーション

### 7.5 天気アイコン

デザインプロトタイプのSVG(快晴/晴れ時々曇り/曇り/雨/雪 + 夜の月)を `CustomPaint` またはSVGアセットとして移植。

## 8. 多言語

- `flutter_localizations` + ARB(`lib/l10n/`、ja/en)。文言はデザインプロトタイプの `STR` 定義を基に作成
- 設定画面のセグメントで即時切替(再起動不要)
- 都市名・国名はGeocoding APIの `language` パラメータで両言語分を取得し、お気に入り登録時にDBへ保存

## 9. テスト(mocktail使用)

### ユニットテスト
- WMOコード→5条件変換(境界値含む)
- °C/°F変換
- 時間帯判定(日の出/日の入り境界)
- 場所カテゴリ判定(マッピング表 + ヒューリスティック)
- forecast/geocodingマッパー(DTO→エンティティ)
- weather_failure_mapper(DioException→Failure)
- WeatherRepositoryのキャッシュフォールバック(dioモックでオフライン/エラー時挙動)
- FavoritesDao/FavoriteRepository(sqflite_common_ffi でインメモリDBテスト: 追加・削除・重複防止・並び順)
- SettingsDao / WeatherCacheDao

### Widgetテスト
- ホーム画面: 天気5条件それぞれの表示切替(アイコン・パーティクル有無)
- 降水グラフ: 値に応じた高さ・色
- 週間リスト: レンジバーの位置計算
- 検索フロー: 入力→結果表示→お気に入り追加
- お気に入り画面: リスト表示・削除・現在地固定スロット
- 設定: 単位切替で気温表示が変わる、言語切替で文言が変わる

スコープ外: integration_test(E2E)、CI設定。

## 10. スコープ外(明示)

- 大気質(Air Quality API)
- プッシュ通知・天気警報
- ウィジェット(ホーム画面ウィジェット)
- Web/デスクトップ対応
- ダークモード(時間帯テーマがその役割を担う)
