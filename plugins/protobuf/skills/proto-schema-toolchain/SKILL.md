---
name: proto-schema-toolchain
description: >-
  Safe Protocol Buffers schema changes and the buf toolchain. Use it when you add, remove, rename or retype a field, write protovalidate rules, edit buf.yaml or buf.gen.yaml, or fix buf lint, format or breaking failures.
---

# Protocol Buffers schemas and buf

The repository's own rules (`AGENTS.md`, `buf.yaml`, `buf.gen.yaml`, the CI workflow that runs buf) win over this skill. Check first whether code generation runs locally or only in CI.

## Read the source of truth

```bash
# Language guide: field numbers, compatible type changes, presence
curl -sL https://raw.githubusercontent.com/protocolbuffers/protocolbuffers.github.io/main/content/programming-guides/proto3.md
# Every protovalidate rule, with its documentation
curl -sL https://raw.githubusercontent.com/bufbuild/protovalidate/main/proto/protovalidate/buf/validate/validate.proto
# The buf rules this buf version knows, with categories and defaults
buf config ls-lint-rules --version v2
buf config ls-breaking-rules --version v2
```

buf's rule names and categories change between buf versions, so list them with the installed buf instead of relying on a remembered list.

## Changing a schema

- **Removing a field**: `reserved` both its number and its name.
- **Changing a type** is safe only between types the language guide lists as compatible; anything else needs a new field.
- **Renaming** keeps the binary format but breaks JSON and generated code.
- **Generated plugins**: check that a remote plugin exists and its versions (`buf registry plugin info <name>`), and generate with the same major version of the runtime library that the consuming code uses.

## Validation rules

- Use the built-in rules (`string.email`, `string.uuid`, `string.uri`) instead of a regular expression, and CEL (`option (buf.validate.message).cel`) for rules that compare fields.
- Give every string a `max_len`.
- To skip validation on an unset optional field, use `ignore = IGNORE_IF_ZERO_VALUE`; older names such as `IGNORE_IF_UNPOPULATED` are removed.
- Adding or tightening a rule can reject requests that were valid before: treat it as a breaking change.

## Verify before you hand over

Run the repository's targets, otherwise `buf format -d --exit-code`, `buf lint` and `buf breaking --against '.git#branch=main'`. When `buf breaking` fails on purpose, say so and follow the repository's process instead of changing the check.
