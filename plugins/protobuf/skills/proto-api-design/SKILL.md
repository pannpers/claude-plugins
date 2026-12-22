---
name: proto-api-design
description: >-
  gRPC and Connect API design along Google's AIPs: which AIP covers which change, and when the repository's convention wins. Use it when you add or change a service, rpc, request or response message in a .proto file, or review one.
---

# Protocol Buffers API design

The repository's own API conventions win over the AIPs, on purpose: one consistent API is easier to use than one that follows AIP in some services only. Read its naming guide and two existing services first.

## Read the AIP, not a summary

AIPs change over time; each page has a changelog. Fetch the one you need:

```bash
curl -sL https://raw.githubusercontent.com/aip-dev/google.aip.dev/master/aip/general/0132.md   # four digits, zero-padded
```

| The change | AIPs |
|---|---|
| Resource names and the resource each service owns | 121, 122, 123 |
| Get, List, Create, Update, Delete | 131, 132, 133, 134, 135 |
| Custom methods (`:cancel`, `:publish`) | 136 |
| Field names, time and duration fields | 140, 142 |
| Enums | 126 |
| Pagination | 158 |
| Filtering and ordering | 160, 132 |
| Partial update with a field mask | 134, 161 |
| Field behavior (required, output only, immutable) | 203 |
| Long-running operations | 151 |
| Batch methods | 231 to 235 |

## Decisions

- **Model resources, then methods.** Use a standard method where one fits, and a custom method only for an action that is not create, read, update or delete. A method for each screen of a client produces an API nobody else can reuse.
- **Lists that can grow** take `page_size` and `page_token` from the start; adding pagination later breaks every client that assumed one page.
- **Updates of some fields** take a `FieldMask`, so that a client that does not know a newer field does not erase it.
- **Comments**: every service, rpc, message, field and enum value says what it means to a client, with units and limits. Generated client docs are built from them.

For changes to existing messages, also follow the `proto-schema-toolchain` skill.
