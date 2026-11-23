# Bilingual EN–ID localization workflow for a solo developer (React/Vite site + small browser game)

Scope note: research done 2026-11-07 with about 17 tool calls. Vendor blogs (Lokalise, Smartling, Gridly, SimpleLocalize, General Translation) sell localization services or tools, so read their advice with that in mind. I could not read the Microsoft Indonesian style guide PDF (binary, no PDF tools on this machine), found no HPI (Himpunan Penerjemah Indonesia) material, and found no GDC talk specific to Indonesian. Those are listed under Gaps.

## Transcreation vs translation, and keeping two voices consistent

### Takeaway
Industry sources converge on a split: translate functional text (UI labels, errors, settings, legal) for consistency, and transcreate persuasive or voice-heavy text (hero copy, taglines, game flavour text, jokes). A transcreation pass starts from a creative brief and voice guide, while translation starts from a glossary and style guide.

### Cited Findings
- UI strings, documentation and legal text are classed as translation work; taglines, ads and landing pages as transcreation — [SimpleLocalize](https://simplelocalize.io/blog/posts/translation-vs-transcreation/); [Lokalise](https://lokalise.com/blog/transcreation-vs-translation/)
- Lokalise's comparison: translation begins with a glossary and style guide; transcreation begins with a creative brief and a brand voice guide; the two are billed differently — [Lokalise](https://lokalise.com/blog/transcreation-vs-translation/)
- Suggested decision test: tag each content type as "precision" or "persuasion"; transcreation is not inherently "better" — [SimpleLocalize](https://simplelocalize.io/blog/posts/translation-vs-transcreation/)
- Common hybrid: localize product UI and docs, transcreate launch and hero messaging — [Smartling](https://smartling.com/blog/six-ways-transcreation-differs-from-translation)
- Conflict: at least one vendor page lists UI/UX copy as ideal for transcreation, against the majority view — [Lokalise](https://lokalise.com/blog/transcreation-vs-translation/) vs [SimpleLocalize](https://simplelocalize.io/blog/posts/translation-vs-transcreation/)
- No formal standard or codified process for transcreation exists; it is practice-based — [Slator](https://slator.com/resources/what-is-the-difference-between-translation-and-transcreation/)

### Inferences
- For a solo bilingual author, "transcreation" mostly means writing the voice-heavy pieces natively in each language from the same brief (intent, audience, tone, what to cut), rather than translating sentence by sentence. Functional strings can be written once and translated, then checked against a glossary.
- A practical consistency device is a short two-column voice sheet: for each language, pronoun choice, formality level, sentence length, humour rules, loanword policy, and 3–5 example lines. The voice should match in intent, not in surface form.
- Pick a source of truth per string: for UI, keep English (or Indonesian) as the key language and flag the other as derived; for marketing copy, treat both as originals and only keep their *meaning* in sync.

### Gaps
- No academic or practitioner source found specifically on how self-translating bilingual writers keep two voices consistent. Advice above is inferred.
- No HPI guidance located.

## Text expansion/contraction EN↔ID; buttons, pixel fonts, fixed-width game UI; pseudo-localization

### Takeaway
There is no reliable corpus figure for EN→ID expansion. The often-quoted number is about 20% longer overall, from weak sources; short strings expand far more in any language pair (IBM figures: 200–300% for strings under 10 characters). Budget roughly 30–40% extra for UI and test with pseudo-localization.

### Cited Findings
- IBM expansion table (English to European languages) by source length: ≤10 chars 200–300%; 11–20 180–200%; 21–30 160–180%; 31–50 140–160%; >70 130% — [W3C: Text size in translation](https://www.w3.org/International/articles/article-text-size)
- W3C layout advice: let text reflow, avoid small fixed-width containers, separate content from presentation, don't abbreviate to fit, check alignment when elements grow at different rates, and short labels in narrow tabs/beside fields are most at risk — [W3C](https://www.w3.org/International/articles/article-text-size)
- "Indonesian takes up 20% more in translation" (blog graph, underlying data not visible; author unsure it holds for tweets) — [Chris Blattman, 2012](https://chrisblattman.com/blog/2012/04/19/graph-of-the-day-tweets-in-translation/)
- Indonesian builds long words by affixation, e.g. "mempertanggungjawabkannya" from several morphemes — [arXiv 2104.08200](https://arxiv.org/pdf/2104.08200.pdf)
- Indonesian localization guidance lists text length as an issue but gives no number — [Globalization Partners](https://www.globalizationpartners.com/?p=21410)
- Game UI: prepare for up to 30% longer text than English and prefer wrapping to two lines over shrinking font size — [Gridly](https://gridly.com/blog/game-ui-design-localization-best-practices)
- Generic e-learning guidance: design containers for up to 35% expansion — [Articulate](https://community.articulate.com/kb/translation-best-practices/understanding-text-considerations-when-localizing-content/1222682)
- Pixel games: Shattered Pixel Dungeon replaced bitmap text with rendered text and handles length problems case by case with translation compromises and UI tweaks — [GitHub issue #7](https://github.com/00-Evan/shattered-pixel-dungeon/issues/7); a low-res pixel-art game used different pixel fonts per script and baked strings into sprites — [Curious Fishing devlog](https://rhythmlynx.itch.io/curious-fishing/devlog/457088/12-localizing-a-low-resolution-pixel-art-game)
- Pseudo-localization replaces source text with accented, padded (~20–40% longer), bracketed text to expose hard-coded strings, truncation, encoding and font-glyph gaps, and clipped diacritics; keep placeholders/tags intact — [SimpleLocalize](https://simplelocalize.io/blog/posts/pseudo-localization-guide); [General Translation](https://generaltranslation.com/en-US/kb/pseudo-localization)
- Unity Localization offers pseudo-loc methods (accenter, expander, character substitutor to flag hard-coded text) — [Unity docs](https://docs.unity3d.com/Packages/com.unity.localization@0.6/manual/Pseudo-Localization-Methods.html)
- Android generates pseudo-locales en-XA (accented + expanded) and ar-XB (RTL) in debug builds — [DEV Community](https://dev.to/anton_antonov/pseudo-localization-for-automated-i18n-testing-31)
- Pseudo-loc does not check grammar, meaning or cultural fit — [SimpleLocalize](https://simplelocalize.io/blog/posts/pseudo-localization-guide)

### Inferences
- Indonesian uses plain Latin letters with no diacritics in standard spelling, so a pixel font that covers ASCII already covers Indonesian glyphs; the accent part of pseudo-loc matters less for EN/ID than the expansion part. Glyph coverage becomes an issue only for loanword names, the rupiah symbol is just "Rp", and typographic quotes/dashes/ellipsis if the font lacks them.
- Expect the worst growth in short buttons and verbs: e.g. "Settings" → "Pengaturan", "Save" → "Simpan" (similar), "Next" → "Berikutnya"/"Lanjut". For fixed-width game UI, keep a per-string max length and pick the shorter natural Indonesian option (often there is one: "Lanjut" vs "Selanjutnya").
- A simple pseudo-loc for a React app: a dev-only locale that wraps each value as `[!! ... !!]` and pads by 40%, generated from en.json by a small script.

### Gaps
- No corpus-measured EN→ID character ratio found. A solo dev can measure it on their own strings (sum of ID length / EN length) once both JSON files exist.
- No Indonesian-specific pixel-font or game UI study found.

## i18n mechanics for React (libraries, plurals, interpolation, Intl, JSON, IDs and context)

### Takeaway
CLDR gives Indonesian a single plural category ("other"), so plural branches collapse; English still needs one/other, so use ICU or the library's plural API anyway and pass the count. Never concatenate fragments. Paraglide compiles messages to tree-shakable functions (light for a small Vite site); react-i18next is the most common runtime option; Lingui and FormatJS are ICU-based with extraction tooling.

### Cited Findings
- CLDR plurals.xml lists `id` in the "1: other" group with ja, zh, th, vi — [CLDR plurals.xml](https://github.com/unicode-org/cldr/blob/master/common/supplemental/plurals.xml)
- WordPress Indonesian translations historically used one/other plurals, which conflicts with CLDR; a maintainer said CLDR is correct (forum reply, secondary) — [WordPress support](https://wordpress.org/support/?p=9897067)
- ICU MessageFormat in Lingui: `{count, plural, one {...} other {...}}`, `=0` exact matches, `#` placeholder, `select`, `selectOrdinal`, custom formatters such as `Intl.ListFormat` — [Lingui: ICU MessageFormat](https://lingui.dev/guides/message-format)
- Lingui explicit vs generated IDs: generated IDs merge duplicates and keep IDs hidden but change when source text changes; explicit IDs (e.g. `modal.buttons.cancel`) stay stable when text changes. Context gives the same source text different IDs ("right" as direction vs correctness) — [Lingui: Explicit vs generated IDs](https://lingui.dev/guides/explicit-vs-generated-ids)
- i18next picks plural suffixes via `Intl.PluralRules` (`_one`, `_other`, etc.); the variable must be named `count` and must be passed, with no fallback to the bare key if omitted; `_zero` overrides for count 0 — [i18next plurals](https://www.i18next.com/translation-function/plurals)
- Paraglide JS compiles messages into tree-shakable ESM functions; React+Vite setup uses `paraglideVitePlugin`, no provider/context; project-reported 47 KB vs 205 KB for 5 locales/200 messages (self-reported benchmark) — [Paraglide JS README](https://github.com/opral/paraglide-js); [inlang](https://inlang.com/m/gerre34r/paraglide-js)
- Indonesian uses comma for decimals and period for thousands; BHASA treats locale-convention errors as an MT error category — [BHASA, arXiv 2309.06085](https://arxiv.org/pdf/2309.06085)

### Inferences
- Local check in Node v24.13.1 (direct observation, not a web source): `Intl.NumberFormat("id-ID")` → `1.234.567,891`; IDR currency → `Rp 150.000`; `dateStyle:"full"` → `Sabtu, 07 November 2026`; medium date+short time → `7 Nov 2026, 14.05` (period as time separator); `Intl.PluralRules("id")` categories → `["other"]` for both cardinal and ordinal; `Intl.ListFormat("id")` → `satu, dua, dan tiga`; `RelativeTimeFormat` -1 day → `kemarin`; compact 1,500,000 → `1,5 jt`. So for a React site, `Intl` covers ID formatting without extra libraries.
- Indonesian has no grammatical plural, and reduplication ("buku-buku") is usually unnecessary after a number ("3 buku", not "3 buku-buku"). In an ICU message the ID side is typically just `{count} buku` in the `other` branch. Reduplication is a stylistic choice for unquantified plurals and should not be generated by code.
- Avoid building sentences from pieces ("You have " + n + " items"): Indonesian word order and particles differ (e.g. adjectives follow nouns, "-nya" suffixes), so one full message with placeholders per sentence is safer.
- Library choice for this scale: Paraglide or a tiny hand-rolled `t()` over two JSON files is enough for a portfolio site plus small game; react-i18next if language detection/caching plugins are wanted; Lingui/FormatJS if ICU plurals and extraction with translator comments matter. All store strings in JSON (Lingui also supports PO).
- Use explicit, descriptive keys (`hero.title`, `game.hud.score`) for a solo project so text edits in either language don't break the other; put translator notes/max length in a sibling field or comment (e.g. `_note`) the build ignores.

### Gaps
- Did not fetch FormatJS/react-intl docs or react-i18next's language detector docs directly; their specifics (e.g. `i18next-browser-languagedetector` caching order, FormatJS `description` field for translator notes) are from general knowledge and unverified here.
- Did not fetch Lingui's "Translator-friendly messages" or catalog-format pages.

## Language selection UX: auto-detect vs toggle, URL structure, hreflang/SEO, persistence, flags

### Takeaway
Google recommends separate URLs per language (subdirectories like `/id/` are fine; `?lang=` parameters are "not recommended"), reciprocal hreflang including self-reference and an `x-default`, no automatic redirects by assumed language or IP, and visible links to the other language. W3C says don't use flags for languages, name languages in their own script, and remember the user's explicit choice (cookie or localStorage).

### Cited Findings
- URL options: subdirectories (`example.com/de/`) are easy and low maintenance; URL parameters (`?loc=de`) are "Not recommended"; Google recommends separate URLs over cookies/browser settings to switch language — [Google: Managing multi-regional sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)
- Avoid automatic redirects based on assumed language; don't adapt by IP; Googlebot mostly crawls from the US without `Accept-Language` — [Google](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)
- Use one language per page for content and navigation; avoid side-by-side translations; link to other language versions from every page — [Google](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)
- hreflang can be given via `<link>`, HTTP header, or sitemap; each version must list itself and all others or tags are ignored; URLs must be fully qualified; use `x-default` for a fallback/selector page; language codes are ISO 639-1 (so `id`), optional region — [Google: Localized versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- Google does not use hreflang or the HTML `lang` attribute to detect page language — [Google](https://developers.google.com/search/docs/specialty/international/localized-versions)
- W3C: server-side negotiation via `Accept-Language` is acceptable but can be wrong, so every page needs visible links to other versions; offer to remember the chosen language via cookie or localStorage, overriding browser settings; don't infer language from IP/location — [W3C: Language negotiation](https://www.w3.org/International/questions/qa-site-conneg)
- W3C: don't use flags for language links; write language names in their own script ("English", "Bahasa Indonesia") — [W3C](https://www.w3.org/International/questions/qa-site-conneg)
- Conflict worth noting: W3C endorses Accept-Language negotiation at a neutral URL; Google warns against auto-redirects. A compromise is to suggest (banner) rather than redirect — [W3C](https://www.w3.org/International/questions/qa-site-conneg); [Google](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

### Inferences
- For a Vite SPA, routes like `/` (English, x-default) and `/id/` with prerendered/static HTML per language are needed for Google to see both; a client-only toggle that swaps text without changing the URL gives search engines only one language.
- Set `<html lang="id">` / `lang="en"` per page anyway for screen readers and hyphenation even though Google ignores it for detection.
- A game embedded at a fixed path can take its language from the site's URL prefix or stored choice, with an in-game toggle that writes the same localStorage key.
- Toggle label: show the *other* language in its own name ("Bahasa Indonesia" / "English", or "ID / EN" text), no flag.

### Gaps
- No source specific to SEO for bilingual *personal* sites; guidance above is general.

## Glossary and style sheet; do-not-translate lists; LLM first drafts and their failure modes in Indonesian

### Takeaway
A termbase plus a short style sheet (pronoun, register, capitalization, loanword policy, number formats) is the core consistency tool even for one person. Evidence on LLM EN→ID errors is thin; available studies point to locale-convention errors (number separators), loss of idiom/connotation, and English words left untranslated; register inconsistency (kamu vs Anda) is a documented problem in open-source UI translations.

### Cited Findings
- KDE Indonesian translators found UI strings mostly using "kamu" where "Anda" was expected, inconsistent capitalization of "anda", and English words left untranslated — [KDE i18n mailing list, 2022](https://mail.kde.org/pipermail/kde-i18n-doc/2022-January/000850.html)
- Microsoft publishes an Indonesian localization style guide (ind-idn) covering its voice; contents not verified here — [Microsoft Indonesian Style Guide PDF](https://download.microsoft.com/download/c/2/8/c2804555-f6ed-4db9-9e3b-ddf754159bd3/ind-idn-StyleGuide.pdf)
- Translation workflows begin with a glossary and style guide — [Lokalise](https://lokalise.com/blog/transcreation-vs-translation/)
- BHASA's MT error typology covers accuracy (additions/omissions), linguistic conventions and locale conventions, noting Indonesian uses comma decimals and period thousands — [BHASA, arXiv 2309.06085](https://arxiv.org/pdf/2309.06085)
- "Beyond BLEU" (Nasution et al., 2025) evaluates small LLMs on EN–ID with an MQM-aligned rubric (morphosyntactic, semantic, pragmatic) and reports GPT-5-as-judge correlating ≈0.82 with expert ratings (preprint figure) — [Preprints.org](https://www.preprints.org/manuscript/202511.1292); [MDPI version](https://mdpi.com/2673-6470/6/1/8)
- NMT of Indonesian idioms captures literal meaning but often misses metaphorical nuance and connotation (reverse direction ID→EN) — [Englisia journal](https://jurnal.ar-raniry.ac.id/index.php/englisia/article/download/24433/10106)
- Learning-site guidance (secondary): "Anda" and Bapak/Ibu for formal contexts; "Anda" can sound distant; "kamu" too informal for strangers — [Sublearn](https://sublearn.com/learn/id/grammar/formal-register)
- MQM-style review dimensions and a translator-facing string template (key, source, context, max_length, screenshot_ref) are common practice in game loc (low-authority template) — [OpenSkillIndex](https://openskillindex.com/skills/alterlab-ieu-alterlab-gameforge-game-localization-manager)

### Inferences
- Solo glossary format: one `glossary.csv` (EN term, ID term, part of speech, note, do-not-translate flag). Do-not-translate candidates: the site name, game title, character names, tech names (React, Figma), and ML terms that Indonesian tech readers use in English.
- Style sheet decisions to make once: "kamu" vs "Anda" (a casual personal site and game likely suit "kamu"; if "Anda", capitalize it consistently); "aku" vs "saya" for first person; loanword policy (unduh vs download, beranda vs home); title case vs sentence case (Indonesian UI usually sentence case).
- Prompting an LLM for drafts: give the glossary, style sheet, the register choice, max length, and screen context per string; ask for 2–3 options for short UI strings. Then review for: formal/bureaucratic tone ("Silakan melakukan ..."), passive constructions copied from English, calques of idioms, English word order, overuse of "Anda", inconsistent terms across strings, wrong number/date formats, untranslated English, and invented reduplication.
- Cheap consistency checks: a script that flags (a) keys missing in one JSON file, (b) placeholder mismatches between EN and ID, (c) glossary EN terms whose ID equivalent is absent in the ID string, (d) strings over their max length, (e) forbidden words ("Anda" if "kamu" is the rule).

### Gaps
- Could not read the Microsoft style guide's pronoun and capitalization rules (PDF extraction failed locally).
- No study isolates formality/register errors of LLMs in EN→ID.
- No HPI style or ethics material found.

## Game-specific localization: string tables, font coverage, line breaking, in-context testing

### Takeaway
Keep all game text in a string table with key, source, translation, context, and max length; prefer wrapping to shrinking fonts; pick fonts per script and verify glyph coverage; and test in context because pseudo-loc and spreadsheets miss layout and meaning problems.

### Cited Findings
- String table fields commonly suggested: key, source_text, context, max_length, screenshot_ref, pluralization rules (practical template, low authority) — [OpenSkillIndex](https://openskillindex.com/skills/alterlab-ieu-alterlab-gameforge-game-localization-manager)
- Prefer splitting into two lines over smaller font; plan for ~30% longer fields; byte-based length checks can matter for some encodings — [Gridly](https://gridly.com/blog/game-ui-design-localization-best-practices)
- Pixel-art game used one pixel font for European languages and separate ones for CJK and Arabic; strings baked into sprites — [Curious Fishing devlog](https://rhythmlynx.itch.io/curious-fishing/devlog/457088/12-localizing-a-low-resolution-pixel-art-game)
- Bitmap-text games hit length issues per language and fixed them case by case — [Shattered Pixel Dungeon #7](https://github.com/00-Evan/shattered-pixel-dungeon/issues/7)
- Character-based languages shorten strings but need larger font sizes, so length and font coverage are planned together — [Translated](https://translated.com/resources/game-ui-translation-without-layout-breakage-or-immersion-loss)
- Avoid abbreviating to fit; if abbreviations are used, give translators an expansion list — [W3C](https://www.w3.org/International/articles/article-text-size)

### Inferences
- For a small browser game with a pixel font, Indonesian needs no new glyphs, but long affixed words (e.g. "dikonfirmasi", "pengaturan") can't be broken mid-word by default; set `overflow-wrap`/`hyphens: auto` with `lang="id"` for DOM text, or implement word wrap with a max-width for canvas text and test the longest ID strings.
- Test loop for a solo dev: (1) pseudo-locale pass, (2) switch to ID and screenshot every screen, (3) play through once in ID reading every string aloud, (4) fix by rewriting shorter Indonesian before touching layout.

### Gaps
- No GDC talk on Indonesian or SEA game localization found in this pass.
- No data on Indonesian-language players' expectations for game register (kamu/Anda/lo-gue) found.
