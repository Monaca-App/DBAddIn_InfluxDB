# 拡張サンプルガイド：DbAnalysis.InfluxDB

## 概要
InfluxDB 時系列テレメトリ計測データ連携検証 を行うための専用サンプルです。

## 同梱ファイル
* `DB_InfluxDB.csv`: `DbAnalysis.InfluxDB` 向けシーケンス定義
* `DB_InfluxDB.demu.xml`: `DbEmulator` 読込用チャネル定義（ポート `18086` / プリセット `Factory_QC`）
* `DB_InfluxDB_Profile_Sample.xml`: 接続プロファイルサンプル（書き込み用 `Telemetry_InfluxDB_Prod` / 閲覧専用 `Telemetry_InfluxDB_RO`）
* `InfluxDB_NativeSql_Sample.csv`: `Db_NativeSql` によるプロバイダ固有 SQL サンプル

## 実行手順
1. `DbEmulator.exe` で `DB_InfluxDB.demu.xml` を読み込み、チャネルを開始します。
2. `DB.exe` または Excel の `DBAddIn` からプロファイル `Telemetry_InfluxDB_Prod` を選択して `DB_InfluxDB.csv` を実行します。
