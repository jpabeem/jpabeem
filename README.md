### jpabeem

<details>
<summary>Public vulnerability credits</summary>

#### CVEs

| Advisory | Project | Summary | Severity |
| --- | --- | --- | --- |
| [CVE-2026-161320](https://www.cve.org/CVERecord?id=CVE-2026-161320)<br>[GHSA-4f2g-8g52-xpr2](https://github.com/advisories/GHSA-4f2g-8g52-xpr2) | node-forge | basicConstraints bypass via duplicate extensions in verifyCertificateChain() (≤ 1.4.4, fixed 1.4.5) | High (GHSA credit) |
| [CVE-2026-138048](https://www.cve.org/CVERecord?id=CVE-2026-138048) | ntfy | SSRF via Web Push endpoint allow-list bypass (&lt; 2.38.3, fixed 2.38.3) | Moderate |

#### GitHub Security Advisories

| Advisory | Project | Summary | Severity |
| --- | --- | --- | --- |
| [GHSA-85q4-xhmq-ghr6](https://github.com/prest/prest/security/advisories/GHSA-85q4-xhmq-ghr6) | pREST | CRUDHandler.Update / Delete bypass per-field read ACL on WHERE and `_or` filters | High |
| [GHSA-x4jm-m4h7-2vr9](https://github.com/prest/prest/security/advisories/GHSA-x4jm-m4h7-2vr9) | pREST | Field-level read ACL bypass via filter-key parsing mismatch | High |
| [GHSA-49cx-fj3h-84qf](https://github.com/linkml/linkml/security/advisories/GHSA-49cx-fj3h-84qf) | LinkML | Generated Pydantic/Python models place schema text in Python code position, so a third-party schema executes when the generated model is imported or compiled | High |
| [GHSA-6746-jjxj-w8mv](https://github.com/openbao/openbao/security/advisories/GHSA-6746-jjxj-w8mv) | OpenBao | Canonicalization of path and parameters leads to control bypasses | High |
| [GHSA-8rmv-4f4p-v9jg](https://github.com/Sync-in/server/security/advisories/GHSA-8rmv-4f4p-v9jg) | Sync-in/server | Share update authorization bypass lets SHARE_OUTSIDE-only members grant anonymous write and delete access | High |
| [GHSA-pf8f-p36x-2cg8](https://github.com/Freika/dawarich/security/advisories/GHSA-pf8f-p36x-2cg8) | Dawarich | Family live updates could disclose locations inside Privacy Zones | Moderate |
| [GHSA-qf67-3jm6-mqvv](https://github.com/prest/prest/security/advisories/GHSA-qf67-3jm6-mqvv) | pREST | /show returns every column while describe filters by field ACL | Moderate |
| [GHSA-r53r-qpv5-9p7g](https://github.com/Sync-in/server/security/advisories/GHSA-r53r-qpv5-9p7g) | Sync-in/server | OIDC email fallback allows takeover of unlinked accounts via collation-equivalent addresses | Moderate |
| [GHSA-wfx5-p4q9-x8pj](https://github.com/Sync-in/server/security/advisories/GHSA-wfx5-p4q9-x8pj) | Sync-in/server | Insufficient overwrite authorization in COPY and desktop sync make operations | Moderate |

</details>
