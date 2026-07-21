# プロジェクト概要

新聞・雑誌調のデザインの Flutter 製天気アプリ(ポートフォリオ用、iOS + Android)。天気(5 種類)と時間帯(朝 / 昼 / 夕 / 夜)に応じて背景・色・アニメーションが変化する。データソースは Open-Meteo(API キー不要)。

実装前に必ず参照すること:

- 設計書: `docs/superpowers/specs/2026-07-20-weather-app-design.md`
- 要件定義書: `Specs/requirements.md`

**現在の状態**: カウンターアプリの初期スキャフォールドのみ(`lib/main.dart`)。天気機能は未実装。

## コマンド

```bash
flutter pub get                    # 依存関係のインストール
flutter run                        # アプリの実行(-d <device> でデバイス指定)
flutter analyze                    # 静的解析 / リント(analysis_options.yaml 経由の flutter_lints)
flutter test                       # 全テストの実行
flutter test test/widget_test.dart # 単一テストファイルの実行

# riverpod_generator / freezed / json_serializable を使い始めたら:
dart run build_runner build
dart run build_runner watch --delete-conflicting-outputs   # 変更時に自動再生成

# l10n をセットアップしたら(ARB ファイルは lib/l10n/ に配置):
flutter gen-l10n                   # ローカライゼーションの再生成
```

## アーキテクチャ

`~/dev/flutter/dart_master/riverpod/tutorial`(レイヤー構造と命名規則のリファレンスプロジェクト)のレイアウトに従ったクリーンアーキテクチャ:

```
lib/
├── configs/          # 環境・接続設定(api_config.dart, db_config.dart)
├── constants/        # 定数(エラーメッセージ、プリセット都市、更新ポリシー)
├── core/logging/     # Talker のセットアップ(talker.dart, talker_provider.dart, failure ログオブザーバー)
├── domain/entities/  # 純粋な Dart、依存なし(Weather, FavoritePlace, AppSettings, enum 群)
├── application/      # 抽象とエラー(Failure)型
│   ├── failures/     #   freezed の Failure 型: WeatherFailure, LocationFailure, FavoriteFailure
│   └── repositories/ #   リポジトリのインターフェース、命名は *_base.dart
├── infrastructure/
│   ├── dto/          #   API の DTO(freezed + json_serializable)、forecast/ と geocoding/
│   ├── network/      #   dio クライアント、インターセプター、マッパー(DTO → エンティティ、DioException → Failure)
│   ├── local/        #   sqflite: app_database.dart + daos/(favorites, settings, weather_cache)
│   └── repositories/ #   実装、命名は *_impl.dart
└── presentation/
    ├── router/       #   go_router の定義(app_router.dart)
    ├── shell/        #   app_shell.dart: PageView、サイドバー、オフラインバナー、トースト
    ├── theme/        #   「Broadsheet」デザイントークン、ThemeData + ThemeExtension
    └── <feature>/    #   home, hourly, weekly, details, search, favorites, settings
        ├── state/    #     Riverpod コントローラー(@riverpod アノテーション)、リポジトリの base を呼ぶ
        └── widgets/
```

- **依存の方向**: presentation → application ← infrastructure。エンティティは `domain/` に置き、全レイヤーが依存してよい唯一の存在。
- **命名**: リポジトリの抽象は `application/repositories` の `*_base.dart`、実装は `infrastructure/repositories` の `*_impl.dart`。
- **状態管理**: コード生成付き Riverpod(`riverpod_annotation` + `riverpod_generator`)。画面の状態は `presentation/<feature>/state/` に置く。
- **ナビゲーション**: go_router。メイン 4 画面(home / hourly / weekly / details)はシェル内の `PageView`(横スワイプ + ページャードット)。search / favorites / settings はプッシュ遷移のルート。サイドバーは Drawer ではなくカスタムオーバーレイ。
- **ローカライゼーション**: `lib/l10n/` の ARB ファイル(ja/en)、`flutter gen-l10n` の標準レイアウト。設定画面から言語を即時切り替え(再起動不要)。

## 重要な決定事項と制約

- **永続化は sqflite のみ** — お気に入り、設定(key-value)、天気キャッシュはすべて 1 つの DB に置く。`shared_preferences` は意図的に使用しない。
- **チャートライブラリは使わない** — 降水量の棒グラフや気温レンジバーはデザインに忠実な自作ウィジェット。
- **現在地**は DB に保存しない。お気に入りリストの先頭に固定・削除不可のエントリとして合成する。位置情報の許可が拒否された場合は東京にフォールバック。
- **お気に入りの重複**は (latitude, longitude) の UNIQUE 制約で防止。
- **自動更新**: フォアグラウンド時のみ 60 秒間隔の `Timer`(`AppLifecycleListener` を使用)。
- **オフライン**: `connectivity_plus`(+ デモ用のシミュレートトグル)で常時表示の黒いバナーを制御し、キャッシュ済みデータは描画を継続。Failure は `weather_failure_mapper` が `DioException` からマッピングする freezed 型で、Talker オブザーバー経由でログに記録。
- **ドメイン変換**(WMO コード → 5 種類の天気、日の出/日の入りからの時間帯判定、場所カテゴリのヒューリスティクス)は `constants/` の純粋関数 — ユニットテストの最重要ターゲット。
- **スコープ外**(実装しないこと): 大気質、プッシュ通知、ホーム画面ウィジェット、Web/デスクトップ、ダークモード(時間帯テーマで代替)、integration_test/E2E、CI セットアップ。

## テスト

`mocktail` を使ったユニットテスト + ウィジェットテスト。DAO / リポジトリは `sqflite_common_ffi` によるインメモリ DB でテストする。テストの全リスト(変換の境界値、キャッシュフォールバック、検索フロー、お気に入り CRUD、単位/言語切り替え)は仕様書 §9 を参照。

## 補足

- Dart SDK の制約は `^3.12.0`。コードベースはすでに Dart のドット省略記法(例: `colorScheme: .fromSeed(...)`、`mainAxisAlignment: .center`)を使用しており、この記法はここでは利用可能かつ慣用的。
- リントは標準の `package:flutter_lints/flutter.yaml` ルールセットのみで、カスタムルールなし。
- タイポグラフィ: Source Serif 4(欧文/数字)+ Noto Serif JP(日本語)をアセットとして同梱。デザイントークン(色、角丸)は「Broadsheet」デザインシステム由来 — 仕様書 §7 を参照。
