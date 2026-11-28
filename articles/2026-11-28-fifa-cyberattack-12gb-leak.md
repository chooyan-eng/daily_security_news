# FIFAがサイバー攻撃を認める ―「Handsome Boy Hacking Club」がMicrosoft環境から12.2GBを窃取と主張

- **日付**: 2026-11-28
- **出典**: [Security Affairs](https://securityaffairs.com/204100/data-breach/fifa-confirms-a-cyberattack-hackers-claim-12-gb-of-internal-files.html)
- **トピック**: [FIFA サイバー攻撃・内部文書流出事案（2026年11月）](../topics/fifa-cyberattack-2026.md)
- **分類**: 新規

## 概要

FIFAは、第三者が「限定的な個人情報および業務情報」に不正アクセスした犯罪的サイバー攻撃を認めた。攻撃グループ「Handsome Boy Hacking Club」は、恐喝交渉の決裂後にFIFAのMicrosoft環境から得たとする12.2GBのアーカイブを公開。職員になりすますソーシャルエンジニアリングが使われたと報じられている。

## 詳細

### FIFAが認めた内容

- 権限のない第三者が「限定的な個人情報および業務情報」にアクセス
- 法執行機関を含む関係当局と連携中
- 侵入時期や技術的詳細は非公表

### 攻撃者側の主張（未検証）

- グループ名: Handsome Boy Hacking Club
- X上でFIFAのファイルとするスクリーンショットを公開。その後「恐喝交渉が決裂した」としてサイバー犯罪フォーラムに12.2GBのアーカイブを投稿
- データはFIFAのMicrosoft環境（Microsoft 365／SharePoint等とみられる）から取得したと主張
- 身分証・入国関連書類、役員情報、財務記録、法務文書、ガバナンス関連文書などを含むとし、211の加盟協会に影響すると主張
- 一方、関係者筋の話として影響は全データの0.1%未満とする報道もある（二次情報）

### 手口

The Athleticが伝えたFIFA関係者の話では、攻撃者は職員になりすました（ヘルプデスク等へのソーシャルエンジニアリングとみられる）。

### 技術的な補足

- 脆弱性悪用ではなく、**なりすましによる認証リセット／MFA再登録**でクラウドテナントに入り、SharePoint/OneDriveから文書を一括取得して恐喝するという、近年のデータ恐喝グループの定番パターンに合致する。
- 対策はヘルプデスクの本人確認手順の厳格化（コールバック、上長承認、対面／ビデオ確認）、フィッシング耐性MFA（FIDO2）、条件付きアクセス、SharePointの大量ダウンロード検知、機微文書へのラベル／DLP適用。
- 過去にW杯便乗フィッシングが多発しており、流出した身分証・協会関係者情報が二次的ななりすましに使われる懸念がある。

### 留意点

12.2GBという規模や文書の内訳は攻撃者の主張であり、FIFAは確認していない。

### 参考

- [Security Affairs](https://securityaffairs.com/204100/data-breach/fifa-confirms-a-cyberattack-hackers-claim-12-gb-of-internal-files.html)
- [technology.org](https://www.technology.org/2026/11/27/fifa-data-breach-handsome-boy-hacking-club-12-2-gb-microsoft/)
- [IBTimes UK](https://www.ibtimes.co.uk/fifa-confirms-cyberattack-limited-data-access-1835098)

---

## 関連記事

- なし
