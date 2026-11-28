# 米空軍のクラウド基盤「Cloud One」に侵入と報道、コントロールプレーンへのアクセスでアプリ更新が停止

- **日付**: 2026-11-28
- **出典**: [BleepingComputer](https://www.bleepingcomputer.com/news/security/us-air-force-cloud-platform-reportedly-hacked-in-latest-federal-breach/)
- **トピック**: [米空軍 Cloud One 侵害（2026年11月）](../topics/us-air-force-cloud-one-breach-2026.md)
- **分類**: 新規

## 概要

Reutersは11月27日、米空軍のクラウド基盤「Cloud One」がハッカーに侵入されたと報じた。未特定のソフトウェア脆弱性が悪用され、コントロールプレーンへのアクセスを許したとされる。Cloud One上のアプリ更新が止まり、移行プロジェクトも中断。機密データへの影響はないと伝えられている。

## 詳細

### 報じられている内容

- Cloud Oneは、米空軍の業務アプリケーションをホストする主力クラウド基盤（商用クラウド上に構築されたマルチテナントのホスティング／DevSecOps環境）
- 技術担当者がシステムアップグレードの作業中に悪意ある活動を発見
- 関係者によれば、攻撃者はソフトウェアの脆弱性を悪用して侵入し、**コントロールプレーン**へのアクセスを得た
- 一部ユーザーが管理者権限を喪失。Cloud One上のアプリの更新がブロックされ、修正を適用できない状態に
- レガシーアプリをCloud Oneへ移行する内部プロジェクトを一時停止
- 機密（classified）データは侵害されていないとされる
- NBC Newsは当局者が侵入を認めたと報道。時期や流出データは不明。空軍は個別の脆弱性についてコメントしていない

### AIツール「ARTEX」との関係

FBI、CIA、ODNI、財務省FinCENなど連邦機関の侵害が相次いでおり、CIAの事案ではオープンソースのAI攻撃ツール「ARTEX」が使われたとReutersが報じている。ただし、Cloud Oneの事案でARTEXやAIツールが使われたかは**不明**で、「使用された疑い」とする記事と「関連は示されていない」とする記事が混在している。

### 技術的な補足

- コントロールプレーン（テナント・権限・デプロイを管理する層）の侵害は、その上で動く全アプリケーションの完全性に関わる。権限の剥奪とデプロイ停止が同時に起きている点は、攻撃者がIAM／デプロイパイプラインを操作できた可能性を示唆する。
- Webアプリ運用者にとっての示唆は、PaaS／社内プラットフォームの管理面を「単一障害点」として扱い、管理API の露出最小化、ブレークグラス用の独立した管理経路、デプロイ成果物の署名検証、コントロールプレーン操作の独立監査ログを用意しておくこと。

### 留意点

情報の大半は匿名の関係者に基づくReuters報道の再配信であり、脆弱性・影響コンポーネント・初期侵入時期はいずれも特定されていない。

### 参考

- [BleepingComputer](https://www.bleepingcomputer.com/news/security/us-air-force-cloud-platform-reportedly-hacked-in-latest-federal-breach/)
- [SiliconANGLE](https://siliconangle.com/2026/11/27/hackers-reportedly-breach-key-us-air-force-cloud-platform/)
- [NBC News](https://nbcnews.com/news/us-news/hackers-attack-penetrate-air-forces-computing-platform-rcna611559)

---

## 関連記事

- なし
