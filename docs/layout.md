# Layout

```text
packages/fiat24/  @qntx/fiat24 — platform-neutral TypeScript SDK, layered
                  (abi, core, deployments, calls, events, chain, api,
                  flows), one subpath export per layer
data/             verified protocol ABIs (data/abis), the on-chain-verified
                  deployment table (data/deployments.json) and per-contract
                  provenance (data/SOURCE.md)
vectors/          shared test vectors produced by independent oracles
scripts/          repository tooling: gen.ts, version checks, API reports,
                  live-verify.ts (owner-run read-only live check, see
                  live-verify.md)
.github/          workflows, rulesets (protection as code), CODEOWNERS
```
