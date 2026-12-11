# SPDIR Draft Specification v2: the VRS field model

**Status:** working draft for discussion in [ncbi/dbvar#48](https://github.com/ncbi/dbvar/issues/48). Supersedes the field layout in *SPDIR DRAFT v1* (slides, 2026-11-20) and *SPDI-SV v0.4*.
**Date:** 2026-12-04; updated 2026-12-10 with Alex Wagner's answers to the open questions (2026-12-05)
**VRS reference:** GA4GH VRS 2.0 ([vrs.ga4gh.org/en/2.0](https://vrs.ga4gh.org/en/2.0/)). All JSON examples below come from that site unless they are marked *illustrative*.

> **Prefer a visual walkthrough?** The slide deck [SPDIR v2: Worked Examples](https://claude.ai/artifact/U1sbqQSWwUZjFZEF8t7WZ5) covers the same material, with speaker notes on every slide. It walks through the field model one colour-coded field at a time, sets each example next to its SPDI v1 or earlier-draft form, and ends with the gap analysis, the answers to the open questions, and what is still open. This draft matches the deck as updated on 2026-12-06.

## What changed in this revision

### Update 2026-12-11: endpoints and ranges

An endpoint and a range are different things, and the draft now defines them (section 2, "Terms"). An endpoint is one of a location's two boundaries. A range is an uncertain integer value, which can hold an endpoint, a copy count or a length. Wording elsewhere is aligned: "ranged endpoint" throughout, and a range's open side is kept distinct from an absent endpoint.

### Update 2026-12-11: circular sequences

On a circular sequence a location can span the origin. SPDIR writes this as VRS does, with PS greater than PE (`16500:100`). A negative PS (`-69:100`) is accepted on input and rewritten to that form (section 2, "Circular sequences").

### Update 2026-12-11: the sequence field is a reference

S names a sequence; it does not carry it. Any identifier is allowed, because a familiar accession such as `NC_000007.14` keeps expressions readable. The cost is that turning an SPDIR expression into a full VRS object needs a lookup, or generation of the refget identifier, to supply `sequenceReference.refgetAccession`. This is now a principle (section 1, item 7) and is reflected in sections 2, 3, 4.10, 6 and 7.

### Update 2026-12-10: answers to O-1 to O-9

On 2026-12-05 Alex Wagner answered all nine open questions of the 2026-12-04 draft (section 8.1). This update applies them:

- **Field count (O-8).** Each prefix uses the fields its type needs: five for `va.` and `aj.`, four for `cn.` and `cx.`. Copy-number strings no longer end in an empty fifth field (`cn.…:1`, not `cn.…:1:`).
- **Empty state (O-3).** An empty `va.` state is no longer allowed. A deletion is an RLE of length 0, so an empty field means "absent" everywhere, with no exceptions.
- **Adjacency direction symbols (O-9).** The symbol always comes first, then the coordinate or range: `>123456` (was `123456>`), `>43218500_` (was `43218500_>`).
- **Homology (O-2).** Not inherent, so not part of SPDIR. This is settled, not open.
- **Prefixes (O-4).** The VRS computed-identifier table is the full list, so `tm.` (Terminus), `dm.` (DerivativeMolecule) and `cpb.` (CisPhasedBlock, VRS's name for a haplotype) are defined there. Their SPDIR fields are not yet defined.
- **Ranged `va.` endpoints (O-5).** Implementation guidance, not policy. Ranges in an Allele are sometimes appropriate, so the `va.` form is "also valid" rather than "discouraged".
- **Sequence identifier (O-7).** Any sequence identifier, such as a RefSeq accession or a refget `SQ.` identifier. No preference is stated.
- **Interbase (O-1).** Not marked in the notation, as in BED. A UI may show it.
- **`copyChange` tokens (O-6).** Hyphenated labels, mirroring the VRS spec. Settled.

Three questions follow from the answers and are still open (section 8.2).

### Revision of 2026-12-04: the field model

At the 2026-11-19 meeting the group provisionally agreed to reinterpret the five SPDIR fields so that each field maps to **one** VRS property:

| | Field 1 | Field 2 | Field 3 | Field 4 | Field 5 |
|---|---|---|---|---|---|
| Nov 20 draft (SPDIR DRAFT v1 slides) | **S** sequence | **P** position (or `start_end` range pair) | **D** deleted (`?` if unknown) | **I** inserted | **R** repeat (unit×count) or evidence flag |
| **v2 (this draft)** | **S** sequence | **PS** position start | **PE** position end | **St** state | **R** repeat subunit length |

The memory aid changes from *S:P:D:I:R* to *S:PS:PE:St:R*.

This draft also:

- drops the unit-count repeat notation (`ATAC~3`) in favour of VRS Reference Length Expression;
- drops the underscore range pair in P, which changed P's meaning when a variant was imprecise;
- drops the `?` deleted-content marker and the `evidence` flag in R;
- replaces the adjacency dash markers (`123456-`, `-156777`) with direction symbols written first (`>123456`, `<156777`);
- adds the gap analysis against SPDI v1 that was requested at the meeting (section 7).

---

## 1. Principles (provisionally agreed 2026-11-19; updated per the 2026-12-05 answers)

1. **Format.** Every SPDIR expression is `prefix.` followed by a fixed number of colon-delimited fields for its prefix: five for `va.` and `aj.` (`pre.f1:f2:f3:f4:f5`), four for `cn.` and `cx.` (`pre.f1:f2:f3:f4`). An empty field is left empty, with no whitespace (O-8). Whether trailing empty fields may be dropped on each expression is still open (section 8.2).
2. **Prefix vocabulary.** The prefix is the lowercase VRS type prefix of the object being expressed: `va.`, `cn.`, `cx.`, `aj.` (section 3). The VRS computed-identifier table also defines `tm.` (Terminus), `dm.` (DerivativeMolecule) and `cpb.` (CisPhasedBlock, a haplotype). Their SPDIR fields are not yet defined (O-4; section 8.2).
3. **Losslessness.** SPDIR → VRS → SPDIR must round-trip without loss of any **VRS inherent property**, which is any property that feeds the `ga4gh` digest, once the sequence reference in S has been resolved (item 7). Optional, non-inherent properties (`id`, `name`, `aliases`, `extensions`, `expressions`, `digest`, etc.) are out of scope.
4. **One field, one property.** A field always carries the same VRS property for a given prefix. Its meaning never changes with precision, variant size, or variant type.
5. **Interbase.** All coordinates are 0-based interbase, as in SPDI and VRS. That includes both bounds of a range. This is not marked in the notation, as in BED; a user interface may show it (O-1).
6. **Empty means absent.** An empty field means the VRS property is absent, with no exceptions. The `va.` state field is never empty: a deletion is an RLE of length 0 (O-3; section 3.1).
7. **The sequence field is a reference.** S identifies a sequence; it does not carry the sequence or its digest. Allowing any identifier (O-7) is deliberate, because a familiar accession keeps an expression readable. The consequence is that SPDIR is not self-contained:
   - To build a full VRS object, S must be resolved to the `sequenceReference.refgetAccession` (`SQ.…`) that VRS uses in its digest. That means a **lookup** (SeqRepo, or a refget service's alias lookup) or **generating** the identifier from the sequence itself (`SQ.` + sha512t24u of the sequence). An S written as `SQ.…` needs neither.
   - Without that step, an SPDIR expression can be parsed and laid out as a VRS structure, but not given its `ga4gh:` computed identifier.
   - Anything derived from the reference also needs the sequence: the deleted bases, the literal behind an RLE, normalization itself, and checking or rewriting a location that spans the origin of a circular sequence (section 2).

## 2. Common lexical rules

**Terms.** These are easy to blur, so the draft uses them strictly:

- **Location:** the stretch of sequence a variant occupies, from its start to its end (PS to PE).
- **Endpoint:** one of a location's two boundaries, its start (PS) or its end (PE). In `va.`, `cn.` and `cx.` every location has both. In `aj.`, each partner has exactly one, and its direction symbol says which (section 3.4).
- **Range:** an uncertain integer value, "somewhere from *a* to *b*" inclusive (VRS `Range`). A range is a kind of value, not a position. It can hold an endpoint, a copy count (`3_`) or a length (`120_130`).
- **Ranged endpoint:** an endpoint whose value is a range. The range says where that one boundary may fall. It is not a stretch of sequence.
- **Open side of a range:** a range missing one bound, such as `10004750_` ("at or after 10004750"). The endpoint is still there; only its bound is one-sided.
- **Open-ended location:** a location missing an endpoint altogether, which VRS allows by leaving `start` or `end` null. SPDIR does not allow it (the bound rule below).

So `100000_105000:200000_205000` is a location with two ranged endpoints: the start falls somewhere from 100000 to 105000, and the end somewhere from 200000 to 205000. It does **not** mean the interval from 100000 to 205000.

| Element | Syntax | VRS equivalent |
|---|---|---|
| Sequence (S) | Any sequence identifier, such as a versioned accession (`NC_000007.14`, `NM_…`, `NP_…`) or a refget accession (`SQ.…`) | `SequenceReference.refgetAccession`. S is only a reference: an identifier other than `SQ.…` must be resolved by lookup, or the `SQ.` identifier generated from the sequence (section 1, item 7) |
| Exact coordinate | `n` (a non-negative integer, without thousands separators; a negative PS is accepted on input for circular sequences only, see below) | integer |
| Range (an endpoint, copy count or length) | `a_b` | `Range` `[a, b]` |
| Range with one open side | `a_` or `_b` (the open side is left empty; a one-sided bound, not an absent endpoint) | `Range` `[a, null]` / `[null, b]` |
| Literal sequence | uppercase IUPAC residues (`ACGT…`, amino acids, `*`) | `LiteralSequenceExpression.sequence` |
| Length | integer or ranged integer | `…Expression.length` |
| Empty field | nothing between the colons | property absent (`null`), with no exceptions (O-3) |

Ranges use an underscore, which has no other meaning in SPDIR. A hyphen would read like a minus sign. An open side is simply left out: `3_` means three or more, and `_10000250` means at most 10000250. Because each endpoint now has its own field, the underscore no longer separates the start's range from the end's range as it did in the Nov 20 draft.

**Bound rule (Larry).** For `va.`, `cn.` and `cx.`, **PS and PE are both required**: every location has both endpoints. An endpoint's value may be a range, and a range must have at least one integer bound. So a range with one open side (`10004750_`) is allowed, but an absent endpoint is not. VRS itself allows an open-ended `SequenceLocation` (only `start` or only `end`); SPDIR deliberately does not (see section 7.3). On a linear sequence PS ≤ PE; the one exception is below.

**Circular sequences.** VRS 2.0 allows `0 ≤ end ≤ start ≤ n` on a circular sequence of length *n*, where `end < start` means the location spans the origin. SPDIR follows it:

- **Canonical form: PS greater than PE.** This is exactly the VRS form, so it stays one-to-one and needs no arithmetic. For example, a 169-base deletion on the human mitochondrial genome (`NC_012920.1`, 16,569 bp) running from 16500 across the origin to 100:

  ```
  va.NC_012920.1:16500:100:0:169
  ```

- **Input form: a negative PS.** A negative PS counts back from the origin, so `-69` means 69 bases before it, that is *n* − 69 = 16500. It is accepted on input and rewritten to the canonical form before an expression is stored, compared or converted to VRS. It is never produced on output. Only PS may be negative, including either bound of a PS range.

  ```
  va.NC_012920.1:-69:100:0:169      input only; rewritten to va.NC_012920.1:16500:100:0:169
  ```

- **Both forms need the sequence.** Whether S is circular, and its length *n* for the rewrite, come from the sequence S refers to (section 1, item 7). SPDIR has no field for VRS's optional `circular` flag. PS greater than PE, or a negative PS, on a linear sequence is an error.

## 3. Field model by prefix

### 3.1 `va.` — Allele

```
va.S:PS:PE:St:R
```

| Field | VRS property | Allowed values |
|---|---|---|
| S | `location.sequenceReference` | sequence identifier: a reference, resolved to a refget accession for VRS (section 1, item 7) |
| PS | `location.start` | coordinate or range |
| PE | `location.end` | coordinate or range |
| St | `state` | sequence expression (see below); never empty |
| R | `state.repeatSubunitLength` | integer when St is a Reference Length Expression, otherwise empty |

**Decoding the state field.** The VRS expression type follows from the syntax of St together with whether R is present. No type tag is needed.

| St contains | R | VRS `state` | Example |
|---|---|---|---|
| letters | empty | `LiteralSequenceExpression {sequence: St}` | `…:G:` |
| letters | integer | `ReferenceLengthExpression {length: len(St), sequence: St, repeatSubunitLength: R}` | `…:CTCCTCCTCCT:3` |
| integer or range | integer | `ReferenceLengthExpression {length: St, repeatSubunitLength: R}` | `…:11:3` |
| integer or range | empty | `LengthExpression {length: St}` | `…:2167:` |
| `0` | integer | `ReferenceLengthExpression {length: 0, repeatSubunitLength: R}`: a deletion | `…:0:5000` |

**St is never empty** (O-3). The 2026-12-04 draft let an empty St stand for the empty literal sequence `""`, the one exception to "empty means absent". Per Alex's answer, a deletion that would leave an empty state is instead an RLE of length 0, with a subunit equal to the deleted length. So an empty field means "absent" everywhere.

A deletion with ranged start and end cannot be an RLE, because its deleted length is itself a range and `repeatSubunitLength` must be one integer. This draft writes it as `0` with R empty, which reads as `LengthExpression {length: 0}` (section 4.6). Whether that is right is still open (section 8.2).

RLE `sequence` is **not** an inherent VRS property, so writing a repeat with or without its literal sequence gives the same VRS digest. Both forms round-trip. This covers Lon's request to show examples with and without the literal (section 4.4).

> **Implementation guidance: ranged start and end usually belong on `cn.` or `cx.`**
>
> SPDIR can write a `va.` allele with a ranged PS or PE, and VRS allows it. But the assays that produce ranged endpoints, such as arrays and read depth, are usually too imprecise for an allele to be useful. Express these variants as copy number instead, choosing by what is known:
>
> | What is known | Use | Field 4 |
> |---|---|---|
> | the exact copy count | `cn.` | an integer, e.g. `1` |
> | a minimum or maximum copy count | `cn.` | an open range, e.g. `3_` (at least 3) or `_1` (at most 1) |
> | only that it is a loss or a gain | `cx.` | `loss`, `gain`, or a finer token (section 3.3) |
>
> `va.` with ranged start and end is still valid, and sometimes the right choice. This is guidance on common, useful forms, not a policy (O-5). It concerns ranged **endpoints** only. A precise location with a ranged **length** in the state, such as a gel-sized repeat (section 4.8), is unaffected.

### 3.2 `cn.` — CopyNumberCount

```
cn.S:PS:PE:copies
```

| Field | VRS property | Allowed values |
|---|---|---|
| S, PS, PE | `location` | as for va. |
| field 4 | `copies` | integer or range (`3_` = three or more) |

`cn.` has four fields; there is no fifth field (O-8).

### 3.3 `cx.` — CopyNumberChange

```
cx.S:PS:PE:copyChange
```

Field 4 holds one of the eight VRS `copyChange` values. VRS writes these as labels containing spaces, so SPDIR uses a hyphenated, whitespace-free token that mirrors the VRS label (O-6). The mapping is a fixed, reversible table:

| SPDIR token | VRS `copyChange` | EFO |
|---|---|---|
| `complete-genomic-loss` | complete genomic loss | EFO:0030069 |
| `high-level-loss` | high-level loss | EFO:0020073 |
| `low-level-loss` | low-level loss | EFO:0030068 |
| `loss` | loss | EFO:0030067 |
| `regional-base-ploidy` | regional base ploidy | EFO:0030064 |
| `gain` | gain | EFO:0030070 |
| `low-level-gain` | low-level gain | EFO:0030071 |
| `high-level-gain` | high-level gain | EFO:0030072 |

The EFO CURIE cannot be used directly because it contains a colon. Like `cn.`, `cx.` has four fields (O-8).

### 3.4 `aj.` — Adjacency

```
aj.S1:C1:S2:C2:linker
```

| Field | VRS property | Allowed values |
|---|---|---|
| S1 | `adjoinedSequences[0].sequenceReference` | sequence identifier: a reference, resolved to a refget accession for VRS (section 1, item 7) |
| C1 | `adjoinedSequences[0].start` **or** `.end` | `>n` = `end: n` (leads into the junction); `<n` = `start: n` (leads away from it). n may be a range: `>a_b`, `<a_b`; an open side is left empty: `>a_`, `>_b`, `<a_`, `<_b` (section 4.17) |
| S2 | `adjoinedSequences[1].sequenceReference` | as S1; **always written**, even when it equals S1 |
| C2 | `adjoinedSequences[1].start` **or** `.end` | as C1 |
| linker | `linker` | literal sequence, or a length for an unknown linker (LengthExpression); empty = no linker |

**Junction direction.** A `>` or `<` on each coordinate says whether that partner leads into the junction or away from it. The symbol always comes **first**, followed by the exact coordinate or range (O-9).

- `>123456` is defined by `end`. Reading along the reference, the sequence runs up to 123456 and leads **into** the junction, and on into the other sequence. In VRS terms, an end-defined location extends left.
- `<156777` is defined by `start`. The sequence begins at 156777 and leads **away** from the junction. In VRS terms, a start-defined location extends right.

The symbols mark direction only; they are not comparisons. `<156777` does not mean "less than 156777". A bound of "at most 156777" is the range `_156777`, so a start-defined partner with that bound is `<_156777`.

**Order.** SPDIR writes adjacencies in VRS normalized order:

1. the first adjoined sequence is end-defined (`>n`);
2. the accessions are equal or in ascending lexicographic order;
3. the coordinates are in ascending order.

This choice between the two candidate notations on the 2026-11-20 slide (shown as written then, with dashes) follows directly from the one-to-one rule:

```
aj.NC_000015.10:123456-:NC_000009.12/-156777::    ← two properties packed in one field; rejected
aj.NC_000015.10:123456-:NC_000009.12:-156777:     ← one property per field; adopted
aj.NC_000015.10:>123456:NC_000009.12:<156777:     ← the adopted form, with v2 direction symbols
```

**Homology.** `Adjacency.homology` exists in VRS but is not an inherent property, so it is not part of SPDIR (O-2). Tim's evidence-versus-homology flag maps onto it and stays outside the expression.

---

## 4. Worked examples

Unless an example is marked *illustrative*, the VRS object comes from vrs.ga4gh.org (2.0). The VRS JSON is abbreviated to its inherent properties.

### 4.1 Allele, repeat-region indel (the VRS Allele page)

```json
{"type": "Allele",
 "location": {"type": "SequenceLocation",
   "sequenceReference": {"refgetAccession": "SQ.Ya6Rs7DHhDeg7YaOSg1EoNi3U_nQ9SvO", "id": "NC_000001.11"},
   "start": 40819438, "end": 40819446},
 "state": {"type": "ReferenceLengthExpression", "length": 11, "repeatSubunitLength": 3}}
```

```
SPDI v1     NC_000001.11:40819438:CTCCTCCT:CTCCTCCTCCT
SPDIR v2  va.NC_000001.11:40819438:40819446:11:3
SPDIR v2  va.NC_000001.11:40819438:40819446:CTCCTCCTCCT:3      (with optional literal)
```

This answers the question at the top of #48: the end coordinate is written explicitly, so no range and no arithmetic are needed.

### 4.2 Allele, normalization example (VRS normalization page / Reece Hart slide)

In `TCAGCAGCT`, CA at bases 5–6 is replaced with CAGCA. Fully-justified normalization gives `T[CAGCAGC → CAGCAGCAGC]T`.

```
va.<S>:1:8:10:3
va.<S>:1:8:CAGCAGCAGC:3
```

A unit count cannot write this cleanly. The region is 2⅓ copies of CAG, and AGC and GCA describe it equally well (section 5).

### 4.3 Allele, SNV and unambiguous insertion (*illustrative coordinates*)

```
SNV         va.NC_000007.14:10000000:10000001:G:
insertion   va.NC_000007.14:10000000:10000000:ACGT:          (PS = PE)
```

### 4.4 Allele, repeat expansion (DRAFT v1 slides 6–9)

The slides use reference `TAGCATCC ATAC ATAC ATAC GGATGCTA` and expand `[ATAC]3 → [ATAC]5`.

```
Nov 20 "previous"     va.NC_000015.10:14788265:14788277:ATACATACATACATACATAC:4
Nov 20 "proposed"     va.NC_000015.10:14788265:ATAC~3::ATAC~5
v2, without literal va.NC_000015.10:14788265:14788277:20:4
v2, with literal    va.NC_000015.10:14788265:14788277:ATACATACATACATACATAC:4
```

v2 is the "previous" layout with the length/literal choice made explicit.

> **Normalization caveat.** With the flank as drawn on the slide (`…CC|ATAC`), the region of ambiguity extends one base left. `CATA` repeats from the preceding C. The fully-justified form is therefore `va.NC_000015.10:14788264:14788277:21:4` (literal `CATACATACATACATACATAC`). The 20-bp form above holds only if the base before the first ATAC is not C. This is another case that the `ATAC~3 → ~5` notation would get wrong.

### 4.5 Allele, simple 5 kb deletion (*illustrative*, "VRS-and-SPDIR" deck slide 3)

VRS 2.0 normalizes a deletion to an RLE with `length` 0 and `repeatSubunitLength` equal to the deleted length. This assumes no flanking sequence identical to the deleted segment. If such a repeat exists, the region expands and `length` becomes non-zero.

```
SPDI v1           NC_000007.14:10000000:5000:              (D as a count)
SPDI-SV v0.4      NC_000007.14:10000000:5000:<DEL>|SVLEN=5000
SPDIR v2        va.NC_000007.14:10000000:10005000:0:5000
```

### 4.6 Allele, imprecise array deletion (Tim's draft §5.3)

```json
{"type": "Allele",
 "location": {"type": "SequenceLocation", "sequenceReference": "<chr1-ref>",
              "start": [100000, 105000], "end": [200000, 205000]},
 "state": {"type": "LengthExpression", "length": 0}}
```

```
Nov 20                 va.NC_000001.11:100000-105000_200000-205000:?::evidence
SPDIR v2, as va.       va.NC_000001.11:100000_105000:200000_205000:0:         (also valid)
```

Each bound is its own field, so P no longer changes meaning (Alex's concern). The `?` and `evidence` markers have no VRS property behind them, so they are dropped (section 7.2).

The state is `0` rather than empty, because an empty state is no longer allowed (O-3). R is left empty because the deleted length is itself a range and `repeatSubunitLength` must be one integer, so the state reads as a LengthExpression of length 0. This is a judgement call and is listed as open (section 8.2). Ranges on an Allele are sometimes appropriate, so the `va.` form is "also valid" rather than "discouraged" (O-5).

Following the implementation guidance in section 3.1, this array result is usually more useful as copy number:

```
cn.NC_000001.11:100000_105000:200000_205000:1         exact count known (one copy remains)
cn.NC_000001.11:100000_105000:200000_205000:_1        at most one copy
cx.NC_000001.11:100000_105000:200000_205000:loss      only a loss is known
```

### 4.7 Allele, insertion of unknown sequence with known length (SPDI-SV v0.4 §8.2)

```
SPDI-SV v0.4  NC_000010.11:81000000:0:<INS>|SVLEN=2167
SPDIR v2    va.NC_000010.11:81000000:81000000:2167:        (LengthExpression)
```

The same form serves mobile-element insertions of known size. The element family is not a VRS inherent property and stays outside the expression.

### 4.8 Allele, fragment-sizing result with an ambiguous length (*illustrative*; Alex's example)

This is a repeat allele sized by gel, as in Huntington's-type diagnostics. The location is the reference repeat tract and the state is a length range.

```
va.NC_000004.12:<PS>:<PE>:120_130:
```

VRS allows this. The location is precise and only the length is ranged, so the guidance in section 3.1 on ranged endpoints does not apply. Ranged start and end on `va.` are allowed too, though `cn.` or `cx.` is often more useful (O-5).

### 4.9 Allele, tandem duplication (SPDI-SV v0.4 §8.7, *illustrative*)

A 40 kb tandem duplication of `[25398284, 25438284)` is a reference-derived repeat. The tract doubles, with a subunit equal to the duplicated length.

```
SPDI-SV v0.4  NC_00008.12:25398284:0:<DUP:TANDEM>|SVLEN=40000
SPDIR v2    va.NC_000008.12:25398284:25438284:80000:40000
```

The same event can instead be asserted as `cn.NC_000008.12:25398284:25438284:3` (diploid baseline) or `cx.NC_000008.12:25398284:25438284:gain`. These are different VRS objects that make different claims.

### 4.10 CopyNumberCount (VRS CopyNumberCount page)

```json
{"type": "CopyNumberCount", "copies": [3, null],
 "location": {"sequenceReference": {"refgetAccession": "SQ.jdEWLvLvT8827O59m1Agh5H3n6kTzBsJ"},
              "start": 44905795, "end": 44909393}}
```

```
cn.SQ.jdEWLvLvT8827O59m1Agh5H3n6kTzBsJ:44905795:44909393:3_
```

The VRS page gives only a refget accession, so S holds the `SQ.` identifier. S takes any sequence identifier (O-7). Written as `SQ.…`, S already is the refget accession, so no lookup is needed to build the VRS object; an accession such as `NC_000019.10` reads more easily but has to be resolved first (section 1, item 7).

**With imprecise bounds** (*illustrative*; the bounds come from the inner/outer-bounds slide in the "VRS-and-SPDIR" deck). Outer bounds 9,999,750 and 10,005,250; inner bounds 10,000,250 and 10,004,750. Each endpoint gets its own range: the start's runs from the outer to the inner bound (`[outer, inner]`), and the end's from the inner to the outer bound (`[inner, outer]`). The ranges say where each boundary may fall; the copy-number segment itself lies between the two endpoints.

```json
{"type": "CopyNumberCount", "copies": 1,
 "location": {"sequenceReference": {"id": "NC_000007.14"},
              "start": [9999750, 10000250], "end": [10004750, 10005250]}}
```

```
cn.NC_000007.14:9999750_10000250:10004750_10005250:1        one copy
cn.NC_000007.14:9999750_10000250:10004750_10005250:3_       three or more copies
cn.NC_000007.14:_10000250:10004750_:1                       inner bounds only; each range's outer side is open
cx.NC_000007.14:9999750_10000250:10004750_10005250:loss     the same segment as a change
```

The inner-bounds-only form satisfies the bound rule (section 2): both endpoints are present, and each endpoint's range keeps one defined bound. This is where ranged endpoints usually belong (O-5).

### 4.11 CopyNumberChange (VRS CopyNumberChange page)

```json
{"type": "CopyNumberChange", "copyChange": "low-level gain",
 "location": {"sequenceReference": {"refgetAccession": "SQ.jdEWLvLvT8827O59m1Agh5H3n6kTzBsJ"},
              "start": 44905795, "end": 44909393}}
```

```
cx.SQ.jdEWLvLvT8827O59m1Agh5H3n6kTzBsJ:44905795:44909393:low-level-gain
```

### 4.12 Adjacency, inter-chromosomal (VRS Adjacency page)

The page lists the `start: 456` partner first. SPDIR writes the normalized order.

```json
{"type": "Adjacency", "adjoinedSequences": [
  {"sequenceReference": {"id": "NC_000002.11", "refgetAccession": "SQ.9KdcA9ZpY1Cpvxvg8bMSLYDUpsX6GDLO"}, "start": 456},
  {"sequenceReference": {"id": "NC_000001.10", "refgetAccession": "SQ.S_KjnFVz-FE7M0W6yoaUDgYxLPc1jyWU"}, "end": 123}]}
```

```
aj.NC_000001.10:>123:NC_000002.11:<456:
```

### 4.13 Adjacency with linker (first component of the VRS DerivativeMolecule page)

```
aj.NC_000001.10:>123:NC_000002.11:<500:GTC
```

### 4.14 Adjacency, reverse-complement join (VRS Adjacency page figure)

Both partners extend in the same direction, so both are `start`-defined:

```
aj.NC_000001.<v>:<87337011:NC_000010.<v>:<36119127:
```

### 4.15 Inversion as two intra-chromosomal adjacencies (SPDI-SV v0.4 §8.5, *illustrative*)

VRS has no Inversion class. An inversion of `[30000000, 30120000)` consists of two junctions. S2 is written out even though it repeats S1.

```
SPDI-SV v0.4  NC_000002.12:30000000:120000:<INV>|SVLEN=120000
SPDIR v2    aj.NC_000002.12:>30000000:NC_000002.12:>30120000:
              aj.NC_000002.12:<30000000:NC_000002.12:<30120000:
```

### 4.16 Translocation (SPDI-SV v0.4 §8.8 / Research/ga4gh-spdi.working.jsonc example 1)

v0.4 needed two VCF-style breakend records linked by `MATEID`. In VRS and SPDIR a single junction is a single `aj.`:

```
aj.NC_000002.11:>43218866:NC_000008.10:>119833868:
```

Grouping several junctions into a derivative molecule would use the VRS `dm.` prefix (O-4); its SPDIR syntax is still open (section 8.2).

### 4.17 Adjacency with imprecise breakpoints (*illustrative*, built on 4.16)

A ranged endpoint keeps its direction symbol, which comes first. The symbol still says whether the partner leads into or away from the junction, and the range says where along the sequence the junction may fall.

```
aj.NC_000002.11:>43218860_43218866:NC_000008.10:>119833868_119833874:    microhomology: 6 shared bases (VRS homology: true)
aj.NC_000002.11:>43218500_43219000:NC_000008.10:>119833500_119834000:    read-pair evidence, ~500 bp windows (VRS homology: false)
aj.NC_000002.11:>43218500_:NC_000008.10:>119833868:                      chr2 end at or after 43218500; outer side open
```

```json
{"type": "Adjacency", "homology": true, "adjoinedSequences": [
  {"sequenceReference": {"id": "NC_000002.11"}, "end": [43218860, 43218866]},
  {"sequenceReference": {"id": "NC_000008.10"}, "end": [119833868, 119833874]}]}
```

Two things to notice:

- **Homology is not carried.** The microhomology and read-pair cases are written the same way, because `homology` is not inherent. Per O-2 this is intended: homology is not part of SPDIR.
- **Symbol first, always.** `>43218500` exact, `>_43218500` open below, `>43218500_` open above (O-9). This replaces the earlier `43218500_>` form, where the underscore sat next to the symbol.

---

## 5. Repeats: why the state is a length, not a unit count

Tim proposed a unit count (`ATAC×3 → ×5`). VRS rejected that approach, and SPDIR follows VRS (Alex's Lucidchart walkthrough, 2026-11-19):

- **Partial units.** A tract need not end on a unit boundary. `[CAG]19CA` (Reece Hart's slide) and section 4.2 (2⅓ × CAG) have no integral count.
- **Several candidate units.** CAG, AGC and GCA describe the same tract equally well (the CTC/TCC/CCT problem in #48). A unit count asserts a choice the data does not support. RLE records only the observed `length` and the smallest `repeatSubunitLength`. The unit sequence can be derived from the reference (the first R bases of the location), and tools can report counts for any unit they choose.
- **No hidden normalization.** Section 4.4 shows a flank that silently changes the region and length. RLE comes out of the fully-justified algorithm. A hand-written unit count does not.

**R is an integer, not a literal unit.** Writing `CTC` in R would add information that VRS does not hold, and the value would not survive a round-trip. Larry suggested a writeup of this argument for publication.

## 6. Round-trip and conformance

**SPDIR → VRS.**

1. **Resolve S** (and S2 for `aj.`) to a refget accession, because S is only a reference (section 1, item 7). Look it up through SeqRepo or a refget service's aliases, or generate it from the sequence (`SQ.` + sha512t24u). An S already written as `SQ.…` is used as is.
2. Build the object from the field table for the prefix. For `aj.`, map the direction symbols: `>` to `end`, `<` to `start`. On a circular sequence, rewrite a negative PS to *n* + PS first, using the length from step 1 (section 2).
3. Compute the `ga4gh:` identifier. This step depends on step 1.

Steps 2 and 3 work offline; step 1 needs a sequence source unless S is already a refget accession.

**VRS → SPDIR.** Normalize the VRS object first (fully-justified for Alleles, ordered for Adjacencies). Then write one field per inherent property. For S, either write the refget accession directly (`SQ.…`) or map it to a more readable identifier, such as a RefSeq accession, through an alias lookup. One sequence has many aliases, and which one is written does not change the VRS digest.

| VRS class | Inherent properties (VRS 2.0) | SPDIR fields |
|---|---|---|
| Allele | `location`, `state` | S, PS, PE ← location; St, R ← state |
| SequenceLocation | `sequenceReference`, `start`, `end` | S (a reference, resolved to `refgetAccession`), PS, PE |
| LiteralSequenceExpression | `sequence` | St (letters) |
| ReferenceLengthExpression | `length`, `repeatSubunitLength` (`sequence` not inherent) | St (length, or literal), R |
| LengthExpression | `length` | St (number), R empty |
| CopyNumberCount | `location`, `copies` | S, PS, PE, field 4 |
| CopyNumberChange | `location`, `copyChange` | S, PS, PE, field 4 (token) |
| Adjacency | `adjoinedSequences`, `linker` (`homology` not inherent) | S1, C1, S2, C2, linker |

**What a conformant SPDIR expression guarantees:** a known prefix, the field count for that prefix (five for `va.` and `aj.`, four for `cn.` and `cx.`), PS and PE present for location-based prefixes, start ≤ end (or start > end on a circular sequence, for a location spanning the origin), no negative coordinates in canonical form, a non-empty state for `va.`, and R present exactly when the state is an RLE. It does not guarantee that S resolves: that is checked when the expression is converted to VRS.

---

## 7. Gap analysis against SPDI v1

SPDI v1 (Holmes et al., *Bioinformatics* 36(6):1902, 2020) is `S:P:D:I`. S is an accession, P is a 0-based interbase position, D is the deleted reference sequence (or its length), and I is the inserted sequence. Canonical SPDI applies VOCA fully-justified normalization with literal D and I.

### 7.1 What SPDIR v2 can express that SPDI v1 cannot

| Capability | SPDI v1 | SPDIR v2 |
|---|---|---|
| Precise SNV / MNV / delins / indel | ✅ | ✅ `va.` |
| Repeat tract without spelling out the literal | ❌ literal I only | ✅ RLE `St:R` (4.1, 4.4) |
| Large deletion without the literal | ⚠️ D may be a count, but canonical SPDI spells it out | ✅ RLE `0:len` (4.5) |
| Insertion of unknown sequence, known length | ❌ | ✅ LengthExpression (4.7) |
| Ambiguous allele length (fragment sizing) | ❌ | ✅ ranged LengthExpression (4.8) |
| Imprecise breakpoints (inner/outer bounds) | ❌ | ✅ ranges in PS/PE, usually on `cn.`/`cx.` (3.1 guidance; 4.6, 4.10) |
| Copy-number count | ❌ | ✅ `cn.` (4.10) |
| Copy-number change relative to ploidy | ❌ | ✅ `cx.` (4.11) |
| Novel junctions: translocations, inversion breakpoints, fusions | ❌ | ✅ `aj.`, including a linker (4.12–4.16) |
| Round-trip to a GA4GH computed identifier (`ga4gh:VA.…`) | ⚠️ via the VRS `expressions` field only | ✅ for every inherent property, once S is resolved to a refget accession |
| Protein sequences | ✅ | ✅ `va.` on `NP_` |

### 7.2 What looks different to existing SPDI users

These are the changes Tim warned about: traditional SPDI alleles written with `va.` will not look like SPDI.

| # | Change | SPDI v1 | SPDIR v2 |
|---|---|---|---|
| 1 | Prefix added | `NC_000001.11:…` | `va.NC_000001.11:…` |
| 2 | Field 3 is an **end coordinate**, not deleted sequence or length | `…:40819438:CTCCTCCT:…` | `…:40819438:40819446:…` |
| 3 | The deleted reference sequence is no longer written; it is derived from S/PS/PE, which needs the sequence S refers to | `…:A:G` | `…:12345:12346:G:` |
| 4 | Field 4 may be a **length** rather than a literal, inside repeats and for all deletions | `…:CTCCTCCT:CTCCTCCTCCT` | `…:11:3` |
| 5 | Deletions end in `0:<len>` | `…:ACGTTGCAAT:` | `…:<P>:<P+10>:0:10` |
| 6 | Insertions have PS = PE | `…:P::ACGT` | `…:P:P:ACGT:` |
| 7 | A fifth field (R) exists, empty for most small variants | — | trailing `:` |
| 8 | No-change (reference) alleles | `…:ACG:ACG` | `…:P:P+3:3:3` |

**Conversion rules.**

- **SPDI v1 → SPDIR** is total. Normalize, then compute PE = P + len(D), and write St/R from the VRS state.
- **SPDIR `va.` → SPDI v1** is possible only when PS and PE are integers and St is a literal or an RLE. Reconstructing D, and I for an RLE without its literal, requires a reference lookup.
- **Not convertible:** ranges, `LengthExpression`, `cn.`, `cx.` and `aj.` have no SPDI v1 form.

A bare `S:P:D:I` expression without a prefix remains SPDI v1. The prefix is what tells a reader which model applies.

### 7.3 What SPDIR v2 still does not express

| Gap | Source | Disposition |
|---|---|---|
| A self-contained sequence reference | VRS `refgetAccession` | By design: S may be any identifier, for readability, so building a full VRS object needs a lookup or generation of the refget accession (section 1, item 7) |
| Open-ended VRS `SequenceLocation` (an absent start or end, not a range with an open side) | VRS allows it | Excluded by the bound rule (section 2). VRS → SPDIR is not total for these. |
| `Adjacency.homology` / evidence flag | Tim's proposal | Out by design: not inherent, so not part of SPDIR (O-2) |
| Terminus, DerivativeMolecule, CisPhasedBlock (haplotype) | VRS 2.0 (draft / trial use) | Prefixes `tm.`, `dm.`, `cpb.` come from the VRS identifier table (O-4); their SPDIR fields and list syntax are open (section 8.2) |
| Literal repeat unit (e.g. `CAG`) | #48 discussion | Out by design: not a VRS property; derivable from the reference (section 5) |
| SV type labels (`<DUP:TANDEM>`, `<INV>`), MEI family, `EVENT`/`MATEID` | SPDI-SV v0.4 | Not inherent. Event grouping belongs in the containing record, or in a future `dm.` expression. |
| Empty-literal linker vs no linker | VRS `linker` | Both would write as an empty field, and an empty field means absent (O-3), so an empty-literal linker cannot be written. The O-3 answer addressed the `va.` state only. |

---

## 8. Open questions

### 8.1 Answered (Alex Wagner, 2026-12-05)

Alex answered all nine questions of the 2026-12-04 draft in a comment on the worked-examples deck. The answers are applied throughout this draft.

| ID | Question (2026-12-04 draft) | Answer | Applied in |
|---|---|---|---|
| O-1 | Mark interbase explicitly, so that values are not pasted into 1-based tools? | Not marked in the notation, as in BED files, which have used interbase for years without marking it. A UI may show it. | §1 |
| O-2 | Where does the homology/evidence flag go for `aj.`? | Homology is not an inherent property, so it is not part of SPDIR. | §3.4, §4.17, §7.3 |
| O-3 | Empty literal: empty St means `""` for `va.`, while an empty linker means "absent" for `aj.` | An empty state is not allowed. A deletion is an RLE of length 0. Empty means absent, with no exceptions. | §1, §2, §3.1, §4.6, §6 |
| O-4 | Prefixes for `tm.`, `dm.`, `cpb.` and list syntax | Use the VRS computed-identifier table, which is the full list. A haplotype is `cpb.` (CisPhasedBlock). | §1, §4.16, §7.3 |
| O-5 | Ranged start and end on `va.`: guidance or policy? | Implementation guidance, not policy. Ranges in Alleles are sometimes appropriate. | §3.1, §4.6, §4.8, §4.10, §7.1 |
| O-6 | `copyChange` token form | Hyphenated labels, mirroring the VRS spec. | §3.3 |
| O-7 | S: RefSeq accession, refget `SQ.`, or both | Any sequence identifier, such as a refget `SQ.` identifier or a RefSeq accession. No preference is stated. S is a reference that must be resolved for VRS. | §1 (item 7), §2, §4.10, §6 |
| O-8 | Revisit "always five fields" | As many fields as each type needs. `cn.` and `cx.` now have four. | §1, §3.2, §3.3, §4.6, §4.9–4.11, §6 |
| O-9 | Direction symbols on `aj.` coordinates beside open-sided ranges, and the risk of reading `<` and `>` as comparisons | Symbol first, then the coordinate or range: `>43218500`, `>_43218500`, `>43218500_`. | §3.4, §4.12–4.17 |

### 8.2 Still open

These follow from the answers above.

| # | Question | From | Working default in this draft |
|---|---|---|---|
| 1 | A list syntax for `cpb.` and `dm.`, and the fields for `tm.`, `dm.` and `cpb.` | O-4 | Undefined. Alex confirmed the prefixes come from the VRS table, but the original question also asked for a list syntax, which is still undecided. |
| 2 | A `va.` deletion with ranged ends cannot be an RLE: its subunit length is not one integer. Is `0` with R empty, a LengthExpression, right? | O-3 | `0` with R empty, read as `LengthExpression {length: 0}` (section 4.6). Needs confirming. |
| 3 | "As many fields as relevant": a fixed count per prefix, or should trailing empty fields be dropped on each expression? | O-8 | Fixed count per prefix: `va.` and `aj.` keep an empty fifth field, `cn.` and `cx.` have four. The other reading would change `va.` literals like `…:G:` to `…:G`. |

## References

- GA4GH VRS 2.0: Allele, SequenceLocation, Reference Length Expression, Length Expression, CopyNumberCount, CopyNumberChange, Adjacency, Normalization, Computed Identifiers — https://vrs.ga4gh.org/en/2.0/
- Holmes JB, Moyer E, Phan L, Maglott D, Kattman BL. *SPDI: data model for variants and applications at NCBI.* Bioinformatics 36(6):1902–1907 (2020). doi:10.1093/bioinformatics/btz856
- SPDIR DRAFT v1 slides (2026-11-20) and VRS-and-SPDIR slides (2026-10-31): [`../Slides`](../Slides)
- SPDIR v2: Worked Examples (slide deck, updated 2026-12-06 with Alex Wagner's 2026-12-05 answers to O-1 to O-9): https://claude.ai/artifact/U1sbqQSWwUZjFZEF8t7WZ5
- SPDI-SV specification draft v0.4 (removed from the repo in commit f551a13; recoverable from history)
- Discussion: https://github.com/ncbi/dbvar/issues/48
