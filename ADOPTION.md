# Implementation Notes and Legal Rationale

These documents support public contributions while securing the Association's continued use of its software. Policies take effect when merged into the `main` branch; individual CLAs are formed through the consent and acceptance procedure in CLA.md. Merely merging the policies does not obtain contributors' consent or relicense existing material.

The documents do not guarantee legal enforceability. Legal review should address the Association's legal identity, rights administration, and cross-border enforceability in the jurisdictions relevant to its operations and contributors. Complete the remaining organization-specific placeholders before merging.

## Design choices

| Document | Purpose |
| --- | --- |
| [SCOPE.md](SCOPE.md) | Identify touhouworldcup, the organization-wide scope and OSS exclusions, and annual Discord contact arrangements. |
| [LICENSE.md](LICENSE.md) | Permit viewing and contribution work without granting general use outside the Association. |
| [CLA.md](CLA.md) | Grant the Association continued use and limited sublicensing rights. |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Record express consent, identify contributions, and record acceptance. |
| [GOVERNANCE.md](GOVERNANCE.md) | Establish collective decisions and administration for deletion, transfers, and continuity. |
| [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md) | Provide bilingual submission guidance and fields for recording consent. |

The arrangement uses a non-exclusive license rather than a copyright assignment. Contributors may independently reuse code in which they hold the necessary rights. Restricting contributors' own reuse or centralizing copyright ownership would require a different arrangement.

The legal and governance documents are written in English. Japanese text in contribution instructions and the PR template is provided for convenience; it does not create an alternative version of the CLA. Consent may be recorded in either language using the provided wording and must identify the same English CLA version.

## International legal framework and primary sources

The Association has international membership. These documents do not assume that Japanese law alone governs every contributor, work, or dispute. English is the drafting language, not a choice of jurisdiction. A worldwide license and a contractual choice of law address different questions. This version deliberately makes no contractual designation of governing law or dispute forum; this is not an unfilled placeholder.

- **Copyright protection is territorial.** Article 5 of the [Berne Convention, reproduced in WIPO's treaty publication](https://www.wipo.int/edocs/pubdocs/en/wipo_pub_226.pdf) addresses national treatment and protection in countries where protection is claimed. It does not create one worldwide contract law or make every license term uniformly enforceable. The CLA describes licensed acts directly, including adaptation and exploitation of derivative works, rather than relying on one country's article numbers.
- **Moral rights are separate from economic rights.** Article 6bis of the same [Berne Convention text](https://www.wipo.int/edocs/pubdocs/en/wipo_pub_226.pdf) recognizes authorship and integrity interests independently of economic rights. Local rules govern the effectiveness of consent and non-assertion undertakings. The CLA limits both to what applicable law permits and does not promise that moral rights disappear.
- **Choosing contract law does not displace all local rules.** For proceedings within its scope, Articles 3 and 9 of the EU [Rome I Regulation](https://eur-lex.europa.eu/legal-content/en/ALL/?uri=CELEX%3A32008R0593) illustrate party choice of contract law and limits arising from mandatory provisions. This is a regional example, not a rule asserted to govern all members worldwide. Contract law, copyright questions, legal capacity, organizational status, and court jurisdiction must be considered separately.
- **Public hosting entails platform permissions.** Section D of the [GitHub Terms of Service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) addresses rights granted to GitHub and other users. The terms accommodate those permissions rather than promising to prohibit all third-party copying.
- **Public visibility does not by itself provide an open source license.** GitHub's [repository licensing guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) explains licensing and the ability to view and fork public repositories. The proposed terms separately permit contribution work and withhold general operational use.

The non-revocation clause expresses the intended contractual arrangement, subject to mandatory termination and other non-excludable rights. None of these sources guarantees that it, the moral-rights undertaking, or the disclaimer is enforceable identically worldwide. Governance rules and Organization settings also do not settle the Association's legal status in every jurisdiction or prevent every unilateral technical action.

## Established-project precedents and the selected approach

| Source | Governing-law provision in the reviewed document | Relevance |
| --- | --- | --- |
| [Linux kernel contribution guide](https://docs.kernel.org/process/submitting-patches.html#sign-your-work-the-developer-s-certificate-of-origin) and [DCO 1.1](https://developercertificate.org/) | No express designation in the DCO. | A precedent for not selecting a jurisdiction in the contribution instrument; the DCO is not a substitute for this Association's license grant. |
| [Apache ICLA 2.2](https://www.apache.org/licenses/icla.pdf) | No express governing-law or exclusive-forum designation. | A CLA precedent for omitting those designations. |
| [Canonical individual CLA, Section 6.1](https://canonical.com/legal/contributors/agreement?type=individual) | Express choice of English law. | Shows that established projects also take a different approach; there is no single universal project standard. |

Following the Linux DCO and Apache ICLA on this specific point, CLA Section 7 does not designate a governing law or forum. Applicable law and a competent court must instead be determined under the relevant legal rules if a dispute arises. These observations concern the reviewed contribution documents, not every contract, policy, or legal relationship of those organizations.

Practical disadvantages of this choice include uncertainty about applicable contract law and where proceedings may be brought, the cost of analyzing those questions, and potentially different treatment of non-revocation, moral rights, legal capacity, and remedies across disputes. A specific choice-of-law or forum clause could improve predictability but would not eliminate mandatory local rules or guarantee enforcement abroad.

The Association's restricted-use model also differs materially from these projects' open source arrangements. The DCO assumes submission under an open source license; it is not suitable as the sole instrument here. Apache's ICLA grants rights to downstream recipients as well as the Foundation, which is broader than intended here. Only their absence of a governing-law designation is followed; their full licensing arrangements are not adopted, and their experience does not establish enforceability of this custom CLA.

The remaining legal-party issue is independent of this choice: a volunteer association still needs an identified contractual counterparty and valid authority to hold and administer the licensed rights. If the Association later chooses a governing law or forum, that is a contractual revision requiring consent under CLA Section 5, not a retroactive change by governance resolution alone.

## Organization-specific implementation details

- The Association is named touhouworldcup. Maintain its constitution, membership, representative, authority to act, and place of establishment or administration.
- A contact and response process for cross-border disputes. No governing law or exclusive forum is designated in this version; this is the selected approach, not a prerequisite awaiting completion.
- Contributor capacity, employer and co-author rights, and any necessary local consent or formality requirements.
- Legal identification of the unincorporated association and arrangements for holding and administering rights.
- Scope is all repositories owned by the `touhouworldcup` GitHub Organization, excluding open source repositories and portions as specified in SCOPE.md. Inventory current licenses, third-party material, and existing grants; document mixed-license boundaries.
- Authorized CLA representatives, consent register, and identity and agency verification procedures.
- Scope of Association activities and contractor work; whether services are offered to the public or client software is distributed. Distributed software needs separate terms permitting its intended use.
- Voting procedures, emergency measures, and dissolution arrangements.
- Versions and merge records establishing policy effective dates. Contact is through each event year's official Discord using that year's published invitation URL; keep the instructions current and support private inquiries.

The terms assume public hosting on GitHub and do not exclude rights granted by its terms. If all third-party copying must be prohibited, reconsider the publication model.

## GitHub default-file behavior and rollout

GitHub's [default community health file documentation](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) distinguishes default guidance from repository licensing.

| File in this public `.github` repository | GitHub behavior |
| --- | --- |
| CONTRIBUTING.md | Displayed as default contribution guidance where the destination has no corresponding file. |
| PULL_REQUEST_TEMPLATE.md | Used as a default template where the destination has no corresponding template. |
| LICENSE.md | Not inherited as a default license; each repository needs its own license file. |
| CLA.md, SCOPE.md, ADOPTION.md | Referenced policy documents, not automatically copied into other repositories. |

Default guidance and templates may be shown regardless of the destination repository's visibility. GitHub does not evaluate the OSS exclusions in SCOPE.md to decide whether to display them. They are not copied into destination repositories, clones, or packages.

For rollout:

1. In excluded OSS repositories, retain the OSS license and provide repository-specific CONTRIBUTING.md and a PR template where necessary to override organization defaults. A repository-specific contribution guide and a PR template are separate overrides; supplying one does not replace the other.
2. The shared guide and template place an explicit OSS exclusion before the restricted-use and custom CLA instructions. This communicates scope even where repository-specific overrides have not yet been installed; it does not prevent GitHub from displaying the defaults.
3. In covered repositories, place the applicable license file in the repository so that it accompanies clones and distributions. Provide stable references to the central CLA and scope documents, and adapt links when copying documents to another repository.
4. Confirm licensing rights and collect individual CLA consent as required. The display of an inherited file is neither a license replacement nor evidence of a contributor's consent.

These are rollout instructions; changes to this repository alone do not install overrides or license files in other repositories.

## Transition for existing code

1. Inventory rights holders, licenses, and contribution history for each repository.
2. Identify existing contributions to be covered by the CLA and obtain consent from the necessary rights holders.
3. Where consent is unavailable, assess continued use under existing permissions; replace or exclude material where necessary.
4. Identify portions covered by the new terms and portions retaining third-party or other existing licenses. New documents do not revoke previously granted third-party rights.
5. Apply the policies to the confirmed scope and record and review consent before merging contributions.

Publishing these files in this `.github` repository does not itself relicense every repository or obtain consent from all rights holders. Each covered repository must identify its scope and the applicable documents.
