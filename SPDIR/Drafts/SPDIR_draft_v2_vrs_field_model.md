# SPDIR Draft Specification v2: the VRS field model

**Status:** working draft for discussion in [ncbi/dbvar#48](https://github.com/ncbi/dbvar/issues/48). Supersedes the field layout in *SPDIR DRAFT v1* (slides, 2026-11-20) and *SPDI-SV v0.4*.
**Date:** 2026-12-04
**VRS reference:** GA4GH VRS 2.0 ([vrs.ga4gh.org/en/2.0](https://vrs.ga4gh.org/en/2.0/)). All JSON examples below come from that site unless they are marked *illustrative*.

> **Prefer a visual walkthrough?** The slide deck [SPDIR v2: Worked Examples](https://claude.ai/artifact/U1sbqQSWwUZjFZEF8t7WZ5) covers the same material, with speaker notes on every slide. It walks through the field model one colour-coded field at a time, sets each example next to its SPDI v1 or earlier-draft form, and ends with the gap analysis and open questions.

## What changed in this revision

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
- replaces the adjacency dash markers (`123456-`, `-156777`) with direction symbols (`123456>`, `<156777`);
- adds the gap analysis against SPDI v1 that was requested at the meeting (section 7).

---

## 1. Principles (provisionally agreed 2026-11-19)

1. **Format.** Every SPDIR expression is `prefix.` followed by exactly five colon-delimited fields: `pre.f1:f2:f3:f4:f5`. An empty field is left empty, with no whitespace. *To be revisited.*
2. **Prefix vocabulary.** The prefix is the lowercase VRS type prefix of the object being expressed: `va.`, `cn.`, `cx.`, `aj.` (section 3). Further prefixes, for example for haplotypes, may follow (section 8).
3. **Losslessness.** SPDIR → VRS → SPDIR must round-trip without loss of any **VRS inherent property**, which is any property that feeds the `ga4gh` digest. Optional, non-inherent properties (`id`, `name`, `aliases`, `extensions`, `expressions`, `digest`, etc.) are out of scope.
4. **One field, one property.** A field always carries the same VRS property for a given prefix. Its meaning never changes with precision, variant size, or variant type.
5. **Interbase.** All coordinates are 0-based interbase, as in SPDI and VRS. That includes both bounds of a range. Whether to mark this in the notation is still open (section 8, O-1).

## 2. Common lexical rules

| Element | Syntax | VRS equivalent |
|---|---|---|
| Sequence (S) | A versioned accession (`NC_000007.14`, `NM_…`, `NP_…`) **or** a refget accession (`SQ.…`) | `SequenceReference` (`refgetAccession`; the RefSeq accession is resolved through SeqRepo or refget) |
| Exact coordinate | `n` (a non-negative integer, without thousands separators) | integer |
| Ranged coordinate | `a_b` | `Range` `[a, b]` |
| Range with one open side | `a_` or `_b` (the open side is left empty) | `Range` `[a, null]` / `[null, b]` |
| Literal sequence | uppercase IUPAC residues (`ACGT…`, amino acids, `*`) | `LiteralSequenceExpression.sequence` |
| Length | integer or ranged integer | `…Expression.length` |
| Empty field | nothing between the colons | property absent (`null`), except in the va. state field (section 3.1) |

Ranges use an underscore, which has no other meaning in SPDIR. A hyphen would read like a minus sign. An open side is simply left out: `3_` means three or more, and `_10000250` means at most 10000250. Because each range now sits in its own field, the underscore no longer separates a start range from an end range as it did in the Nov 20 draft.

**Bound rule (Larry).** For `va.`, `cn.` and `cx.`, **PS and PE are both required**. A range must have at least one integer bound. A fully open endpoint is not allowed. VRS itself allows an open-ended `SequenceLocation` (only `start` or only `end`); SPDIR deliberately does not (see section 7.3).

## 3. Field model by prefix

### 3.1 `va.` — Allele

```
va.S:PS:PE:St:R
```

| Field | VRS property | Allowed values |
|---|---|---|
| S | `location.sequenceReference` | accession |
| PS | `location.start` | coordinate or range |
| PE | `location.end` | coordinate or range |
| St | `state` | sequence expression (see below) |
| R | `state.repeatSubunitLength` | integer when St is a Reference Length Expression, otherwise empty |

**Decoding the state field.** The VRS expression type follows from the syntax of St together with whether R is present. No type tag is needed.

| St contains | R | VRS `state` | Example |
|---|---|---|---|
| letters | empty | `LiteralSequenceExpression {sequence: St}` | `…:G:` |
| letters | integer | `ReferenceLengthExpression {length: len(St), sequence: St, repeatSubunitLength: R}` | `…:CTCCTCCTCCT:3` |
| integer or range | integer | `ReferenceLengthExpression {length: St, repeatSubunitLength: R}` | `…:11:3` |
| integer or range | empty | `LengthExpression {length: St}` | `…:2167:` |
| *(empty)* | empty | `LiteralSequenceExpression {sequence: ""}` | `…::` |

The last row is the one exception to "empty means null". `Allele.state` is required, so an empty St can only mean the empty literal sequence. See O-3.

RLE `sequence` is **not** an inherent VRS property, so writing a repeat with or without its literal sequence gives the same VRS digest. Both forms round-trip. This covers Lon's request to show examples with and without the literal (section 4.4).

> **Guidance (provisional): avoid ranged start and end on `va.`**
>
> SPDIR can write a `va.` allele with a ranged PS or PE, and VRS allows it. But the assays that produce ranged endpoints, such as arrays and read depth, are usually too imprecise for an allele to be useful. Express these variants as copy number instead, choosing by what is known:
>
> | What is known | Use | Field 4 |
> |---|---|---|
> | the exact copy count | `cn.` | an integer, e.g. `1` |
> | a minimum or maximum copy count | `cn.` | an open range, e.g. `3_` (at least 3) or `_1` (at most 1) |
> | only that it is a loss or a gain | `cx.` | `loss`, `gain`, or a finer token (section 3.3) |
>
> This concerns ranged **coordinates** only. A precise location with a ranged **length** in the state, such as a gel-sized repeat (section 4.8), is unaffected. The guidance may become a firm policy, but it is too soon to say (O-5).

### 3.2 `cn.` — CopyNumberCount

```
cn.S:PS:PE:copies:
```

| Field | VRS property | Allowed values |
|---|---|---|
| S, PS, PE | `location` | as for va. |
| field 4 | `copies` | integer or range (`3_` = three or more) |
| field 5 | — | empty |

### 3.3 `cx.` — CopyNumberChange

```
cx.S:PS:PE:copyChange:
```

Field 4 holds one of the eight VRS `copyChange` values. VRS writes these as labels containing spaces, so SPDIR uses a hyphenated, whitespace-free token. The mapping is a fixed, reversible table:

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

The EFO CURIE cannot be used directly because it contains a colon.

### 3.4 `aj.` — Adjacency

```
aj.S1:C1:S2:C2:linker
```

| Field | VRS property | Allowed values |
|---|---|---|
| S1 | `adjoinedSequences[0].sequenceReference` | accession |
| C1 | `adjoinedSequences[0].start` **or** `.end` | `n>` = `end: n` (leads into the junction); `<n` = `start: n` (leads away from it). n may be a range: `a_b>`, `<a_b`; an open side is left empty: `a_>`, `<_b` (section 4.17) |
| S2 | `adjoinedSequences[1].sequenceReference` | accession; **always written**, even when it equals S1 |
| C2 | `adjoinedSequences[1].start` **or** `.end` | as C1 |
| linker | `linker` | literal sequence, or a length for an unknown linker (LengthExpression); empty = no linker |

**Junction direction.** A `>` or `<` on each coordinate says whether that partner leads into the junction or away from it. The symbol sits on the junction side of the number.

- `123456>` is defined by `end`. Reading along the reference, the sequence runs up to 123456 and leads **into** the junction, and on into the other sequence. In VRS terms, an end-defined location extends left.
- `<156777` is defined by `start`. The sequence begins at 156777 and leads **away** from the junction. In VRS terms, a start-defined location extends right.

The symbols mark direction only; they are not comparisons. `<156777` does not mean "less than 156777". A bound of "at most 156777" is the range `_156777`.

**Order.** SPDIR writes adjacencies in VRS normalized order:

1. the first adjoined sequence is end-defined (`n>`);
2. the accessions are equal or in ascending lexicographic order;
3. the coordinates are in ascending order.

This choice between the two candidate notations on the 2026-11-20 slide (shown as written then, with dashes) follows directly from the one-to-one rule:

```
aj.NC_000015.10:123456-:NC_000009.12/-156777::    ← two properties packed in one field; rejected
aj.NC_000015.10:123456-:NC_000009.12:-156777:     ← one property per field; adopted
aj.NC_000015.10:123456>:NC_000009.12:<156777:     ← the adopted form, with v2 direction symbols
```

**Homology.** `Adjacency.homology` is not an inherent property, so the core format does not have to carry it. Tim's evidence-versus-homology flag maps directly onto it. Where to put it is open (O-2).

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
 "state": {"type": "LiteralSequenceExpression", "sequence": ""}}
```

```
Nov 20                 va.NC_000001.11:100000-105000_200000-205000:?::evidence
SPDIR v2, as va.       va.NC_000001.11:100000_105000:200000_205000::          (valid, but discouraged)
```

Each bound is its own field, so P no longer changes meaning (Alex's concern). The `?` and `evidence` markers have no VRS property behind them, so they are dropped (section 7.2).

Following the provisional guidance in section 3.1, this array result is better written as copy number:

```
cn.NC_000001.11:100000_105000:200000_205000:1:        exact count known (one copy remains)
cn.NC_000001.11:100000_105000:200000_205000:_1:       at most one copy
cx.NC_000001.11:100000_105000:200000_205000:loss:     only a loss is known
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

VRS allows this. The location is precise and only the length is ranged, so the guidance in section 3.1 on ranged coordinates does not apply.

### 4.9 Allele, tandem duplication (SPDI-SV v0.4 §8.7, *illustrative*)

A 40 kb tandem duplication of `[25398284, 25438284)` is a reference-derived repeat. The tract doubles, with a subunit equal to the duplicated length.

```
SPDI-SV v0.4  NC_00008.12:25398284:0:<DUP:TANDEM>|SVLEN=40000
SPDIR v2    va.NC_000008.12:25398284:25438284:80000:40000
```

The same event can instead be asserted as `cn.NC_000008.12:25398284:25438284:3:` (diploid baseline) or `cx.…:gain:`. These are different VRS objects that make different claims.

### 4.10 CopyNumberCount (VRS CopyNumberCount page)

```json
{"type": "CopyNumberCount", "copies": [3, null],
 "location": {"sequenceReference": {"refgetAccession": "SQ.jdEWLvLvT8827O59m1Agh5H3n6kTzBsJ"},
              "start": 44905795, "end": 44909393}}
```

```
cn.SQ.jdEWLvLvT8827O59m1Agh5H3n6kTzBsJ:44905795:44909393:3_:
```

**With imprecise bounds** (*illustrative*; the bounds come from the inner/outer-bounds slide in the "VRS-and-SPDIR" deck). Outer bounds 9,999,750 and 10,005,250; inner bounds 10,000,250 and 10,004,750. A ranged start is `[outer, inner]` and a ranged end is `[inner, outer]`.

```json
{"type": "CopyNumberCount", "copies": 1,
 "location": {"sequenceReference": {"id": "NC_000007.14"},
              "start": [9999750, 10000250], "end": [10004750, 10005250]}}
```

```
cn.NC_000007.14:9999750_10000250:10004750_10005250:1:        one copy
cn.NC_000007.14:9999750_10000250:10004750_10005250:3_:    three or more copies
cn.NC_000007.14:_10000250:10004750_:1:                      inner bounds only; outer side open
cx.NC_000007.14:9999750_10000250:10004750_10005250:loss:     the same segment as a change
```

The inner-bounds-only form satisfies the bound rule (section 2), because each range keeps one defined coordinate.

### 4.11 CopyNumberChange (VRS CopyNumberChange page)

```json
{"type": "CopyNumberChange", "copyChange": "low-level gain",
 "location": {"sequenceReference": {"refgetAccession": "SQ.jdEWLvLvT8827O59m1Agh5H3n6kTzBsJ"},
              "start": 44905795, "end": 44909393}}
```

```
cx.SQ.jdEWLvLvT8827O59m1Agh5H3n6kTzBsJ:44905795:44909393:low-level-gain:
```

### 4.12 Adjacency, inter-chromosomal (VRS Adjacency page)

The page lists the `start: 456` partner first. SPDIR writes the normalized order.

```json
{"type": "Adjacency", "adjoinedSequences": [
  {"sequenceReference": {"id": "NC_000002.11", "refgetAccession": "SQ.9KdcA9ZpY1Cpvxvg8bMSLYDUpsX6GDLO"}, "start": 456},
  {"sequenceReference": {"id": "NC_000001.10", "refgetAccession": "SQ.S_KjnFVz-FE7M0W6yoaUDgYxLPc1jyWU"}, "end": 123}]}
```

```
aj.NC_000001.10:123>:NC_000002.11:<456:
```

### 4.13 Adjacency with linker (first component of the VRS DerivativeMolecule page)

```
aj.NC_000001.10:123>:NC_000002.11:<500:GTC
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
SPDIR v2    aj.NC_000002.12:30000000>:NC_000002.12:30120000>:
              aj.NC_000002.12:<30000000:NC_000002.12:<30120000:
```

### 4.16 Translocation (SPDI-SV v0.4 §8.8 / Research/ga4gh-spdi.working.jsonc example 1)

v0.4 needed two VCF-style breakend records linked by `MATEID`. In VRS and SPDIR a single junction is a single `aj.`:

```
aj.NC_000002.11:43218866>:NC_000008.10:119833868>:
```

### 4.17 Adjacency with imprecise breakpoints (*illustrative*, built on 4.16)

A ranged coordinate keeps its direction symbol. The symbol still says whether the partner leads into or away from the junction, and the range says where along the sequence the junction may fall.

```
aj.NC_000002.11:43218860_43218866>:NC_000008.10:119833868_119833874>:    microhomology: 6 shared bases (VRS homology: true)
aj.NC_000002.11:43218500_43219000>:NC_000008.10:119833500_119834000>:    read-pair evidence, ~500 bp windows (VRS homology: false)
aj.NC_000002.11:43218500_>:NC_000008.10:119833868>:                      chr2 end at or after 43218500; outer side open
```

```json
{"type": "Adjacency", "homology": true, "adjoinedSequences": [
  {"sequenceReference": {"id": "NC_000002.11"}, "end": [43218860, 43218866]},
  {"sequenceReference": {"id": "NC_000008.10"}, "end": [119833868, 119833874]}]}
```

Two things to notice:

- **Homology is not carried.** The microhomology and read-pair cases are written the same way, because `homology` is not inherent. This is the concrete case behind O-2.
- **Open sides beside a direction symbol.** `43218500_>` (leads into the junction) and `<_156777` (leads away from it) parse unambiguously. Whether they read clearly enough is O-9.

---

## 5. Repeats: why the state is a length, not a unit count

Tim proposed a unit count (`ATAC×3 → ×5`). VRS rejected that approach, and SPDIR follows VRS (Alex's Lucidchart walkthrough, 2026-11-19):

- **Partial units.** A tract need not end on a unit boundary. `[CAG]19CA` (Reece Hart's slide) and section 4.2 (2⅓ × CAG) have no integral count.
- **Several candidate units.** CAG, AGC and GCA describe the same tract equally well (the CTC/TCC/CCT problem in #48). A unit count asserts a choice the data does not support. RLE records only the observed `length` and the smallest `repeatSubunitLength`. The unit sequence can be derived from the reference (the first R bases of the location), and tools can report counts for any unit they choose.
- **No hidden normalization.** Section 4.4 shows a flank that silently changes the region and length. RLE comes out of the fully-justified algorithm. A hand-written unit count does not.

**R is an integer, not a literal unit.** Writing `CTC` in R would add information that VRS does not hold, and the value would not survive a round-trip. Larry suggested a writeup of this argument for publication.

## 6. Round-trip and conformance

**SPDIR → VRS.** Resolve S to a refget accession. Build the object from the field table for the prefix. For `aj.`, map the direction symbols: `>` to `end`, `<` to `start`.

**VRS → SPDIR.** Normalize the VRS object first (fully-justified for Alleles, ordered for Adjacencies). Then write one field per inherent property.

| VRS class | Inherent properties (VRS 2.0) | SPDIR fields |
|---|---|---|
| Allele | `location`, `state` | S, PS, PE ← location; St, R ← state |
| SequenceLocation | `sequenceReference`, `start`, `end` | S, PS, PE |
| LiteralSequenceExpression | `sequence` | St (letters) |
| ReferenceLengthExpression | `length`, `repeatSubunitLength` (`sequence` not inherent) | St (length, or literal), R |
| LengthExpression | `length` | St (number), R empty |
| CopyNumberCount | `location`, `copies` | S, PS, PE, field 4 |
| CopyNumberChange | `location`, `copyChange` | S, PS, PE, field 4 (token) |
| Adjacency | `adjoinedSequences`, `linker` (`homology` not inherent) | S1, C1, S2, C2, linker |

**What a conformant SPDIR expression guarantees:** five fields, a known prefix, PS and PE present for location-based prefixes, start ≤ end, and R present exactly when the state is an RLE.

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
| Imprecise breakpoints (inner/outer bounds) | ❌ | ✅ ranges in PS/PE, preferably on `cn.`/`cx.` (3.1 guidance; 4.6, 4.10) |
| Copy-number count | ❌ | ✅ `cn.` (4.10) |
| Copy-number change relative to ploidy | ❌ | ✅ `cx.` (4.11) |
| Novel junctions: translocations, inversion breakpoints, fusions | ❌ | ✅ `aj.`, including a linker (4.12–4.16) |
| Round-trip to a GA4GH computed identifier (`ga4gh:VA.…`) | ⚠️ via the VRS `expressions` field only | ✅ for every inherent property |
| Protein sequences | ✅ | ✅ `va.` on `NP_` |

### 7.2 What looks different to existing SPDI users

These are the changes Tim warned about: traditional SPDI alleles written with `va.` will not look like SPDI.

| # | Change | SPDI v1 | SPDIR v2 |
|---|---|---|---|
| 1 | Prefix added | `NC_000001.11:…` | `va.NC_000001.11:…` |
| 2 | Field 3 is an **end coordinate**, not deleted sequence or length | `…:40819438:CTCCTCCT:…` | `…:40819438:40819446:…` |
| 3 | The deleted reference sequence is no longer written; it is derived from S/PS/PE | `…:A:G` | `…:12345:12346:G:` |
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
| Open-ended VRS `SequenceLocation` (only start or only end) | VRS allows it | Excluded by the bound rule (section 2). VRS → SPDIR is not total for these. |
| `Adjacency.homology` / evidence flag | Tim's proposal | Not inherent; open (O-2) |
| Terminus, DerivativeMolecule, CisPhasedBlock (haplotype) | VRS 2.0 (draft / trial use) | Future prefixes (O-4) |
| Literal repeat unit (e.g. `CAG`) | #48 discussion | Not a VRS property; derivable from the reference (section 5) |
| SV type labels (`<DUP:TANDEM>`, `<INV>`), MEI family, `EVENT`/`MATEID` | SPDI-SV v0.4 | Not inherent. Event grouping belongs in the containing record, or in a future composite prefix. |
| Empty-literal linker vs no linker | VRS `linker` | Both write as an empty field (O-3) |

---

## 8. Open questions

| ID | Question | Recommendation in this draft |
|---|---|---|
| O-1 | Mark interbase explicitly, so that values are not pasted into 1-based tools? | Rely on the prefix. A `va.`/`cn.`/`cx.`/`aj.` expression is interbase by definition. |
| O-2 | Where does the homology/evidence flag go for `aj.`? | Keep it out of the core five fields, because it is not inherent. Revisit after reviewing dbVar adjacency use cases (Tim). |
| O-3 | Empty literal: empty St means `""` for `va.`, while an empty linker means "absent" for `aj.` | Accept for `va.`, since state is required. For `aj.`, treat a `""` linker as no linker and ask VRS whether these should normalize together. |
| O-4 | Prefixes for `tm.`, `dm.`, `cpb.` and list syntax (Nov 20 draft, slide 13: `aj.…; aj.…`) | Defer until Alex shares the maintained prefix list. |
| O-5 | Ranged start and end on `va.`: guidance or policy? | Allowed by VRS and by this draft, but discouraged: section 3.1 gives provisional guidance to use `cn.` or `cx.` instead. Whether it becomes a firm policy, for SPDIR or as a dbVar profile (Larry's rule), is too soon to say. Tim estimates more than half of dbVar variants have uncertain boundaries, so this needs deciding before submission rules are written. |
| O-6 | `copyChange` token form | Hyphenated labels (section 3.3), unless VRS settles on EFO codes, in which case use `EFO_0030070`. |
| O-7 | S: RefSeq accession, refget `SQ.`, or both | Both are allowed. The RefSeq accession is preferred for human readability. |
| O-8 | Revisit "always five fields" | Every prefix in this draft fills five slots without overloading any of them. |
| O-9 | Direction symbols on `aj.` coordinates: open-sided ranges beside them (`43218500_>`, `<_156777`), and the risk of reading `<` and `>` as less-than and greater-than | Keep one range rule for every prefix, and say in the spec that `<` and `>` mark direction, not comparison. Revisit if the group finds them error-prone; the alternative is to require both bounds on `aj.` ranges. |

## References

- GA4GH VRS 2.0: Allele, SequenceLocation, Reference Length Expression, Length Expression, CopyNumberCount, CopyNumberChange, Adjacency, Normalization, Computed Identifiers — https://vrs.ga4gh.org/en/2.0/
- Holmes JB, Moyer E, Phan L, Maglott D, Kattman BL. *SPDI: data model for variants and applications at NCBI.* Bioinformatics 36(6):1902–1907 (2020). doi:10.1093/bioinformatics/btz856
- SPDIR DRAFT v1 slides (2026-11-20) and VRS-and-SPDIR slides (2026-10-31): [`../Slides`](../Slides)
- SPDI-SV specification draft v0.4 (removed from the repo in commit f551a13; recoverable from history)
- Discussion: https://github.com/ncbi/dbvar/issues/48
