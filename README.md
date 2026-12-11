# Hookchi service contracts

Shared protobuf contracts and generated Go code for all Hookchi services.
Every service imports the same module, so a contract has one source.

## Layout

- `proto/<service>/<version>/*.proto` is the source of truth.
- `gen/go/<service>/<version>` is the generated Go code. It is committed.

## Change a contract

1. Edit the `.proto` file in `proto/`.
2. Run `buf generate`. This needs `buf`, `protoc-gen-go` and
   `protoc-gen-go-grpc`.
3. Commit `proto/` and `gen/` together. CI runs `buf lint`, regenerates the
   code, and fails when the committed files differ.
4. Tag a release, for example `v0.2.0`, and update the services.
