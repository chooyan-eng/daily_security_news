# SAPがセキュリティインシデントを認める ― 従業員の認証トークン窃取でGitHub上のソースコードが複製・改変と報道

- **日付**: 2026-11-28
- **出典**: [SecurityWeek](https://www.securityweek.com/sap-confirms-cyberattack-source-code-reportedly-compromised/)
- **トピック**: [SAP GitHubソースコード侵害インシデント（2026年11月）](../topics/sap-github-source-code-incident-2026.md)
- **分類**: 新規

## 概要

SAPは11月26日夜、セキュリティインシデントを調査中であると認めた。独Der Spiegelは、攻撃者がSAP従業員の認証トークンを盗み、GitHub上のソースコードを複製・改変したと報じている。SAPは顧客の業務データへのアクセスの兆候はないとするが、トークン窃取やコード改変自体は認めていない。

## 詳細

### 判明していること

- SAPの声明（11月26日木曜夜）: インシデントを調査中。現時点で顧客の業務データに侵入された兆候はない
- Der Spiegel報道（内部関係者情報）
  - 攻撃者がSAP従業員の認証トークンを窃取
  - それを使いGitHub上のソースコードを複製・改変
  - 社内では「Project Granite」のコードネームで対応
  - 署名鍵の交換、GitHubへのアクセス制限、自動化された開発処理（CI/CD）の停止を実施
- 不明点: 影響を受けたリポジトリ・プロジェクト、プロプライエタリコードへのアクセス有無、侵入起点。改変されたコードが顧客向け出荷物に混入したとの報道はない
- 一部メディアは「複数のプライベートリポジトリがクローンされた」「AIツールが関与」と伝えるが、他の報道やSAPの確認はなく未検証

### 技術的な補足

- 11月は1Password（従業員GitHubアカウント乗っ取り→バックエンドへ悪性コードをプッシュ→顧客メタデータ流出、11月25日公表）など、**開発者アカウント／トークンを起点にソースコード管理とCI/CDを経由する侵害**が続いている。
- 「複製」だけでなく「改変」が報じられている点が重要で、ビルド成果物への混入＝サプライチェーン攻撃の可能性を排除するために署名鍵のローテーションとパイプライン停止が行われたとみられる。
- 開発組織としての対策: PAT／OAuthトークンの短寿命化とfine-grained化、SSO必須化とIP許可リスト、ブランチ保護と必須レビュー（管理者バイパス禁止）、署名付きコミットの強制、ビルドの来歴証明（SLSA provenance）、監査ログの異常クローン検知。
- SAP製品の利用者は、現時点で具体的な対応指示は出ていないが、今後のSAP Security Notesと配布物の署名検証に関する案内を注視する必要がある。

### 留意点

中心となる情報は匿名の内部関係者に基づく報道であり、SAPが公式に認めているのは「インシデントの調査中」「顧客業務データへの侵入の兆候なし」の2点に留まる。

### 参考

- [SecurityWeek](https://www.securityweek.com/sap-confirms-cyberattack-source-code-reportedly-compromised/)
- [The Next Web](https://thenextweb.com/news/sap-security-incident-github-breach)
- [Techzine](https://www.techzine.eu/news/security/146116/sap-hit-by-hack-source-code-modified/)
- [Help Net Security（1Password事案）](https://www.helpnetsecurity.com/2026/11/26/1password-breach-github-customer-records/)

---

## 関連記事

- なし
