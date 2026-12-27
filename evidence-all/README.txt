Beldex privacy token — PoC evidence bundle
Target commit: 51bdf7030 (Merge PR #245, feature-privacy-token)

Reproducible branches:
- https://github.com/SUHEKU831/beldex/tree/poc-mint-token-input         (structural layer)
- https://github.com/SUHEKU831/beldex/tree/poc-mint-token-full-crypto  (full crypto layer)

Files:
- before-fix-structural.log   state validator accepts mint/register with zyphora input
- before-fix-crypto.log       pre-fix verTokenProofs rejects only via ZY_sig count (no explicit rule)
- before-fix-full-crypto.log  DEFINITIVE: verTokenProofs accepts fully-signed mint+input
- after-fix-crypto.log        post-fix verTokenProofs rejects with explicit gate (structural PoC)
- after-fix-full-crypto.log   post-fix verTokenProofs rejects with explicit gate (full crypto PoC)
- after-fix-all.log           22/22 PASS on structural branch (no regression)
- after-fix-full-all.log      20/21 PASS on full-crypto branch; 1 FAIL = intentional before/after test
- beldex-mint-token-input-fix.patch   proposed fix (verTokenProofs + check_tx_outputs)
- working-diff-full.patch     full diff 51bdf7030..HEAD (tests + fix)
- git-log.txt / git-status.txt / git-branches.txt   repo state

Severity: Medium (confirmed end-to-end at unit level).
Fix gate reason: "register_privacy_token/mint_token must not spend a zyphora (token) input"
