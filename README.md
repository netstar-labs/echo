<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="echo -- Match brand squats by sound, not spelling."/></picture>
</p>

<p align="center">
  <a href="#where-it-fits"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-where-it-fits.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-where-it-fits-light.svg"/><img src="./brand/readme/nav-where-it-fits.svg" alt="Where It Fits"/></picture></a>&nbsp;
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-quick-start.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-quick-start-light.svg"/><img src="./brand/readme/nav-quick-start.svg" alt="Quick Start"/></picture></a>&nbsp;
  <a href="#the-precision-choice"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-precision-choice.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-precision-choice-light.svg"/><img src="./brand/readme/nav-precision-choice.svg" alt="Precision Choice"/></picture></a>&nbsp;
  <a href="#documentation"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-documentation.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-documentation-light.svg"/><img src="./brand/readme/nav-documentation.svg" alt="Documentation"/></picture></a>&nbsp;
  <a href="#layout"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-layout-light.svg"/><img src="./brand/readme/nav-layout.svg" alt="Layout"/></picture></a>
</p>

<p align="center">
  <a href="#quick-start"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-primary-secondary-keys.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-primary-secondary-keys-light.svg"/><img src="./brand/readme/card-primary-secondary-keys.svg" width="48.8%" alt="Primary &amp; Secondary Keys"/></picture></a>&nbsp;
  <a href="#where-it-fits"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-edits-glyphs-sound.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-edits-glyphs-sound-light.svg"/><img src="./brand/readme/card-edits-glyphs-sound.svg" width="48.8%" alt="Edits, Glyphs &amp; Sound"/></picture></a>
</p>

---
<!-- markframe:end -->

Phonetic squat detection for Go — **reduce a label to a phonetic code and match on
the sound, not the spelling**, so `fone`/`phone`, `kwik`/`quick`, `zoom`/`zoem` all
collide. Pure Go, **zero dependencies**, embedded rule tables. echo is the
**phonetic** third axis of the matcher family: `snare` measures edits, `unmask`
folds glyph look-alikes, echo folds sound — the one axis no edit- or glyph-metric
can reach, because a homophone can be spelled arbitrarily far from its target.

```go
echo.Metaphone("phone")            // ("FN", "")      — Double Metaphone: primary, optional secondary
echo.Metaphone("Schmidt")          // ("XMT", "SMT")  — a word with two pronunciations forks
echo.Soundex("Ashcraft")           // "A261"          — standard NARA Soundex
echo.Sounds("kwik", "quick")       // true            — both key "KK"
echo.Sounds("paypal", "microsoft") // false
echo.Keys("Schmidt")               // ["XMT" "SMT"]   — the keys to index a brand list by
```

<!-- markframe:block:sec-fits:start -->
<a id="where-it-fits"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-fits.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-fits-light.svg"/><img src="./brand/readme/section-sec-fits.svg" width="100%" alt="01 -- Where It Fits"/></picture>
</p>
<!-- markframe:block:sec-fits:end -->

<!-- markframe:block:echo-axes-table:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/table-echo-axes-table.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/table-echo-axes-table-light.svg"/><img src="./brand/readme/table-echo-axes-table.svg" width="100%" alt="TABLE 1 — THE THREE COMPLEMENTARY BRAND-NAME MATCHING AXES"/></picture>
</p>

<details>
<summary>Copy as Markdown</summary>

| Axis | Package | Method |
| :--- | :--- | :--- |
| `edits` | `snare` | Damerau-Levenshtein (OSA) |
| `glyphs` | `unmask` | UTS-39 confusable skeleton |
| `sound` | `echo` | Double Metaphone / Soundex |

<sub>TABLE 1 — THE THREE COMPLEMENTARY BRAND-NAME MATCHING AXES</sub>

</details>
<!-- markframe:block:echo-axes-table:end -->

A brand monitor scores a candidate on all three and combines the terms; echo is one
term. Feed it the caller-normalised registrable label — echo keys off the ASCII
letters only, so scattered punctuation is transparent (`p.h.o.n.e` keys like
`phone`) — but fold leet/homoglyph substitutions upstream first, since a digit
replacing a letter is dropped, not read as that letter.

<!-- markframe:block:sec-quickstart:start -->
<a id="quick-start"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-quickstart.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-quickstart-light.svg"/><img src="./brand/readme/section-sec-quickstart.svg" width="100%" alt="02 -- Quick Start"/></picture>
</p>
<!-- markframe:block:sec-quickstart:end -->

```go
s := echo.Sounds("fone", "phone")     // true

// Index a brand set by sound, then match candidates in O(1):
index := map[string]string{}
for _, b := range brands {
    for _, k := range echo.Keys(b) {  // one label can have two keys
        index[k] = b
    }
}
for _, k := range echo.Keys(candidate) {
    if brand, ok := index[k]; ok { /* candidate sounds like brand */ }
}
```

```sh
go run ./app/echo phon phone fone quick kwik    # metaphone + soundex per word
go run ./app/echo sounds fone phone             # exit 0 if they sound alike, 1 if not
printf 'night\nnite\n' | go run ./app/echo phon # words on stdin
```

<!-- markframe:block:sec-precision:start -->
<a id="the-precision-choice"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-precision.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-precision-light.svg"/><img src="./brand/readme/section-sec-precision.svg" width="100%" alt="03 -- The Precision Choice"/></picture>
</p>
<!-- markframe:block:sec-precision:end -->

`Sounds` matches on the **Double Metaphone** keys any-to-any (primary or secondary,
either side). It deliberately does **not** fold `Soundex` into the match: Soundex is
a coarser four-slot bucket, and mixing it in would trade the precision this detector
exists to provide for false positives. `Soundex` is exported as its own coder for
callers who want that bucketing explicitly.

<!-- markframe:block:sec-docs:start -->
<a id="documentation"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-docs.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-docs-light.svg"/><img src="./brand/readme/section-sec-docs.svg" width="100%" alt="04 -- Documentation"/></picture>
</p>
<!-- markframe:block:sec-docs:end -->

- **Start here** — [docs/introduction.md](docs/introduction.md) ·
  [docs/executive-summary.md](docs/executive-summary.md)
- **Deep dive** — [docs/architecture.md](docs/architecture.md)
- **Operations** — [docs/userguide.md](docs/userguide.md)
- **Examples** — [example/README.md](example/README.md)

<!-- markframe:block:sec-layout:start -->
<a id="layout"></a>
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/section-sec-layout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/section-sec-layout-light.svg"/><img src="./brand/readme/section-sec-layout.svg" width="100%" alt="05 -- Layout"/></picture>
</p>
<!-- markframe:block:sec-layout:end -->

| File | Purpose |
|---|---|
| [echo.go](echo.go) | `Metaphone`, `Soundex`, `Sounds`, `Keys`, and the shared cleaner |
| [metaphone.go](metaphone.go) | the Double Metaphone engine — a port of Philips' reference (single-token labels) |
| [doc.go](doc.go) | package doc — the third-axis metaphor and the precision choice |
| [app/echo/](app/echo/main.go) | the CLI — `phon` · `sounds` · `version` |

## Scope (v1)

English/Latin phonetic rules (Double Metaphone), exact key match (any-to-any). Out
of scope: language detection, non-Latin phonetics, and a fuzzy phonetic *distance* —
all noted as later refinements, not the smallest capability. See
[docs/architecture.md](docs/architecture.md) § "Deliberately out".

Go module `github.com/netstar-labs/echo`. Standard library only. Build standalone
with `GOWORK=off`.

---

<div align="center">

<sub>Visual modules rendered with [markframe](https://github.com/grassclaw/markframe)</sub>

</div>
