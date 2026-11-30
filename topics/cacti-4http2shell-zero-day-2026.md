# Cacti「4HTTP2SHELL」ゼロデイ（ゲストアクセス経由の未認証RCE、2026年11月）

## 概要

Cacti Core 1.2.31のゼロデイ「4HTTP2SHELL」（別名4HTTP2ROOT、CVE未採番）。ゲストプロファイル設定の格納型二次SQLインジェクションからポーラー設定を書き換え、4回のHTTPリクエストで未認証コマンド実行に至る。ゲストアクセス有効が前提。2026-11-26にPoC公開、11-27からwatchTowrが悪用を観測。

## タイムライン

- [2026-11-30 Cactiのゼロデイ「4HTTP2SHELL」、PoC公開翌日から悪用を観測](../articles/2026-11-30-cacti-4http2shell-zero-day-exploited.md)
