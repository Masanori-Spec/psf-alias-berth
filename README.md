# PsfAliasBerth

[配布ZIPをダウンロード](./PsfAliasBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Reversible offline expansion of a narrow PSF2 bitmap font's **all individual Unicode aliases** into independent BDF 2.1 encoded glyph records. Preserve source glyph order, alias order, cell bitmaps and original PSF2 bytes. Explicit baseline choice.

## Compatibility evidence

The Linux kbd PSF2 format supports a bitmap font with a sequence of UTF-8 individual Unicode assignments per glyph, optional multi-codepoint sequence assignments and a glyph terminator. Several individual codepoints may refer to one source glyph. BDF can expose individual encodings independently in a bitmap font supported by FreeType. If a simple converter takes only the first alias, the other codepoints disappear.

A normal locally authored two-glyph PSF2 with three mapped codepoints, including an alias pair, gave Pillow/FreeType OSError "unknown file format". The independent ordinary BDF reference had separate glyph records for all three and returned 3/3 exact synthetic cell bitmaps, bbox and advance at 8 px; explicit ascent 6/descent 2. The source was not re-opened in native readers.

An existing psf2bdf.pl example emits the first Unicode entry per glyph and skips sequence handling. This project specifically preserves **every individual alias** (rejects sequences), exact cell bits and explicit source ordinal information for restoration, unlike single-encoding conversion or BdfUnicodeBerth's recoding of pre-existing BDF. No claims about every PSF converter.

## Use

Python 3.10+ standard library only. No font installs, network, paid API or resource download.

~~~
python3 psf_alias_berth.py inspect examples/verification/case-01-source.psf --ascent 6 --accept-individual-bmp-map
python3 psf_alias_berth.py convert source.psf ordinary.bdf receipt.json --ascent 6 --accept-individual-bmp-map
python3 psf_alias_berth.py restore ordinary.bdf receipt.json original.psf
~~~

For your chosen example use the ascent in its receipt/manifest, which can differ from 6. Inspect is for an explicit candidate baseline, not an inference. PSF2 cell bitmaps do not supply a typographic baseline in the supported header. Ascent is a user-supplied choice (1..cell height); descent = height − ascent. BDF glyph box x=0,y=−descent, full source width/height. Device advance equals cell width. At the chosen literal 72-dpi BDF strike, SIZE equals cell height; require SWIDTH=1000·width/height to be exact integer. This is a declared conversion convention, not a claim of PSF physical sizing, historical baseline or visual appearance in every font engine. Explicit author authority for the individual Unicode map and editing rights required. Keep the original and receipt. Outputs must be new paths, exclusive writes are not a multi-file transaction; discard incomplete outputs after I/O error. HOLD exits 2.

## Exact invariant

Every source glyph has one or more assigned individual Unicode codepoints (globally unique in this subset). For each glyph ordinal g and each ordered alias ordinal j, emit its own BDF ENCODING with name GggggAjj, exact fixed cell metrics and identical original packed bitmap bytes. Thus two codepoints of the same PSF source glyph preserve their equal bitmaps; two distinct source glyphs with coincidentally identical pixel patterns retain distinct group IDs. No Unicode inference, normalization, ligature synthesis, scaling of bitmap or remapping to the first alias. Width may be non-byte-aligned; all unused row bits in this profile must be zero.

The inverse accepts only the generated canonical BDF text, validates ordered group/alias ordinal positions, identical alias bitmaps inside each group and metrics, and reconstructs the canonical PSF2 header, original group bitmap array and original UTF-8 individual alias order with one 0xFF terminator per group. The receipt records ascent, counts, source/candidate hashes and authority, no stored source glyph bitmap or full source file. Restoration verifies source digest and re-converts to exact candidate/receipt equality. Hashes verify byte equality, not authenticity. A BDF re-export/editor may change names or order and will HOLD unless bytes still match.

## Narrow profile / HOLD

- PSF2 version 0, magic, exact header size 32, flags=1 (Unicode table), 1..512 glyphs, width/height 1..32, charsize=height·ceil(width/8), input <=1 MB / output <=2 MB. All embedded glyph bytes and table length exact. One to sixteen individual aliases per glyph; 1..4096 total codepoints. Strict UTF-8 and exact 0xFF count; BMP U+0020–U+FFFD excluding C0/C1 control range, surrogates, noncharacters U+FDD0–FDEF. Global duplicate codepoints, unmapped glyphs, supplementary codepoints, 0xFE sequence assignments, extended header, nonzero unused bitmap bits or unsupported flags HOLD. No sequence stripping or lossy normalization.
- Positive explicit ascent <=height, exact SWIDTH divisibility. Output fixed canonical BDF2.1 ISO10646-1; no default character or language/linguistic correctness inferred. Glyph alias order is stored in the generated names/text, not a promise of identical numeric FreeType glyph indices to PSF source ordinals.
- No real console/font extraction, protected/public font assets, personal info, installing fonts, hinting, scaling, unknown format handling or malformed input native tests. Only locally authored trusted ordinary fonts with verified rights. Not a general font validator/security sanitizer. General clients may handle GUI/terminal fallback, combining marks, Unicode layout and baseline differently.

## Reproduce

docs/VALIDATION.md and example JSONs report independent authoring/reader checks (all alias source and BDF records, exact bitmap bits and metrics, byte restoration). FreeType and Pillow only receive normal candidate BDF and independently authored normal BDF reference, never raw PSF/HOLD inputs. The reference sorts by Unicode codepoint and uses separate names/properties, independent of source order. Tests verify codepoint sets and per-character bitmap/metrics, not a particular internal GID number.

~~~
sh tests/verify_release.sh /tmp/psf-alias-replay
~~~

Core and independent oracle use only Python 3.10+. Native replay needs installed system FreeType 2.13.3 and Pillow 13.0.0 (FreeType 2.14.3), no installation or downloads initiated. Report byte equivalence is version-dependent.

## Primary sources

- Linux kbd format documentation: https://github.com/legionus/kbd/blob/0e9573ac68a5742fd9c6892c6e536e86b71f0aa2/docs/doc/font-formats/font-formats-1.html
- kbd PSF2 header: https://github.com/legionus/kbd/blob/0e9573ac68a5742fd9c6892c6e536e86b71f0aa2/src/include/kbd/kfont.h
- X.Org BDF 2.1: https://www.x.org/docs/BDF/bdf.pdf
- FreeType character mapping API: https://freetype.org/freetype2/docs/reference/ft2-character_mapping.html
- Comparison source, psf2bdf.pl implementation: https://gist.github.com/froh/1bb10ce5752f37eefe1b

MIT. The synthetic bitmaps are self-authored.
