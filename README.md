# constitution

Constitution, ABAC rules and the phase map from Genesis to Expansion.

| | |
|---|---|
| Sector | Governance |
| Kind | governance |
| Default project type | `policy-change` |
| Risk tier | critical |
| Physical impact | no |

## Systems in this repository

- `governance.constitution`: Constitution
- `governance.abac-policy`: ABAC policy
- `governance.phase-map`: Phase map

## What every pull request here must pass

- RBAC (policy-change)
- Legal review (policy-change)
- Shareholder vote (policy-change)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/constitution/security/advisories/new), never to an issue.
