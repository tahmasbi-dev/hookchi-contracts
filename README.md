# Hookchi service contracts

Shared protobuf contracts and generated Go code for all Hookchi services.
Every service imports the same module, so a contract has one source.

## Layout

- `proto/<service>/<version>/*.proto` is the source of truth.
- `gen/go/<service>/<version>` is the generated Go code. It is committed.

| Package | Service | Consumers |
|---|---|---|
| `notification.v1` | Notification Service | Tenant Service, other services |
| `audit.v1` | Audit Service | `hookchi-audit` publisher |
| `tenant.v1` | Tenant Service | HTTP facade, `hookchi-authz`, internal services |
| `subscription.v1` | Subscription Service | Tenant Service (trial provisioning) |

`tenant.v1` carries the fixed `Role` and `MembershipStatus` enums. These enums
are communication values only. The role-to-permission policy lives in
`github.com/tahmasbi-dev/hookchi-authz`; do not put policy in protobuf.

`GetMembership` is the internal membership lookup. It returns `NOT_FOUND` when
the user is not a member. Callers must treat that as "no membership", not as an
infrastructure failure.

## Change a contract

1. Edit the `.proto` file in `proto/`.
2. Run `buf generate`. This needs `buf`, `protoc-gen-go` and
   `protoc-gen-go-grpc`.
3. Commit `proto/` and `gen/` together. CI runs `buf lint`, regenerates the
   code, and fails when the committed files differ.
4. Tag a release, for example `v0.3.0`, and update the services.

Before you push a contract change, run the compatibility check:

```bash
buf breaking --against '.git#branch=main'
```
