<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# DBAddIn_InfluxDB - InfluxDB 時系列ロギング連携アドオン

👉 [← DBAddIn 統合本体に戻る](https://github.com/Monaca-App/DBAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-DBAddIn%20Addon-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Active%20(v0.9.7)-brightgreen.svg)]()

## 📖 概要

**DBAddIn_InfluxDB** は、Excel データベース連携アドイン **[DBAddIn](https://github.com/Monaca-App/DBAddIn)** 上で動作する **InfluxDB 時系列データベース専用アドオン（`DbAnalysis.InfluxDB.dll`）** です。

環境試験・耐久試験・エージング評価などにおける温度・電圧・電流・振動・消費電力の長時間時系列データを、標準 `.xlsx` ワークシートから HTTP/REST（Line Protocol / Flux）経由で InfluxDB へリアルタイム送信・可視化（Grafana 連携）できます。LAN 瞬断時の Store & Forward 退避キューにより、数日〜数週間に及ぶ連続試験中でも計測データを欠損させずに記録し続けられます。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは **Active (v0.9.7)** 製品です。  
> [DBAddIn 本体](https://github.com/Monaca-App/DBAddIn) 上で動作する選択購入型アドオン（対応ライセンスファイル：`DBAddIn_InfluxDB.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作）として提供されます。詳細マニュアルは **[InfluxDB 取扱説明書](./Manual/InfluxDB/InfluxDB取扱説明書.Md)** 、システム設計仕様は **DBAddIn設計仕様書.md** をご参照ください。

---

## ✨ 主な機能・特徴

1. **HTTP/REST（Line Protocol / Flux）による高速時系列書き込み・集計抽出**
   * 計測器・PLC から取得した測定値を、タイムスタンプ・タグ（機種／ライン／チャネル）・フィールド値付きで InfluxDB へ書き込み、Grafana ダッシュボードでリアルタイム監視できます。
2. **長時間連続試験を支える Store & Forward 退避キュー**
   * ネットワーク保守や一時的な接続断が発生しても、DPAPI 暗号化オフライン退避キュー（`offline_queue.dat`）へタイムスタンプ付きで退避し、復旧後に欠損ゼロで自動再送します。
3. **DPAPI トークン暗号化保護 ＆ 共通コマンド体系**
   * InfluxDB の API トークンは Windows DPAPI でローカル暗号化管理され、Excel シート（`.xlsx`）へ平文トークンを残しません。

---

## 🔌 対応コマンド一覧（DBAddIn 共通コマンド連携）

| コマンド群 | コマンド名 | InfluxDB における主な動作・用途 |
| :--- | :--- | :--- |
| **接続・セッション** | `Db_Open` / `Db_Close` | InfluxDB エンドポイント・Org・Bucket・DPAPI 保護トークン接続 |
| **時系列データ登録** | `Db_InsertRow` / `Db_Upsert` | Line Protocol 自動生成によるミリ秒精度時系列ポイント登録（退避対応） |
| **時系列抽出・集計** | `Db_SelectToRange` / `Db_Query` / `Db_Scalar` | Flux / SQL クエリによる区間集計・ダウンサンプリング結果のセル展開 |
| **ネイティブ実行** | `Db_NativeSql` | Flux クエリや Line Protocol・管理 API 等の InfluxDB 固有ネイティブ命令を直接実行 |
| **退避キュー同期** | `Db_SyncQueue` | LAN 瞬断中にローカル退避された未送信時系列ポイントの一括再送 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須本体** | [DBAddIn](https://github.com/Monaca-App/DBAddIn)（または `TermAddIn` シーケンス統合環境） |
| **接続インタフェース / 外部 ODBC ドライバ** | **標準接続方式**: Pure C# HTTP/REST（`InfluxDbHttpConnection`：`/health`, `/api/v2/write`, `/api/v2/query` 直結、**外部 ODBC ドライバ不要**）<br>**外部 ODBC ドライバ（任意）**: 接続文字列へ `Driver=` を明示した場合のみ正規 ODBC ドライバ（例：`InfluxDB ODBC Driver`、Excel と同一ビット数）を利用可能<br>**サーバ未接続時**: ローカル起動中の `DbEmulator` がドライバを自動シミュレート |
| **対応ライセンス** | `DBAddIn_InfluxDB.License`（未配置時は 10 分間試用モード） |

---

## 🔗 DBAddIn データベース別アドオン・ラインナップ

| フェーズ | アドオン名 | 対象データベース | ページ |
| :---: | :--- | :--- | :---: |
| **Phase 1** | **`DBAddIn_SQLite`** | SQLite（WAL モード） | [詳細を見る](https://github.com/Monaca-App/DBAddIn_SQLite) |
| **Phase 1** | **`DBAddIn_SqlServer`** | SQL Server / Express / LocalDB | [詳細を見る](https://github.com/Monaca-App/DBAddIn_SqlServer) |
| **Phase 1** | **`DBAddIn_PostgreSQL`** | PostgreSQL（＋ TimescaleDB） | [詳細を見る](https://github.com/Monaca-App/DBAddIn_PostgreSQL) |
| **Phase 1** | **`DBAddIn_ODBC`** | 汎用 ODBC（Db2 / HANA / 独自 DB） | [詳細を見る](https://github.com/Monaca-App/DBAddIn_ODBC) |
| **Phase 2** | **`DBAddIn_MySQL`** | MySQL / MariaDB | [詳細を見る](https://github.com/Monaca-App/DBAddIn_MySQL) |
| **Phase 2** | **`DBAddIn_Oracle`** | Oracle Database（マネージド単体） | [詳細を見る](https://github.com/Monaca-App/DBAddIn_Oracle) |
| **Phase 2** | **`DBAddIn_Access`** | Microsoft Access（`.accdb` / `.mdb`） | [詳細を見る](https://github.com/Monaca-App/DBAddIn_Access) |
| **Phase 3** | **`DBAddIn_DuckDB`** | DuckDB（大量波形・Parquet 高速集計） | [詳細を見る](https://github.com/Monaca-App/DBAddIn_DuckDB) |
| **Phase 3** | **`DBAddIn_InfluxDB`** *(本ページ)* | InfluxDB（時系列ロギング・Grafana 連携） | 本ページ |

---

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/DBAddIn_InfluxDB/raw/main/Setup/DBAddIn_InfluxDB_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`DBAddIn_InfluxDB_Setup.zip`](https://github.com/Monaca-App/DBAddIn_InfluxDB/raw/main/Setup/DBAddIn_InfluxDB_Setup.zip)）が直接ダウンロードされます。展開後、`DbAnalysis.InfluxDB\setup.exe`（または `DbAnalysis.InfluxDB.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[DBAddIn 本体](https://github.com/Monaca-App/DBAddIn)** （`DB.Setup` および `DBAddIn.Setup`）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/DBAddIn_InfluxDB_Setup.zip`](https://github.com/Monaca-App/DBAddIn_InfluxDB/raw/main/Setup/DBAddIn_InfluxDB_Setup.zip)（収録内容: `DbAnalysis.InfluxDB/setup.exe`, `DbAnalysis.InfluxDB/DbAnalysis.InfluxDB.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **DB** をすべて終了します。
2. ダウンロードした **`DBAddIn_InfluxDB_Setup.zip`** を展開し、 **`DbAnalysis.InfluxDB/`** フォルダ内の **`setup.exe`** （または **`DbAnalysis.InfluxDB.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。Windows SmartScreen の警告が表示された場合は、「詳細情報」→「実行」をクリックして続行してください。
   * ※ 拡張 DLL は `C:\Program Files (x86)\Monaca_App_Store\Monaca Common\` へ、サンプル資材は `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\DBAddIn\Analytics\InfluxDB\` へ配置されます。
3. インストール完了後、Excel（または `DB.exe`）を起動し、接続先 DB 種別から **InfluxDB** が選択できることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」から **`Monaca DbAnalysis.InfluxDB`** を選択してアンインストールしてください。

---

## 💳 ライセンス・購入プラン（DBAddIn_InfluxDB）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`DBAddIn`）・`DB.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥49,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_influxdb) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥4,400** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_influxdb) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥1,500** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_influxdb) |

* ※ **ライセンスファイル名**: `DBAddIn_InfluxDB.License`
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\DBAddIn_InfluxDB.License`（または `%USERPROFILE%\Desktop\Monaca\DBAddIn_InfluxDB.License`、`DbEmulator` と共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ。ご購入前の `whoami` 確認手順は [DBAddIn 本体 README](https://github.com/Monaca-App/DBAddIn) をご参照ください）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [DBAddIn - Excel データベース連携・トレーサビリティアドイン](https://github.com/Monaca-App/DBAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
