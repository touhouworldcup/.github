# 貢献の手順 / Contributing

この手順は`main`ブランチへのマージ時から適用します。 / These procedures take effect when merged into the `main` branch.

## 適用範囲 / Applicability

対象は`touhouworldcup` GitHub Organization配下の全リポジトリです。ただし、OSSライセンスで公開しているリポジトリは対象外で、そのリポジトリ自身のライセンス・貢献手順に従ってください。一部のファイル等だけがOSSの場合も、その部分への貢献に本CLAを要求しません。詳細は[適用範囲](SCOPE.md#2-covered-repositories)を参照してください。

These procedures cover all repositories owned by the `touhouworldcup` GitHub Organization, except repositories released under an open source license. Follow an excluded repository's own license and contribution rules. Contributions solely to open source portions are also exempt from this custom CLA. See the [scope rules](SCOPE.md#2-covered-repositories).

共通PRテンプレートが表示されても適用範囲は変わりません。対象外の場合は、本CLAとSign-offの欄を削除し、そのリポジトリ自身の手順に従ってください。

An inherited PR template does not change applicability. If excluded, remove this policy's CLA and sign-off sections and follow the repository's own procedures.

本手順の対象となるプロジェクトはtouhouworldcupの活動のために開発しています。対象部分には、団体外での一般利用を許諾していません。[利用条件](LICENSE.md)と[CLA](CLA.md)を確認してください。

Covered projects support the activities of touhouworldcup. General use of covered material outside the Association is not licensed by these policies. Read the [source code terms](LICENSE.md) and [CLA](CLA.md).

法的文書は英語です。以下の日本語は手続の案内と同意文の参考訳です。どちらの言語で同意する場合も、同じ英語版CLAを特定してください。

The legal documents are in English. Japanese wording below provides procedural guidance and a convenience translation of the consent statement. Consent in either language must identify the same English CLA.

## 1. 提出前の確認 / Before submitting

- 投稿・許諾の権限を確認してください。 / Confirm your authority to submit and license the work.
- 第三者素材の箇所・出典・ライセンスを明記してください。 / Identify third-party portions, sources, and licenses.
- 秘密情報・認証情報・公開権限のない個人情報を含めないでください。 / Do not include secrets, credentials, or personal information you cannot disclose.
- 調査・修正のための複製やローカル試験は利用条件の範囲で行えます。本番の認証情報は使用しないでください。 / Copying and local testing for investigation and fixes are permitted within the source code terms. Do not use production credentials.

## 2. CLAへの明示的な同意 / Express CLA consent

各PRで、提出者本人が次のいずれかの同意文を本文またはコメントに記入してください。版・固定URL・対象を埋め、未記入の文面やチェック欄だけを同意記録にしないでください。[PRテンプレート](PULL_REQUEST_TEMPLATE.md)も利用できます。

For each PR, the contributor must complete one of the following statements in the description or a comment. Fill in the version, permanent URL, and scope; an incomplete statement or a checkbox alone is not a consent record. A [PR template](PULL_REQUEST_TEMPLATE.md) is also available.

> 私は、touhouworldcupを相手方とする英語版CLA 第[版番号]版（固定URL: [コミットSHAを含むCLAのURL]）を読み、同意します。対象は[リポジトリURL、PR番号、対象コミットSHAの一覧または確定した範囲]です。この対象について、私が保有する権利の範囲でCLA所定の許諾を行う権限があることを確認します。第三者の権利がある部分とその条件は[なし／該当箇所・出典・条件]です。

> I have read and agree to the English CLA version [version] with touhouworldcup (permanent URL: [CLA URL containing its commit SHA]). This consent covers [repository URL, PR number, and specific commit SHAs or a defined range]. I confirm that I have authority to grant the rights specified in the CLA to the extent of the rights I hold in this material. Third-party portions and their terms are [none / portions, sources, and terms].

他人のコミットを含む場合は、各権利者の同意、代理権または必要な許諾を確認します。同意後にコミットを追加・変更した場合は、最終的な対象に合わせて同意を更新してください。

For other people's commits, verify each rights holder's consent, authority to act on their behalf, or the necessary permissions. Update consent to cover the final scope after adding or changing commits.

担当者は対象・権限・第三者素材を確認し、マージ前に次の受諾記録をいずれかの言語で残します。

An authorized representative verifies scope, authority, and third-party material, then records acceptance in either language before merging:

> 本団体の権限ある担当者として、英語版CLA 第[版番号]版に基づく[対象コミットSHA]の貢献を受諾します。同意記録: [URL]。担当者: [氏名または管理台帳上の識別子]。

> As an authorized representative of the Association, I accept the Contribution identified by [commit SHAs] under the English CLA version [version]. Consent record: [URL]. Representative: [name or identifier in the Association's register].

同意・受諾記録、適用CLA本文、対象SHAを団体管理の台帳に保存します。本人・代理権は必要に応じて非公開で確認し、不要な個人情報を公開させません。

Keep consent, acceptance, the applicable CLA text, and covered SHAs in an Association-controlled register. Verify identity and agency privately where necessary; do not request unnecessary public personal information.

## 3. Sign-off / Commit sign-off

各コミットに、投稿者の確認記録としてSigned-off-byを付けてください。 / Add a Signed-off-by line to each commit as a record of the contributor's confirmation.

```sh
git commit -s
```

Sign-offは暗号学的な署名ではなく、単独ではDCOの証明やCLAへの同意の代わりになりません。CLA同意は前項で別に記録します。

Sign-off is not a cryptographic signature. On its own it is neither a DCO certification nor a substitute for express CLA consent under these procedures. Record CLA consent separately as above.

付け忘れた場合は、本人が履歴を修正するか、対象コミットを特定した確認コメントを残してください。担当者は例外理由を記録します。他人の記録を無断で付けたり、記載済みとみなしたりしません。公開履歴の変更は担当者と調整してください。

If omitted, the contributor must amend the history or post a confirmation identifying the commits, with the representative recording the exception. Do not add another person's confirmation without authorization or presume a missing line exists. Coordinate changes to published history with maintainers.

## 4. マージ前の確認 / Before merging

- CLAの版・当事者・対象と各権利者の同意・受諾が揃っている。 / Verify the CLA version, parties, scope, and each necessary consent and acceptance.
- 最終内容と同意対象が対応している。 / Match the final changes to the consent scope.
- 第三者素材の条件が団体の利用・公開と両立する。 / Check that third-party terms permit the Association's use and publication.
- Sign-offまたは本人確認と例外記録がある。 / Check sign-offs or contributor confirmations with exception records.
- リポジトリ所定のレビュー・動作確認が完了している。 / Complete repository-specific reviews and verification.

権利関係が未解決の貢献はマージしません。既存コードは文書掲載だけで同意済みと扱わず、別途棚卸しと同意取得を行います。

Do not merge contributions with unresolved rights issues. Publishing these documents does not establish consent for existing code; inventory and obtain consent separately.

## 5. 相談窓口 / Contact

各開催年の公式案内で発行されるURLから、その年の公式Discordに参加し、運営担当者へ連絡してください。機密情報や個人情報は公開投稿せず、非公開で相談できる方法を担当者に確認してください。

Join the relevant year's official Discord using the invitation URL published in that year's official event announcements, and contact the event organizers. For confidential or personal information, ask an organizer for a private conversation rather than posting publicly. See [contact details](SCOPE.md#3-contact).

退会後も成立済みのCLAに基づく団体の利用は継続します。権利侵害・個人情報等の問題は、退会の有無にかかわらず受け付けます。

The Association's use under an established CLA continues after departure. Reports of infringement, personal information, or similar concerns are accepted regardless of membership status.
