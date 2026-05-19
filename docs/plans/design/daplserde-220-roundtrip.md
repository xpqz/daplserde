# Plan: `daplserde` — Go roundtrip for Dyalog APL `220⌶` serialised arrays

## Problem

Dyalog APL's `220⌶` system function serialises arrays into a vector of signed bytes that can be written to files, sent over the wire, or compressed via `219⌶`, and later deserialised back into an array. There is no Go-side equivalent: tools written in Go that need to consume or produce these byte vectors today have to shell out to a Dyalog interpreter or hand-roll an ad hoc parser. The goal of `daplserde` is to provide a small, dependency-free Go library plus a CLI driver that round-trips the format byte-for-byte for the array shapes and types that real workloads use (numeric and character data, any rank, including nested arrays), and refuses cleanly on the parts of the format that are deliberately out of scope.

## Out of scope

- The companion `219⌶` compression layer. Inputs are expected to be the raw output of `1(220⌶)`, not `1(219⌶) 1(220⌶)`.
- `⎕OR` payloads, function source, classes, and other code objects. These are version-coupled by design (see the Interoperability docs: "Array is from a later version of APL"), and supporting them would tie the library to a specific Dyalog version.
- Namespace serialisation (the case described under "Serialising Namespaces") including ref-to-`#` and ref-to-`⎕SE` semantics.
- Complex (`1289`) and 128-bit Decimal (`1287`) numeric types in the first deliverable; the type codes are recognised and produce a typed error.
- Classic-edition character types where they diverge from Unicode-edition codes (`82` vs `80`).
- Driving a live Dyalog interpreter from CI. Fixtures are generated once from a Dyalog session and committed under `testdata/`.
- A streaming API. The full byte vector is held in memory; `220⌶` itself is also a whole-array operation, so this matches the source semantics.

## Approach

The library exposes a single typed `Array` Go value plus `Marshal(Array) ([]byte, error)` and `Unmarshal([]byte) (Array, error)`. `Array` carries an explicit `⎕DR` type code, an `int` shape vector, and a typed payload chosen from a closed set of variants (one per supported `⎕DR` code: boolean, 8/16/32-bit signed int, 64-bit float, 8/16/32-bit character, pointer-to-nested). This preserves the distinctions Dyalog itself preserves: an `int16` vector and an `int32` vector with the same values are not byte-identical in the wire format, so the Go representation must keep them apart. A single `[]interface{}` flat representation was rejected because it would collapse those distinctions and make byte-identical roundtrip impossible.

The wire format is reverse-engineered against golden fixtures generated from a Dyalog interpreter and committed under `daplserde/testdata/`. The documented `'ab'` example (`¯33 ¯108 5 0 0 0 31 39 0 0 2 0 0 0 97 98 0 0`) is the seed: a two-byte magic header (`0xDF 0x94`), little-endian `uint32` header fields covering type, version, and element count, then the payload followed by zero padding to a 4-byte boundary. Each subsequent fixture extends one dimension of variation (rank, type, nesting) so the diff against an already-decoded fixture localises the new format bits. A short Dyalog script under `scripts/gen-fixtures.apl` regenerates the corpus; contributors with access to a Dyalog interpreter can extend coverage, and CI consumes only the committed bytes. Driving a Dyalog interpreter in CI was rejected because of licence constraints and dev-container weight.

The CLI driver is a thin wrapper using only `flag` and `encoding/json` from the standard library, no third-party dependencies. Subcommands: `decode` (bytes → JSON description of the array), `encode` (JSON → bytes), `roundtrip` (bytes → bytes, exits non-zero if not byte-identical), `inspect` (bytes → human-readable summary including type, shape, and a payload preview). Bytes flow over stdin/stdout by default; `-in` and `-out` flags override. Cobra/Kong were rejected because the flag surface is tiny and stdlib `flag` keeps the binary small and the dependency tree empty.

Endianness is little-endian throughout. The leading two-byte magic and the type-tag field are validated up front; if either is wrong, decoding fails before any allocation. Unsupported type codes (Complex 1289, Decimal 1287, ⎕OR-bearing pointers, version markers indicating a later interpreter) return a typed error (`*UnsupportedTypeError`) naming the offending code, so callers can branch on it without string-matching. A permissive "raw bytes passthrough" fallback was rejected because it makes roundtrip equality meaningless and hides format drift the moment it appears.

## Touchpoints

- `go.mod` — new module `github.com/dyalog/daplserde` (or equivalent path; final import path TBD on first cycle), Go 1.22+, no dependencies.
- `daplserde/array.go` — `Array` struct, `Type` constants mirroring `⎕DR` codes, payload variants.
- `daplserde/decode.go` — `Unmarshal([]byte) (Array, error)` and per-type decoders.
- `daplserde/encode.go` — `Marshal(Array) ([]byte, error)` and per-type encoders.
- `daplserde/format.go` — magic bytes, header layout constants, padding rules.
- `daplserde/errors.go` — typed errors (`UnsupportedTypeError`, `MalformedError`).
- `daplserde/*_test.go` — unit and roundtrip tests per type code.
- `daplserde/testdata/` — committed binary fixtures plus a `manifest.json` describing the expected decoded shape and type of each.
- `cmd/daplserde/main.go` — CLI entry point and subcommand dispatch.
- `cmd/daplserde/decode.go`, `encode.go`, `roundtrip.go`, `inspect.go` — one file per subcommand.
- `cmd/daplserde/*_test.go` — CLI integration tests exercising each subcommand against fixtures.
- `scripts/gen-fixtures.apl` — Dyalog script that emits the contents of `testdata/`; documented in a top-level `daplserde/README.md` but not invoked by CI.

## Test strategy

Three layers:

- **Unit tests** (`daplserde/*_test.go`) cover each `⎕DR` type code in isolation: smallest valid input, an empty case, a multi-element case, and a malformed case that must return a typed error. Level: unit.
- **Golden roundtrip tests** drive `Unmarshal` then `Marshal` against every file in `testdata/` and assert byte equality with the original. The `manifest.json` adds a second assertion: the decoded `Array` matches the expected shape and type recorded in the manifest. Level: integration within the library.
- **CLI integration tests** (`cmd/daplserde/*_test.go`) build the binary via `go test`'s `os/exec` and run each subcommand against the same fixtures, asserting stdout bytes and exit codes. Level: end-to-end.

Explicitly not tested:

- Output from a live Dyalog interpreter beyond the committed fixtures. Coverage grows by adding fixtures, not by spinning up Dyalog in CI.
- `⎕OR`, code, namespace, complex, and decimal payloads. Their type codes appear in negative tests that assert `UnsupportedTypeError`, but no positive decode path exists.
- Behaviour under 32-bit interpreters. The library decodes what the fixtures contain; if a 32-bit fixture is added later and the format diverges, that becomes a follow-up.

## Work breakdown

Each item is independently shippable, mapped to verifiable test outcomes, and sized for one red/green cycle.

1. **Module bootstrap and the documented example decodes.** `go mod init`, project layout, and `Unmarshal` of the 18-byte `'ab'` fixture from the docs returns an `Array{Type: Char8, Shape: []int{2}, Payload: "ab"}`. Encoding the same `Array` produces those 18 bytes exactly. No other types yet; everything else returns `UnsupportedTypeError`.
2. **8-bit character vectors of arbitrary length roundtrip.** Empty (`shape=[0]`), length-1, length-N, including a fixture whose payload requires non-trivial padding. Byte-identical roundtrip on all fixtures.
3. **Boolean and signed-integer vectors roundtrip.** Type codes `11`, `83`, `163`, `323`. Each width has at least three fixtures (empty, single, multi-element). Sign-extension and bit-packing for booleans verified against fixtures.
4. **64-bit float vectors roundtrip.** Type code `645`. Fixtures include `0`, negative, subnormal, and a NaN payload to confirm bit-for-bit preservation (not just numeric equality).
5. **16-bit and 32-bit character vectors roundtrip.** Type codes `160` and `320`. Fixtures include non-ASCII codepoints to exercise width-specific encoding.
6. **Non-vector shapes roundtrip for all simple types.** Scalars (rank 0), matrices (rank 2), and a rank-4 array. Reuses the simple-type encoders; the new surface is the shape header.
7. **Empty arrays with non-trivial prototype roundtrip.** An empty character vector, an empty integer matrix, and an empty nested vector. Fixture-driven; the format detail to discover is whether empties carry a prototype byte.
8. **Nested arrays roundtrip.** Pointer type `326`. Fixtures include a vector of two character vectors of different lengths, and a 2x2 matrix of mixed-type subarrays. Recursive decoder; encoder emits subarrays in the order the decoder expects.
9. **CLI `decode` and `encode` subcommands.** Each reads stdin (or `-in`), writes stdout (or `-out`), produces stable JSON for `decode`, accepts the same JSON for `encode`. Integration tests run the binary against all fixtures.
10. **CLI `roundtrip` and `inspect` subcommands.** `roundtrip` exits 0 on byte-identical, non-zero with a diff summary on mismatch. `inspect` prints a human-readable line describing type, shape, and a payload preview, suitable for shell pipelines.

## Risks and open questions

- **The format is not fully documented in the published Dyalog reference.** Beyond the single 18-byte example, the byte layout is inferred from fixtures. If a fixture exercises a format bit that the inference got wrong, decoding looks fine but roundtripping fails. Mitigation: every cycle adds at least one fixture that varies a single dimension from an existing one, so wrong inferences surface quickly. Open: whether the magic header is exactly two bytes or four; the example is consistent with both readings.
- **Interpreter-version coupling.** The docs warn that arrays serialised in a later interpreter "may not be possible to deserialise" in an earlier one. The header almost certainly carries a version marker (the `9999` in the example is the strongest candidate). Open: when we see an unknown version, do we hard-fail or attempt best-effort? Plan default: hard-fail with the version in the error, callers can choose.
- **Pointer (`326`) width depends on the interpreter.** The `⎕DR` table notes `326` is "32-bit or 64-bit as appropriate". Fixtures must be tagged with the width they were produced under, and the decoder needs to know. Open: is the width recorded in the wire format itself, or only knowable out of band? If the latter, we add a decoder option.
- **Padding rules.** The documented fixture pads `'ab'` to a 4-byte boundary. Open: is the rule always 4-byte alignment, or does it depend on the payload type's width? Resolved by the empty-array and 64-bit-float fixtures in items 4 and 7.
- **Dyalog availability for fixture generation.** A contributor needs a Dyalog interpreter to extend `testdata/`. This is acceptable for a workshop-grade library but should be called out in `daplserde/README.md`. Not a blocker.
- **Final Go module import path.** `github.com/dyalog/daplserde` is a guess; the human owner needs to confirm the actual hosting location before cycle 1 commits `go.mod`. Decide before `/dyalog:issue`.
