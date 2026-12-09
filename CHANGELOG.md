# Changelog

All notable changes to `json-schema-engine` (the Python engine). The
format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [SemVer](https://semver.org/) with the 0.x caveat that
minor versions may change public API.

## [Unreleased]

## [0.0.7] - 2026-12-09

### Changed

- **Breaking for consumers that depend on key order:** the units of the
  `list` and `hierarchical` documents present their fields in a fixed
  order: `valid`, `instanceLocation`, `schemaLocation`, `evaluationPath`,
  `errors`, `droppedErrors`, `annotations`, `droppedAnnotations`,
  `details`. The three locations used to come as `evaluationPath`,
  `schemaLocation`, `instanceLocation`. Contents are unchanged, and so are
  `basic`, `detailed`, `verbose` and the flat `errors` / `annotations`
  records. The order is the same in the TypeScript engine, so the two
  serialize these documents byte for byte alike.

## [0.0.6] - 2026-10-12

### Changed

- **Large results render faster.** The relevant level of `list`,
  `hierarchical` and `detailed` no longer builds the parts of the located
  tree it would then leave out: a schema application with no error or
  annotation at or below it is skipped, so the cost follows the records
  rather than the applications (about 35–40% faster on large, mostly
  record-free evaluations). Both tiers cache a path node's evaluation path
  and a schema position's location, and build a keyword's two location
  suffixes once per keyword name (about 10–15% on `verbose` and the
  verbose level of `list`/`hierarchical`). Documents are unchanged. One
  consequence: `detailed` through a compiled evaluator on a deep,
  record-free chain of applications now renders where it used to raise
  `MaxDepthExceededError` from the output-assembly backstop.

## [0.0.5] - 2026-10-03

### Added

- **`KeywordContext.report(describe)`** (DESIGN.md P18): a keyword reports
  an error as the lowering-IR description its `lower` emits, and the record
  realizes it against the instance only if the error is rendered. Runtime
  values go in as `Const` nodes; a `Binding` raises `LookupError` when
  rendered. `error(message, params)` is unchanged.
- **Lowering IR for a `false` subschema** (`json_schema_engine.core.lowering`,
  DESIGN.md P19): `Reject` and `RejectCheck` statements, their constructors
  `reject` and `reject_check`, and `Collect(errors=True)` (`collect(binding,
  errors=True)`) for the keys one summary error names.
- **Message-formatting helpers in `HelperName`**: `preview`,
  `apparent_type`, `typed_preview`, `index_ranges`, `ranges`, `name_list`,
  `labeled_names`, `counted_indexes`, `index_groups`, `duplicate_groups`,
  `missing_names`, `missing_dependencies` and `dependency_list`, for use in
  a `Fail`'s message or params and never in a condition.

### Changed

- **Error messages say what was wrong with what (DESIGN.md D13).** Every
  error that names a limit now names the value that broke it, and the same
  facts appear in `params` (`error_params=True`). Values render as compact
  JSON, cut at 64 characters in the message and carried in full in params.
  - Bounds and sizes: `must be >= 5, got 3`, `must be at least 5
    characters, got "abc" (3)`, `must have at least 3 items, got 1`.
    `enum` and `const` show both values: `must be one of [1, 2, 3], got 4`.
  - `type`: `expected string, got 3 (integer)`. A container shows only its
    type. `params.actual` is now the apparent type, so `integer` for a
    mathematical integer.
  - `pattern` and asserting `format`: `must match pattern "^a", got "b"`.
  - `required`, `dependentRequired`, and draft-07 `dependencies` arrays
    report **one error per keyword** naming every missing property:
    `missing required properties "a", "c"`. Params `{"missing": [...]}`
    replaces one error per name carrying `missingProperty`.
  - `uniqueItems` names every group of equal items: `items are not unique:
    [0, 2, 5] are equal; [1, 3] are equal`. Params `duplicates` is now a
    list of index groups, not the first pair.
  - `contains` names the matching indexes (`matched 2 items (0, 3)`, params
    `matched`); `oneOf` names the passing branches; `anyOf` counts its
    branches.
- **An applicator reports a `false` subschema once, by name (DESIGN.md
  P19).** `additionalProperties: false` used to report `schema is false`
  once per extra property, at each property. It now reports one error at
  its own location, `additional properties "b", "c" not allowed`, with
  params `properties`. The same holds for `unevaluatedProperties`,
  `properties`, `patternProperties`, `propertyNames`, `dependentSchemas`,
  `prefixItems`, `items`, `additionalItems`, `unevaluatedItems`
  (`items not allowed from index 1: 1-4`, params `start` and `failed`),
  `allOf`, `contains`, and draft-07 `dependencies`. The `false` subschema is
  no longer applied, so `trace` has no node for it. A `$ref` to `false`
  still reports `schema is false`. The compiled flag validator is unchanged
  and still stops at the first offending key.

### Fixed

- A compiled evaluator for `oneOf: []` referred to bindings no branch had
  set. It now reports the constant failure the interpreter does.
- The output guide now says how `list` and `hierarchical` relate to the
  machines-oriented proposal that defines them. The proposal has no
  concept of relevance, includes every unit in `hierarchical`, and makes
  pruning opt-in; the engine's default relevant level omits irrelevant
  records and prunes the units left empty, and `verbose=True` gives the
  unpruned structure. This is unchanged behavior, now documented as a
  deliberate departure.
- Corrected the claim that `valid` on each node of the `verbose` document
  tells relevant results from irrelevant ones. A result is relevant only
  when every node from the root down to it shares the root's `valid`; a
  `valid: true` node under a rejected `oneOf` branch is irrelevant. At the
  verbose level of `list` and `hierarchical`, `droppedErrors` and
  `droppedAnnotations` mark each irrelevant record, but units are not
  marked, and a unit's `valid` does not say whether it is relevant.

## [0.0.4] - 2026-09-23

### Changed

- **Path-dependent `$dynamicRef`/`$recursiveRef` sites are specialized at
  plan time instead of islanded (DESIGN.md D8).** The winner of such a
  reference is the first resource on the path that declares the anchor, so
  the planner now splits the anchor: a unit's identity becomes its location
  plus a dynamic context (the first declarer bound so far for each split
  anchor), and the units below each declaring resource are compiled once
  per declarer. Every copy's site then has one target and compiles as an
  ordinary static edge; the copies share one `SchemaRef` and report the
  same schema location, so errors, annotations, and traces are unchanged.
  The "extensible recursive type" pattern — a base `tree` with
  `$dynamicAnchor: tree` re-declared by each of several extensions that
  `$ref` it — previously put every nested node through the interpreter;
  it now compiles fully and emits standalone, as do the suite's "multiple
  dynamic paths" groups. `max_dynamic_winners` (default 16) caps the
  declarers one anchor may be specialized for; beyond it, or at `0`, the
  site islands with cause `dynamic` exactly as before. Census: 2020-12 60
  sites resolved, 1 anchor split, 0 islands (58/0/1 at cap 0); 2019-09
  51/2/0 (47/0/2). Unit keys of specialized units carry a `|`-delimited
  context suffix, so `PlannedUnit.key` and `CompilationExplanation.
  interpreted_keys` are no longer always schema locations: read
  `PlannedUnit.ref.location`, or the new `location`/`target_location`
  fields of `ResolvedDynamicSite`, for a location.

- **A schema location is now a URI (DESIGN.md P10).** The JSON Pointer in
  `schemaLocation`, `absoluteKeywordLocation`, and the `schema_location`
  carried by a raised error is percent-encoded per RFC 3986's `fragment`
  production, so a property named `a b` is reported at
  `#/properties/a%20b` and one named `100%` at `#/properties/100%25`.
  Previously the pointer was emitted raw, which produced strings that were
  not URIs, could not be used as a `$ref`, and did not survive being handed
  back to `Engine.locate` — while the registry already percent-decoded on
  the way in. Ordinary pointers are unaffected: `/`, `:`, `@`, and the
  sub-delimiters stay literal, so `#/properties/count/type` reads exactly
  as before. `Engine.locate` decodes the fragment it is given and still
  returns a plain-text `pointer`. `evaluationPath`, `keywordLocation`,
  `inputLocation`, `instanceLocation`, and `SourceLocation.pointer` are
  unchanged: they are JSON Pointers, not URIs, and are never encoded.
- `SchemaValidationError`, `UnknownVocabularyError`, and
  `FormatsRequiredError` now report a document-level `schema_location` as
  `uri#` rather than a bare `uri`, so it is a `base#pointer` like every other
  location; the new document-root `DuplicateResourceError` uses the same
  form. `Engine.locate` and `Engine.location_chain` accept both spellings.
- **Duplicate identifiers are now registration errors (DESIGN.md P12).** Two
  different schemas may no longer claim one resource URI
  (`DuplicateResourceError`), and two different schema objects may no longer
  claim one anchor name within a resource (`DuplicateAnchorError`). Both were
  silent last-write-wins, so one schema shadowed the other and a reference
  resolved to whichever the walk reached last. The anchor case was worse than
  shadowing: because a dynamic anchor is also a plain anchor, `$anchor: "n"`
  on one object and `$dynamicAnchor: "n"` on another left `$ref` and
  `$dynamicRef` resolving the same fragment to *different* schemas.
  Re-registering an *equal* document is still allowed; it is walked again, and
  its source-range lookup is replaced — dropped, when the re-registration
  supplies none, since equal JSON can come from differently formatted text.
  One object carrying both `$anchor` and `$dynamicAnchor` under one name is
  still fine. No case in
  the official test suite, the bundled metaschemas, or this repo's fixtures is
  affected. **Breaking:** a document that registered before may now raise, and
  a *modified* document can no longer be re-registered under its URI;
  unregister it first with `Engine.unregister_schema`. Retrieval URIs and bundled metaschema URIs are claims too
  (DESIGN.md P15): an `$id` equal to another document's retrieval URI, a
  retrieval URI reused for a different document, and a bundled metaschema's
  URI claimed with different content are all `DuplicateResourceError`. The
  last used to succeed on a fresh engine and fail once the metaschema had been
  used.
- **Registration is now all-or-nothing (DESIGN.md P13).** A document whose
  registration raises leaves the registry exactly as it found it, so an engine
  stays usable after a caught registration error. Previously the half-indexed
  document stayed registered and evaluable, missing every anchor and
  sub-resource past the failure point, with partial contributions to the
  produced/consumed id sets that drive annotation elision — so the failure
  surfaced as a wrong answer rather than a loud one. Registration cost is
  unchanged (measured: 1.27 ms either way on the OAS 3.1 schema). Because the
  document is rolled back, `Engine.locate` can no longer place an error from
  a failed registration — there is nothing registered to place it against —
  so the error carries `schema_source` instead (below).
- **`validate_schemas` now checks a document before registering it**, so one
  that fails its metaschema is no longer registered. Previously the check ran
  after the walk and nothing removed the document, leaving a caller who asked
  for validation, caught the typed rejection, and carried on holding an
  invalid schema that still evaluated. The option remains opt-in and off by
  default — validating the OAS 3.1 schema costs 2.0 ms against 56.8 ms, a 28×
  difference on registration. A document broken both ways at once now reports
  `SchemaValidationError` rather than `InvalidSchemaError`.
- **`validate_schemas` checks each dialect against its own metaschema
  (DESIGN.md P17).** The root dialect's metaschema used to judge the whole
  document, which cut both ways. A valid draft-07 resource embedded in a
  2020-12 document was rejected for its array-form `items`, and an invalid
  2020-12 resource embedded in a draft-07 document registered, because
  draft-07's metaschema knows none of its keywords. The root and every
  embedded resource whose `$schema` differs from its parent's are now checked
  separately, as 2020-12 core §9.3.3 recommends, and a failure names that
  resource. A region whose metaschema is unavailable is skipped, as the root
  always was. A validated registration now walks the document twice.
- **`$schema` now governs the schema resource it roots, not the document
  (DESIGN.md P14).** An embedded `$id` resource declaring its own `$schema` is
  walked, indexed and evaluated under it; one without a `$schema` inherits the
  resource containing it. The walk previously threaded the document root's
  dialect through the whole recursion, so the bug cut both ways: a valid
  draft-07 resource embedded in a 2020-12 document was rejected for array-form
  `items`, and a 2020-12 resource embedded in a draft-07 document had
  `$id: "#foo"` accepted as an anchor. Pointer navigation was affected too — a
  `$ref` crossing into an embedded resource under the wrong identifier syntax
  came back mislabeled as that resource's root. A `$schema` where no resource
  starts is ignored, as before.
- A dialect an embedded resource demands is assembled on the spot: the walk
  reports what it needs, the engine loads that metaschema and registers again.
  At most one extra attempt per distinct embedded dialect, and none for a
  document that declares none.
- **An embedded `$id` that cannot name a new resource now raises
  `InvalidIdentifierError`.** A non-empty fragment (`"$id": "#frag"`), or `""`
  or `"#"`, used to resolve back to the enclosing resource and surface as
  `DuplicateResourceError: resource '...' is claimed twice in one document` —
  a true sentence about a URI the author never wrote, blaming a second `$id`
  that does not exist. Per dialect: draft-07/06 read `#name` as an anchor and
  are unaffected. An empty trailing fragment (`"sub#"`) stays legal, matching
  2020-12's metaschema and the bundled draft-06/07 metaschemas' own root
  `$id`.
- **A document-root `$id` with a non-empty fragment now raises
  `InvalidIdentifierError` too.** It used to be stripped silently, so
  `{"$id": "https://x.example/s#frag"}` registered as `https://x.example/s`
  and a root `"$id": "#foo"` landed on the retrieval URI. `""` and `"#"` stay
  legal at a root, where they mean the retrieval URI; only below a root do
  they collide with the enclosing resource.

### Added

- `max_dynamic_winners` on `build_plan`, `compile_validator`,
  `compile_evaluator`, and `emit_standalone`: the specialization cap for
  path-dependent dynamic-reference anchors; `0` restores islanding.
- `PlannedUnit.context`, `CompilationPlan.split_anchors`, the `SplitAnchor`
  dataclass, `CompilationExplanation.split_anchors`/`specialized_units`,
  and `ResolvedDynamicSite.location`/`target_location`.

- **`Engine.unregister_schema(uri)` (DESIGN.md P15).** It removes a
  registered document and everything its registration claimed: embedded `$id`
  resources, anchors, recursive roots, dialect and location entries, its
  source-range lookup, and its retrieval aliases. Unregister then register is
  how a document is replaced. A resource that an equal copy in a later document
  has taken over stays with that document. Compiled artifacts keep what they
  were compiled against. The shape matches the TypeScript engine's.
- **Location chains (DESIGN.md P11).** A canonical `base_uri#pointer` names a
  position exactly and still may not locate it: in a bundled document the base
  may be an embedded `$id` the reader never knew was there, and a relative
  `$id` resolves to a URI that appears nowhere in their file.
  `Engine.location_chain(location)` returns the position followed by each
  enclosing resource, innermost first, with the pointer to the one below it and
  the `$id` as written; the outermost hop names the retrieval URI when it
  differs from the `$id`. Every hop's `.location` is a `$ref` value and an
  `Engine.locate` argument, so the chain composes with source positions rather
  than duplicating them. New exports: `LocationChain`, `LocationHop`,
  `format_location_chain`.
- An error that has a schema location carries its `location_chain` when it
  leaves `register_schema`, `load_schema`, `load`, `evaluate`, or a
  `compile_evaluator` or `compile_validator` artifact. `str(error)` appends
  the chain **only** past one hop, so a single-resource schema's message is
  byte-identical to before.
- `JsonSchemaEngineError.schema_source`: the failing position seen physically
  (D17) — the document, the document-rooted pointer, and the source range when
  a loader reported one. Captured as the error leaves the engine, so it
  survives a rolled-back registration. A `SourceRange` is plain integers, so an
  error held in a log buffer keeps nothing alive.
- `UnresolvableReferenceError` carries the resolution that failed:
  `reference` (as written in the schema), `resolved_against` (the base URI in
  force at that position), and `resolved_to` (the absolute URI the two
  produced). A relative `$ref` under an embedded `$id` resolves somewhere that
  looks unrelated to anything in the document, and previously the message named
  only the URI that came out. A pointer miss also names the failing segment and
  the prefix that matched, so `#/a/b/c/d` failing at `b` no longer reads exactly
  like the same pointer failing at `d`.
- `UnknownDialectError.dialect_uri`: the dialect that could not be found or
  assembled, so a caller can supply its metaschema without parsing the
  message. When a metaschema's own `$schema` is the one missing, it names
  that inner dialect. For a dialect an *embedded* resource declared (P14),
  `schema_location` names the resource that asked.
- `create_engine(reject_id_fragments=True)`: an opt-in check that refuses
  any fragment in an `$id` that sets a base URI, including the empty trailing
  `#` that 2020-12 and 2019-09 allow and IETF draft-03 forbids. draft-07/06
  `$id: "#name"` anchors and the bundled metaschemas are unaffected.
- `json_schema_engine.core.uri.pointer_fragment`,
  `pointer_from_fragment`, and `schema_location`: the single pair of
  conversions between a plain-text JSON Pointer and its URI fragment form,
  plus the builder every emitted schema location goes through.
- `SchemaRegistry.survey`, the registration dry run behind per-resource
  metaschema validation (P17), is internal for now: it is not exported,
  documented, or covered by the API reference, and may change shape.

### Fixed

- A `$dynamicRef`/`$recursiveRef` site resolved in an early planning round
  was never re-checked, so a path added by a later round with a different
  winner left a stale single-winner decision and the compiled validator
  could disagree with the interpreter. The shape: resource `r1` holds the
  site and declares the anchor; resource `r2` declares it too and reaches
  the site through a `$ref` that is itself the target of a `$dynamicRef`
  from the root, so `r2`'s path is planned only after the site was decided
  under `r1`. Every decision is now re-derived each round from the grown
  graph; the site is specialized (or, at cap `0`, islanded).

- **Deep output assembly raises `MaxDepthExceededError`, not
  `RecursionError` (DESIGN.md P3).** Building the located tree, the
  hierarchical document, or the rendered trace recurses once per
  application, outside the evaluation backstop. A compiled evaluator spends
  one frame per application, so it could finish a run a few hundred
  applications deep and then leak a raw `RecursionError` while assembling
  the `Result`. Assembly now has the same backstop as evaluation and
  registration.
- **`Engine.locate` resolves an anchor fragment.** An anchor is a fragment,
  not a pointer, so `locate("urn:x#spot")` percent-decoded it into `spot` —
  a string with no leading `/` that names nothing — and returned a
  `SourceLocation` holding it. It now goes through the anchor index, as
  `Engine.location_chain` does, so both public location APIs answer the same
  question about the same string. An unknown anchor returns `None`.
- **An error raised during evaluation now carries a schema location.** The
  registration walk has always back-filled `schema_location` onto an error
  escaping a keyword's `analyze()`, but the evaluation tier had no equivalent,
  so an `UnresolvableReferenceError` from a `$ref` actually followed at
  evaluation time reached the caller with `schema_location` still `None` —
  naming neither the reference nor the schema that followed it. It now names
  the keyword's own position, encoded per P10 and accepted by `Engine.locate`.
- **A `$ref` into non-schema data no longer invents an identity (DESIGN.md
  P16).** Pointer navigation applied the identifier extractor to every object
  it stepped onto, so `"$ref": "#/enum/0/properties/a"` with an `$id` written
  inside that `enum` data rebased onto it, and evaluation raised
  `UnresolvableReferenceError: unknown schema` for a URI that was never an
  identifier. The same happened under `examples` or an unknown keyword, where
  it also resolved relative `$ref`s against the wrong base. Navigation now
  rebases only where registration created a resource, so such a `$ref`
  resolves within the enclosing resource.
- A failed drain keeps the rest of its queue. `Engine.load`/`load_schema` take
  the pending references in one batch and clear them before fetching, so a
  registration that raised part-way through discarded every URI the loop had
  not reached yet — permanently, since nothing queued them again. The
  unattempted ones now stay pending for a later drain. The one that raised is
  not requeued: it has already been reported, and evaluation still reports it
  if the reference is actually followed.

## [0.0.3] - 2026-09-21

### Added

- `compile_evaluator`: compiles a registered root schema into an evaluator
  serving every output format the interpreter does (errors, annotations,
  dropped records, the application trace), not only the verdict `flag`
  level.
- Plan-time resolution of `$dynamicRef`/`$recursiveRef`: a reference site
  whose target is the same on every path that can reach it compiles as an
  ordinary static edge instead of falling back to the interpreter;
  `explain_compilation` reports such sites through `resolved_dynamic_sites`.
- Runtime coverage tracking: an `unevaluated*` consumer whose evaluated
  coverage depends on runtime branching (an `anyOf`/`oneOf` alternative, an
  `if`'s condition) compiles directly instead of islanding, folding a
  runtime coverage channel instead of a static licence.
- Public `json_schema_engine.core.lowering`: the compiler lowering IR a
  custom keyword's `lower()` is built from, previously private to the
  engine's own keyword modules.

### Changed

- `first_duplicate_pair` returns a list.
- Compiled error messages now match the interpreter's for `oneOf`,
  `contains`, `uniqueItems`, and `type`.
- A dialect refusing unknown keywords no longer compiles those units
  silently: an unknown keyword under such a dialect now falls back to the
  interpreter like any other unlowerable case, rather than being planned
  as if the keyword were absent.

## [0.0.2] - 2026-09-21

The first functional release. Everything below is new relative to the
0.0.1 name reservation.

### Added

- `json_schema_engine.core`: the interpreter tier. Draft 2020-12 (default),
  2019-09, draft-07, and draft-06 with each draft's own semantics
  (`$dynamicRef`, `$recursiveRef`, `$ref` sibling handling); `$vocabulary`
  processing with the bundled metaschemas; loaders for remote references
  with source-position reporting (`parse_json_with_ranges`,
  `positions=True`, `Engine.locate`); metaschema validation on request
  (`validate_schemas=True`); the `flag`, `basic`, `detailed`, `verbose`,
  `list`, and `hierarchical` output formats with annotation selection,
  error params, verbose levels, and the application trace; ECMA-262
  regular expressions through `ecma-regex`, with a Python `re`
  passthrough dialect and the optional `regex` backend; the
  `reject_unsafe_regex` screen, `max_depth`, and O(n) `uniqueItems`.
- `json_schema_engine.compiler`: `compile_validator` (a verdict-only
  Python function bound to a registry snapshot, trampolining into the
  interpreter for whatever it cannot lower), `emit_standalone` (a module
  importable without the compiler), and `explain_compilation`.
- `json_schema_engine.formats`: every format the four drafts define,
  implemented from the RFCs and verified against the official
  `optional/format` suites; the `idna` extra for IDNA2008
  (`idn-hostname`, A-label checks in `hostname`); assertion opt-in through
  `create_engine(formats=..., assert_formats=...)` and the 2020-12
  format-assertion vocabulary.
- Every distribution portion ships a `py.typed` marker.

### Changed

- The distribution depends on `ecma-regex>=0.1,<0.2`.
- The sdist no longer carries the test tree, which needs the repository's
  test-kit and the suite submodule.

## [0.0.1] - 2026-09-20

Name reservation on PyPI; no functionality.
