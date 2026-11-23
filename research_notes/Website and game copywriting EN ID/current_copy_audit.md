# Current copy audit: aastr.id portfolio and Kotakata

Scope: the portfolio repo at `/Users/astridcoenrad/Documents/coenrad` (commit f55a92c, clean tree), the live site https://aastr.id, and the live game https://aastr.id/kotakata/. The Kotakata repo is not on disk. Its copy was read from the deployed bundle `https://aastr.id/kotakata/assets/index-BBk7EAvG.js` (2.95 MB, fetched 2026-11-07). That bundle holds about 1,756 `{id:..., en:...}` string pairs, so this audit samples the game's copy. It does not list every string. No repo files were modified.

Path shorthand below: `src/` means `/Users/astridcoenrad/Documents/coenrad/src/`.

## 1. What copy exists today

### Takeaway
The portfolio is a single English page with seven areas: nav, hero, About ("career cards"), Selected Work, Side Projects, Mentorship and testimonials, and Contact. Easter eggs add a terminal, a fake hack sequence and a pixel pet with speech bubbles. Kotakata is a large bilingual (ID/EN) game with menu UI, stage missions, hints, quizzes, a term notebook, a certificate, and parent and teacher guides. Page metadata on the portfolio is a Figma Make placeholder.

### Cited findings

**Metadata (portfolio)**
- The `<title>` and `og:title` are both "Coenrad". This is the Figma plugin's fallback, because `.figma/make/site.json` sets no title ([vite.config.ts:85](/Users/astridcoenrad/Documents/coenrad/vite.config.ts); [live HTML](https://aastr.id/)).
- The meta and OG description are Figma Make's auto-generated brief, written as an instruction rather than a description: "Showcase professional skills and projects through an engaging, interactive portfolio with gamified elements that highlight expertise and mentorship impact." ([.figma/make/site.json:2](/Users/astridcoenrad/Documents/coenrad/.figma/make/site.json); [live HTML](https://aastr.id/)).
- The site has no `og:image` and no Twitter card tags. `<html lang="en">` ([live HTML](https://aastr.id/); [vite.config.ts:88-89](/Users/astridcoenrad/Documents/coenrad/vite.config.ts)).
- The live JS bundle `index-Ca08r8Bt.js` contains "TLDR; i code", "The tabs kept", "Tell me the odd details" and "too much teal", so the live site matches the repo copy ([live bundle](https://aastr.id/assets/index-Ca08r8Bt.js)).
- An unknown path such as https://aastr.id/does-not-exist-xyz returns the stock GitHub Pages "Page not found" page. The repo has no custom 404 ([live 404](https://aastr.id/does-not-exist-xyz); `public/` holds only icons, the avatar and project images).

**Nav** ([src/components/Navbar.tsx](/Users/astridcoenrad/Documents/coenrad/src/components/Navbar.tsx))
- Logo "AC", "Astrid Coenrad", and the kicker "Software Engineer & Tech Mentor" (lines 43, 49, 54).
- Links: "About", "Selected Work", "Side Projects", "Mentorship", "Say Hello", each prefixed by a decorative `//` (lines 4-8, 69).
- Buttons: "[~] TERMINAL" (line 85), "WORK WITH ME ↵" (lines 92, 135). On mobile the terminal button shows only "[~]" (line 102). The hamburger has `aria-label="Toggle menu"` (line 107).

**Hero** ([src/components/Hero.tsx](/Users/astridcoenrad/Documents/coenrad/src/components/Hero.tsx))
- H1: "I build" plus a typewriter cycling "apps." and "curriculums." During the hack egg it shows "bugs." (lines 74-75, 179).
- Lead: "**Astrid** here. TLDR; i code and teach. if you ever need a software engineer, tech mentor or program manager (or all three), you are in the right place." (line 182).
- Status chip "CURRENTLY: FULL-STACK + GENERATION GIRL" (line 164) and badge "I hid a terminal in here [~]" (line 169).
- Fake code-editor tabs: "AstridProfile.ts", "AI_Class_ASEAN.kt", "GenerationGirl.py", "SemestaIntegrasi.go". The career facts sit inside code comments, for example "// leading curriculum team to create 70+ modules" and "# improving mentor retention by 57%" (lines 10-72). Editor chrome: "SOLARIZED LIGHT v2.4" (line 213) and "Selected: {file} [{lang}]" (line 230).
- Run button: "▶ EXECUTE CODE" / "RUNNING..." (lines 241, 245). Its log reads "Running it. This button is mostly decorative, by the way." then "[OK] It works. A suspiciously rare and pleasant result." (lines 130, 133).
- CTAs "SEE THE WORK ➔" and "WRITE TO ME ✉" (lines 259, 265).
- Stat tiles: "Full-stack / Engineering", "GenGirl / Education Home", "Jakarta / Based In", "3.90 / Binus CS GPA" (lines 272-275).

**About** ([src/components/About.tsx](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx))
- Eyebrow "// git log --graph --oneline", H2 "The tabs kept multiplying.", lead "My engineering work grew from Android into full-stack development. Alongside it, I lead education at Generation Girl and mentor people in tech." (lines 80, 85, 88).
- Four flip cards, each with a title, company, tagline, anecdote and achievement line: Software Engineer, Head of Education, Technical Program Manager, Lead LX Designer (lines 8-53). Card chrome: "INSPECT ↵", "MERGED", "Flip card →", "Commit Log Detail" (lines 109, 126-127, 139).
- Badge panel header "🏆 QUALIFICATIONS, MILESTONES, OTHER USEFUL EVIDENCE", a static "+1,200 XP TOTAL", and six badges such as "Magna Cum Laude (GPA 3.90)" and "BCA Biometric Security" (lines 55-62, 163, 166).

**Selected Work** ([src/components/Projects.tsx](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx))
- Eyebrow "// projects[].filter(real_impact)", H2 "A few things I've worked on.", subhead "Six projects I can explain without opening a pitch deck." (lines 107, 112, 115).
- Filter chips "All", "Product & EdTech", "STEM & AI", "Software & Mobile" (line 85).
- Six project cards, each with a description, tech tags, an XP-bar label and a "result" string. Example: "Built Android features in Kotlin for Female Daily's community app. Clean Architecture was useful. So was remembering that real people tap buttons in strange orders." (line 63). XP-bar labels include "Security Rating", "Scrum Delivery Metric" and "App Stability". Results include "Banking Grade Shield" and "99.9% Crash Free" (lines 17-81).
- Modal: "// A CLOSER LOOK", "CLOSE [X]", "ORGANIZATION:", "RESULT:", "BACK TO PROJECTS ↵" (lines 207-241).

**Side Projects** ([src/components/PersonalProjects.tsx](/Users/astridcoenrad/Documents/coenrad/src/components/PersonalProjects.tsx))
- Eyebrow "// side_projects.filter(built_for_fun)", H2 "Things I build after hours.", subhead "Five personal projects. All of them are live, so you can click around." (lines 72, 77, 80).
- Cards for Kotakata, ccode, openwhen4, Pilah Sampah and Prompt Analyzer, each with a kind, a lowercase tagline and a description. Taglines: "stack blocks, train an AI", "no dress code, just code code", "letters for later", "train an AI to sort trash", "is this prompt any good?" (lines 7-59).
- Kotakata description: "A pixel-art block-coding game for learning machine learning terms, in Indonesian and English. Snap blocks together to collect data, train a small robot and test it, then watch its "brain" learn on a live plot..." (line 12).
- Buttons "OPEN LIVE ↗" and "SOURCE </>" (lines 146, 155). Image alt text is "Screenshot of {title}" (line 101).

**Mentorship** ([src/components/Mentorship.tsx](/Users/astridcoenrad/Documents/coenrad/src/components/Mentorship.tsx))
- Eyebrow "// side_quest: educator_hub()", badge "Tech Mentor Mode: ACTIVE", H2 "I teach by making people make things.", subhead "Lectures have their place. Day one is rarely it." (lines 105, 107, 112, 115).
- Stats "Millions / ASEAN Learners", "50+ / STEM Curriculums", "200+ / Mentors Trained", "+57% / Mentor Retention" (lines 52-57).
- Character card: "▸ Player 1", "Jakarta, ID", "Class: Engineer / Educator", "Writes code, designs curriculums, and keeps programs on schedule." (lines 146-180). The avatar has alt "Pixel art portrait of Astrid", `aria-label="Summon pixel Astrid onto the page"` and `title="Psst. Click me."` (lines 160-166).
- Four skills with one-line details (lines 59-80).
- CTA banner "PLANNING A WORKSHOP OR CURRICULUM?" / "I work on STEM learning, EdTech strategy, and product delivery." / "TELL ME ABOUT IT ↵" (lines 211-222).
- Five LinkedIn testimonials in English, with name, role, context, quote and highlight tags (lines 9-50). Header "// FROM PEOPLE I HAVE WORKED WITH" and "via LinkedIn ↗". The pager shows "←", "{n}/5" and "→" (lines 235-297).

**Contact** ([src/components/Contact.tsx](/Users/astridcoenrad/Documents/coenrad/src/components/Contact.tsx))
- Eyebrow "// contact", H2 "Write to me. Tell me the odd details.", lead "Projects, workshops, curriculum work, interesting problems. I read every message." (lines 193-201).
- Form: "// THE BASICS", "+250 XP REWARD", "WHAT IS THIS ABOUT?" with options "Curriculum or EdTech", "Product delivery", "Workshop or talk", "Mentorship or training". Fields "YOUR NAME" (placeholder "e.g. Grace Hopper"), "YOUR EMAIL" ("grace@example.com"), "MESSAGE" ("A little context helps. What are you working on?") (lines 251-331).
- Client validation: "Name required", "Valid email required", "Give me a little more to work with" (lines 112-114). Other errors: "Please complete the anti-spam verification and try again." and "Your note could not be sent. Please try again." (lines 133, 161, 168). There is also a dev-only "Anti-spam verification needs to be configured before publishing." (line 359).
- Submit: "SEND THE NOTE ↵" / "SENDING YOUR NOTE…". Success: "MESSAGE RECEIVED.", "+250 XP · THE FORM HAS DONE ITS ONE JOB", "Thanks. I usually reply within a day.", "SEND ANOTHER NOTE ↵" (lines 217-239, 378-381).
- Sidebar: "LOCATION & TIMEZONE / Jakarta, Indonesia (GMT+7)", "REPLY TIME / Usually within a day", "SPECIALIZATION TAGS", "ELSEWHERE" with GitHub, LinkedIn and Portfolio (aastr.id) links (lines 33-37, 398-443).
- Footer: "© 2026 Astrid · Built with React and too much teal" / "Software Engineer & Tech Mentor" (lines 475-478).
- Server-side messages shown to the user come from the Cloud Function: "Thanks, your note has been sent.", "Too many attempts. Please try again later.", "The form is busy today. Please email hello@aastr.id directly.", "The contact form is temporarily unavailable.", "Anti-spam verification failed. Please try again.", "Please check the form fields and try again.", "Please refresh the page and try again." ([functions/index.js:57,73,85,140](/Users/astridcoenrad/Documents/coenrad/functions/index.js); [functions/validate.js:28,38,42,56](/Users/astridcoenrad/Documents/coenrad/functions/validate.js)).

**Toasts and XP strings** (shown via `+ ${title}` in [src/App.tsx:43](/Users/astridcoenrad/Documents/coenrad/src/App.tsx))
- "Pressed the tempting button (+150 XP)" (Hero.tsx:136), "Turned over a career card (+100 XP)" (About.tsx:69), "Badge Inspected: {label}" (About.tsx:176), "Looked closer at {title} (+100 XP)" (Projects.tsx:95), "Tried {title} (+100 XP)" (PersonalProjects.tsx:63), "Read another testimonial (+50 XP)" (Mentorship.tsx:87), "Summoned pixel Astrid (+150 XP)" (Mentorship.tsx:158), "Sent the form (+250 XP)" (Contact.tsx:165), "Used sudo for networking (+500 XP)", "Asked nicely for secrets (+250 XP)" (TerminalModal.tsx:118,133), "Survived a fake breach (+404 XP)" (HackSequence.tsx:76).

**Terminal easter egg** ([src/components/TerminalModal.tsx](/Users/astridcoenrad/Documents/coenrad/src/components/TerminalModal.tsx))
- Greeting "// The terminal works. I checked." and "Type help for the command list. sudo hire also does something." (lines 22-24).
- Commands help, whoami, skills, projects, exp, sudo hire, easteregg, clear, plus the hidden hack and summon. Each has its own output copy (lines 49-158). The unknown-command message is `I don't know "{cmd}". Try help.` (line 168). The placeholder is "type 'help' or 'sudo hire'..." (line 231). Chrome: "astrid@solarized-terminal:~", "[ESC / CLOSE]", "RUN ↵" (lines 193, 201, 239).

**Hack sequence and pixel pet** ([src/eggs/HackSequence.tsx](/Users/astridcoenrad/Documents/coenrad/src/eggs/HackSequence.tsx), [src/eggs/perchFacts.ts](/Users/astridcoenrad/Documents/coenrad/src/eggs/perchFacts.ts), [src/eggs/PixelPet.tsx](/Users/astridcoenrad/Documents/coenrad/src/eggs/PixelPet.tsx))
- Glitch noise strings such as "ERR_COFFEE_NOT_FOUND", "404: motivation" and "sudo make me a sandwich" (HackSequence.tsx:17-26). Banner "⚠ UNAUTHORIZED ACCESS: bug.exe has entered the portfolio" / "✓ RESPONDER ON SITE: patching…" (line 184). Screen-reader text "Easter egg: the page is pretending to be hacked." (line 206).
- An "INCIDENT REPORT #001" dialog with "Severity: SEV-4 (cosmetic, mostly emotional)", a timeline, "Impact: No data lost. One headline was briefly wrong.", and action items ending in "[ ] Hire the curious visitor who found this". Buttons "WRITE TO ME ✉" and "CLOSE REPORT" (lines 224-270).
- Pet speech bubbles: 25 per-section facts and 3 idle lines, for example "GPA 3.90. I'm more fun than that number suggests." and "I read every message. Even the ones that start with "Dear Sir"." (perchFacts.ts:7-48). Drag reactions "Wheee!" and "Oh!" (PixelPet.tsx:394). aria-labels "Pixel Astrid. Click for a fact about this part of the page, or drag to move her." and "Send pixel Astrid away" (PixelPet.tsx:425, 444).

**LLM prompt (Groq)**
- The only LLM prompt in this repo belongs to the Prompt Analyzer proxy. The portfolio itself has no chatbot or persona. The system prompt is in Indonesian: "Kamu adalah seorang ahli evaluasi prompt AI yang memberikan feedback jujur, spesifik, dan actionable." It scores each framework component 0-2, asks for 2-3 sentences of plain-text feedback per component, and switches output language with a single line: "Seluruh teks feedback dan overall_feedback HARUS dalam Bahasa Indonesia yang jelas dan natural." or "All feedback text and overall_feedback MUST be in clear, natural English." ([functions/analyze.js:42-84](/Users/astridcoenrad/Documents/coenrad/functions/analyze.js)).
- Framework component labels are a mix: ROSES uses English labels ("Role", "Objective", ...) and SIP uses Indonesian ("Siapa saya", "Ingin apa", "Penyajiannya") ([functions/analyze.js:16-18](/Users/astridcoenrad/Documents/coenrad/functions/analyze.js)).
- Analyzer API errors are terse English: "Daily limit reached.", "Service is busy today.", "AI service unreachable.", "AI service error.", "AI returned an unreadable answer." ([functions/index.js:115, 123, 251-252](/Users/astridcoenrad/Documents/coenrad/functions/index.js)).

**Kotakata (live bundle)**
- Static `<html lang="id">`, `<title>Kotakata</title>`, and an Indonesian-only meta description: "Kotakata: susun blok kode, latih AI, dan pelajari istilah machine learning lewat game pixel." No OG tags were found in the HTML ([live HTML](https://aastr.id/kotakata/)).
- Core UI dictionary: tagline "Susun blok, latih AI, isi Buku Kata." / "Stack blocks, train an AI, fill Kata's notebook." Other entries: "▶ JALANKAN" / "▶ RUN", "BERJALAN..." / "RUNNING...", "■ STOP", "↺ BERSIHKAN" / "↺ CLEAR", "⟲ Main dari awal" / "⟲ Start over", "Misi" / "Mission", "Kartu istilah" / "Term cards", "Terkunci" / "Locked", "KUIS KILAT" / "POP QUIZ", "PETUNJUK" / "HINT", "📓 Buku Kata ({n})" / "📓 Kata's notebook ({n})", "Kotakata paling enak dimainkan di laptop atau tablet." / "Kotakata plays best on a laptop or tablet." ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js), object `C` after `kotakata.lang`).
- Robot persona Kata speaks in the first person: "Halo! Aku Kata, robot kelasmu." / "Hi! I'm Kata, your class robot.", "Hai lagi! Kita lanjut belajar, ya." / "Hi again! Let's keep learning.", "Aku simpan di Buku Kata 📓" / "I'll keep it in the notebook 📓", "Mau kutunjukkan tombol-tombolnya dulu?" / "Want me to show you the buttons first?" ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Tutorial strings: "Ketuk ikon di kiri untuk membuka bloknya. Ketuk blok untuk menambahkannya ke programmu, atau seret ke tempat lain." / "Tap an icon on the left to open its blocks..."; "Pindah bolak-balik di sini: Blok untuk menyusun, Hasil untuk melihatku bekerja." ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Hints and feedback: "Robot butuh data. Seret blok ini ke bawah "saat ▶ ditekan"." / "The robot needs data. Drag this block under "when ▶ clicked"."; "Warna itu menjebak: ada burung yang kuning dan katak yang cokelat." / "Colour is a trap here: some birds are yellow and one frog is brown."; quiz "Benar! +1 ⭐ untuk {terms}." / "Correct! +1 ⭐ for {terms}." and "Belum tepat, tapi sekarang kamu tahu. Jawabannya: {answer}" / "Not quite, but now you know. The answer: {answer}"; prediction prompts "Beda dari tebakanmu. Kenapa, ya?" / "Not what you guessed. Why might that be?" ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Destructive confirm: "Mulai lagi dari nol? Blok, progres level, kartu istilah, bintang, dan lencanamu akan dihapus, dan semua penjelasan akan muncul lagi." with "Ya, mulai lagi" / "Batal" ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Structure strings: "Lantai 1 · Level klasik" / "Floor 1 · Classic levels", "Lantai 2 · Sesi baru" / "Floor 2 · New sessions", stage names like "Tahap 4 · Ujian yang curang" / "Stage 4 · The cheating test", level names "Taman Decision Tree", "Bukit Loss", "Kedai Token", and the certificate "SERTIFIKAT KOTAKATA" / "KOTAKATA CERTIFICATE" with "Nama di sertifikat" ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Adult-facing guides: "Panduan guru" / "Teacher's guide", "Panduan orang tua" / "Parent's guide", "Yang bisa Bapak/Ibu katakan" / "What to say", "Kalau anak bilang…" / "If your child says…", "Siswa sering mengira" / "Students often think", curriculum mapping to "KKA Fase D" and "Literasi dan Etika KA" ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- In-game data strings imitate student chat in slang and Javanese ("PR nya banyak bgt capek wkwk", "bijine garapan wis metu", "tgas mtkk klompok jumt") alongside English chat ("mock grades are out on the group", "haha so true") ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Deep links such as https://aastr.id/kotakata/main/s6 return HTTP 404 but serve the Kotakata app HTML, so a 404.html SPA fallback exists. I did not see what the app renders for an unknown route ([live](https://aastr.id/kotakata/main/s6)).

### Inferences
- The portfolio's richest copy sits in places visitors may never open: flip-card backs, the project modal, terminal output, perch facts and the incident report. The always-visible copy is mostly headings, CTAs and chips.
- The portfolio metadata was never written by hand. Every share preview and search result currently shows "Coenrad" plus a design brief.

### Gaps
- I could not render the Kotakata game screens, so I could not check what text is drawn inside the Phaser canvas and how long strings lay out. I also could not tell whether `<html lang>` updates when the player switches language. The bundle shows only the strings themselves.
- I did not inventory every Kotakata string. The bundle has about 1,756 ID/EN pairs, and this audit samples the UI dictionary, hints, quizzes, stage names and guides.
- The Kotakata repo is not on disk, so its source line references are unavailable. Its Blockly block texts (for example "train for %1 rounds") come from the bundle.

## 2. Languages and i18n

### Takeaway
The portfolio is English-only with no i18n layer. Every string is a hard-coded JSX literal or a module-level array. Kotakata is fully bilingual through per-string `{id, en}` objects. It stores the choice in `localStorage` and falls back to the browser language, and its Indonesian side deliberately mixes in English ML terms.

### Cited findings
- The portfolio repo has no i18n library, locale files or `lang` switching (grep for `i18n|intl|locale` in `src/` returned nothing). `lang` is fixed to "en" through the Figma site plugin ([vite.config.ts:89, 120](/Users/astridcoenrad/Documents/coenrad/vite.config.ts)).
- Portfolio copy is stored as inline JSX text plus top-level constant arrays (`NAV_LINKS`, `TABS`, `ROLES`, `BADGES`, `PROJECTS`, `PERSONAL_PROJECTS`, `TESTIMONIALS`, `STATS`, `SKILLS`, `SOCIAL_LINKS`, `PERCH_FACTS`) in each component ([Navbar.tsx:3](/Users/astridcoenrad/Documents/coenrad/src/components/Navbar.tsx), [About.tsx:8,55](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx), [Projects.tsx:10](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx), [Mentorship.tsx:9,52,59](/Users/astridcoenrad/Documents/coenrad/src/components/Mentorship.tsx)).
- Indonesian appears on the portfolio only in proper nouns ("Bina Nusantara University", "PT Semesta Integrasi Digital", "Sekolah.mu", "Pilah Sampah") and in the "Jakarta, ID" chip ([Hero.tsx:23](/Users/astridcoenrad/Documents/coenrad/src/components/Hero.tsx), [Mentorship.tsx:149](/Users/astridcoenrad/Documents/coenrad/src/components/Mentorship.tsx)).
- Server messages are English while the Prompt Analyzer system prompt is Indonesian, with the output language chosen per request (`lang === "id"`) ([functions/analyze.js:44-47](/Users/astridcoenrad/Documents/coenrad/functions/analyze.js)).
- Kotakata language detection: `localStorage.getItem("kotakata.lang")`, else `navigator.language` starting with `id` means Indonesian, else English ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)). A language control exists, labelled with `aria-label: "Language"` ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Kotakata's Indonesian keeps English ML terms with Indonesian affixes: "Robot belum di-training.", "Naikkan temperature-nya", "Targetnya 90% tebakan benar (accuracy).", "Accuracy-nya pasti 0%", "Taman Decision Tree", "Bukit Loss" ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Kotakata's static meta description is Indonesian only, even for English players ([live HTML](https://aastr.id/kotakata/)).
- The portfolio describes Kotakata as "in Indonesian and English" and Prompt Analyzer with the tag "ID / EN" ([PersonalProjects.tsx:12, 54](/Users/astridcoenrad/Documents/coenrad/src/components/PersonalProjects.tsx)).

### Inferences
- Adding Indonesian to the portfolio means first extracting about 300 strings out of JSX into a dictionary. Kotakata's `{id, en}` pattern is the obvious model, since both repos already share `tokens.css` and the check script.
- Kotakata's English-term code-mixing appears to be an intentional teaching choice: the game teaches the English ML vocabulary. Any recommendation should keep that and make it consistent. "di-training" with a hyphen and "temperature-nya" follow standard Indonesian rules for affixing foreign words.

### Gaps
- I could not confirm whether Kotakata's English mode changes `<html lang>` or the meta description at runtime.

## 3. Voice

### Takeaway
Both products use a warm, dry first-person voice with understatement as the main joke ("This button is mostly decorative, by the way."). The portfolio layers three metaphors on top of that voice: developer/terminal, RPG/XP and git. Its capitalization and formality shift between sections. Kotakata's voice is more consistent: friendly second person ("kamu"), a first-person robot guide, and a formal "Bapak/Ibu" register for parents.

### Cited findings
- First person throughout the portfolio ("I build", "I read every message", "I teach by making people make things."). The Mentorship skill details switch to third person: "Runs a pool of 300+ volunteer mentors at Generation Girl." and "Writes code, designs curriculums, and keeps programs on schedule." ([Mentorship.tsx:73, 180](/Users/astridcoenrad/Documents/coenrad/src/components/Mentorship.tsx)).
- Dry, self-deprecating humor repeats across sections: "Much of the work happened between the tickets." ([Projects.tsx:27](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx)), "Banking software has a useful way of discouraging improvisation." ([Projects.tsx:75](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx)), "The tickets were usually the easy part." ([About.tsx:39](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx)), "+250 XP · THE FORM HAS DONE ITS ONE JOB" ([Contact.tsx:222](/Users/astridcoenrad/Documents/coenrad/src/components/Contact.tsx)), "Severity: SEV-4 (cosmetic, mostly emotional)" ([HackSequence.tsx:231](/Users/astridcoenrad/Documents/coenrad/src/eggs/HackSequence.tsx)).
- Developer metaphor in eyebrows and chrome: "// git log --graph --oneline", "// projects[].filter(real_impact)", "// side_projects.filter(built_for_fun)", "// side_quest: educator_hub()", "MERGED", "Commit Log Detail" ([About.tsx:80, 126, 139](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx); [Projects.tsx:107](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx); [PersonalProjects.tsx:72](/Users/astridcoenrad/Documents/coenrad/src/components/PersonalProjects.tsx); [Mentorship.tsx:105](/Users/astridcoenrad/Documents/coenrad/src/components/Mentorship.tsx)).
- RPG metaphor: "Player 1", "Class: Engineer / Educator", "Tech Mentor Mode: ACTIVE", "+1,200 XP TOTAL", XP bars on work projects, XP toasts ([Mentorship.tsx:107, 146, 177](/Users/astridcoenrad/Documents/coenrad/src/components/Mentorship.tsx); [About.tsx:166](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx); [Projects.tsx:188-193](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx)).
- The hero lead switches to all-lowercase chat style ("TLDR; i code and teach. if you ever need...") while every other paragraph uses standard sentence case ([Hero.tsx:182](/Users/astridcoenrad/Documents/coenrad/src/components/Hero.tsx)).
- Testimonials are formal recommendation-letter English ("She balances technical implementation with a strong sense of user experience, ensuring the final product is both functional and intuitive.") next to Astrid's understated voice ([Mentorship.tsx:23](/Users/astridcoenrad/Documents/coenrad/src/components/Mentorship.tsx)). A perch fact makes the contrast explicit: "These are real LinkedIn recommendations. I didn't write them, promise." ([perchFacts.ts:35](/Users/astridcoenrad/Documents/coenrad/src/eggs/perchFacts.ts)).
- Kotakata uses casual Indonesian particles and interjections: "Kenapa, ya?", "Hampir!", "Keren!", "Wah, sekalian dapat bonus ⭐!", "Ayo main!". The English side is plainer: "Close!", "Nice!", "Let's play!" ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Kotakata's failure feedback avoids blame and turns the miss into learning: "Belum tepat, tapi sekarang kamu tahu." / "Not quite, but now you know." ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Kotakata's parent guides use the polite "Bapak/Ibu" register, while the child-facing copy uses "kamu" ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).

### Inferences
- The portfolio's understated humor is its strongest asset and works best in short sentences. The developer, RPG and git metaphors sometimes compete in one section. About has git ("MERGED") plus RPG ("XP") plus a card-flip ("INSPECT ↵"), which makes the voice feel busier than the writing itself.
- Kotakata's voice is more disciplined than the portfolio's: one persona, one address form per audience, consistent hint grammar ("Seret blok ini ke ...").

### Gaps
- No analytics or user feedback was available, so I could not tell which voice elements land with visitors.

## 4. Concrete weak spots

### Takeaway
The portfolio has a handful of real errors (a garbled sentence, generic metadata, unverifiable "metrics" on XP bars), many small inconsistencies (curricula/curriculums, en dash vs hyphen dates, CTA wording for the same action), and layout patterns that will clip Indonesian text (no-wrap button roles, `whitespace-nowrap` nav). Kotakata's English has pluralization bugs from template strings and a few naming inconsistencies.

### Cited findings

**Errors and unclear lines (portfolio)**
- A garbled sentence: "from Kotlin and Clean Architecture at Female Daily to encryption biometric verification BCA." It is missing "and" and "at" ([About.tsx:17](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx)).
- The hero lead uses "TLDR;" with a semicolon and starts sentences with lowercase "i" and "if" ([Hero.tsx:182](/Users/astridcoenrad/Documents/coenrad/src/components/Hero.tsx)).
- The meta description and title are placeholders (see section 1) ([live HTML](https://aastr.id/)).
- XP bars present invented percentages as metrics: "Security Rating" 96, "Scrum Delivery Metric" 95, "App Stability" 90, "Beneficiaries" 98. Results include "Banking Grade Shield" and "99.9% Crash Free" ([Projects.tsx:17-79](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx)). "Banking Grade Shield" is jargon that says nothing measurable.
- "+1,200 XP TOTAL" is a static string that does not match any computed value ([About.tsx:166](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx)). `userXP` starts at 14850 in `App.tsx`, and the only use of it is the declaration ([App.tsx:18](/Users/astridcoenrad/Documents/coenrad/src/App.tsx)).
- The hero status chip "CURRENTLY: FULL-STACK + GENERATION GIRL" leaves out the Technical Program Manager role that About lists as "(2025–Present)" ([Hero.tsx:164](/Users/astridcoenrad/Documents/coenrad/src/components/Hero.tsx); [About.tsx:34](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx)). The nav kicker says "Software Engineer & Tech Mentor", while the hero says "software engineer, tech mentor or program manager".
- The eyebrow "// projects[].filter(real_impact)" implies the side projects below it lack real impact ([Projects.tsx:107](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx)).
- The Contact sidebar links "Portfolio / aastr.id" to the site the visitor is already on ([Contact.tsx:36](/Users/astridcoenrad/Documents/coenrad/src/components/Contact.tsx)).
- "SPECIALIZATION TAGS" is UI jargon as a label ([Contact.tsx:421](/Users/astridcoenrad/Documents/coenrad/src/components/Contact.tsx)).

**Inconsistencies (portfolio)**
- "curricula" in About.tsx:28 and Projects.tsx:39, against "curriculums" in Hero.tsx:55,74, Projects.tsx:40,51-52, Mentorship.tsx:54,68,180 and TerminalModal.tsx:94.
- Date ranges use an en dash in About ("2022–Present", "Feb–Jun 2023", lines 23, 34, 45) and a hyphen in the terminal ("2022-Present", "Feb-Jun 2023", TerminalModal.tsx:102-106).
- "Female Daily" in About.tsx:17 and Projects.tsx:62 against "Female Daily Network" in Mentorship.tsx:37. "Bina Nusantara University" (Hero.tsx:23, TerminalModal.tsx:72) against "Binus" (Hero.tsx:275). "Generation Girl" against "GenGirl" (Hero.tsx:273, TerminalModal.tsx:94).
- The contact action has five names: nav link "Say Hello", nav CTA "WORK WITH ME ↵", hero CTA "WRITE TO ME ✉", Mentorship CTA "TELL ME ABOUT IT ↵", form submit "SEND THE NOTE ↵". The H2 calls the message "Write to me", the form calls it a "note", and the success state calls it a "MESSAGE" ([Navbar.tsx:8, 92](/Users/astridcoenrad/Documents/coenrad/src/components/Navbar.tsx); [Hero.tsx:265](/Users/astridcoenrad/Documents/coenrad/src/components/Hero.tsx); [Mentorship.tsx:222](/Users/astridcoenrad/Documents/coenrad/src/components/Mentorship.tsx); [Contact.tsx:217, 381](/Users/astridcoenrad/Documents/coenrad/src/components/Contact.tsx)).
- CTA trailing glyphs vary with no rule: ↵ ➔ ✉ ↗ </> [X] ([Hero.tsx:259-265](/Users/astridcoenrad/Documents/coenrad/src/components/Hero.tsx); [PersonalProjects.tsx:146, 155](/Users/astridcoenrad/Documents/coenrad/src/components/PersonalProjects.tsx); [Projects.tsx:217, 241](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx)). Close buttons read "CLOSE [X]", "[ESC / CLOSE]" and "CLOSE REPORT".
- Capitalization varies. Most toasts are sentence case ("Turned over a career card"), but one is title case ("Badge Inspected: ...") ([About.tsx:69, 176](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx)). Filter chips use title case "Product & EdTech", contact options use sentence case "Product delivery". Side-project taglines are all lowercase.
- Validation errors swing between terse fragments without periods ("Name required", "Valid email required") and the playful "Give me a little more to work with" ([Contact.tsx:112-114](/Users/astridcoenrad/Documents/coenrad/src/components/Contact.tsx)).
- The hero code-comment copy mixes tense and grammar: "leading curriculum team to create 70+ modules", "improving mentor retention by 57%", "trained 200+ mentors", "led scrum delivery" ([Hero.tsx:39-69](/Users/astridcoenrad/Documents/coenrad/src/components/Hero.tsx)).
- Spelling mixes British "humour" ([perchFacts.ts:21](/Users/astridcoenrad/Documents/coenrad/src/eggs/perchFacts.ts)) with American "ORGANIZATION" ([Projects.tsx:227](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx)). Kotakata's English uses British "colour".

**Accessibility and alt text (portfolio)**
- Work-project images are Unsplash stock photos, but their alt text is the project title, for example "BCA Data Encryption & Biometric Security". That tells screen-reader users they are seeing the actual work ([Projects.tsx:21, 147](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx)).
- The testimonial pager buttons "←" and "→" have no aria-label ([Mentorship.tsx:283-297](/Users/astridcoenrad/Documents/coenrad/src/components/Mentorship.tsx)).
- The terminal input has a placeholder but no label. The mobile terminal button reads only "[~]" ([TerminalModal.tsx:227-233](/Users/astridcoenrad/Documents/coenrad/src/components/TerminalModal.tsx); [Navbar.tsx:102](/Users/astridcoenrad/Documents/coenrad/src/components/Navbar.tsx)).
- Flip cards and badges are clickable `div`s with no role or keyboard handling, so their copy ("INSPECT ↵", "Flip card →") promises an action keyboard users cannot take ([About.tsx:95-98](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx); [AchievementBadge.tsx:10-11](/Users/astridcoenrad/Documents/coenrad/src/components/ui/AchievementBadge.tsx)).

**Concatenated and hard-coded strings (portfolio)**
- Toasts are built as `+ ${title}`, with the XP amount hard-coded inside each title string ("(+150 XP)") and also passed separately as a number ([App.tsx:43](/Users/astridcoenrad/Documents/coenrad/src/App.tsx); [Hero.tsx:136](/Users/astridcoenrad/Documents/coenrad/src/components/Hero.tsx)). The amount can drift from the number, and the strings cannot be translated as whole sentences.
- `Looked closer at ${project.title}`, `Tried ${title}`, `Badge Inspected: ${badge.label}` and `Screenshot of ${project.title}` each embed a noun in an English word order ([Projects.tsx:95](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx); [PersonalProjects.tsx:63, 101](/Users/astridcoenrad/Documents/coenrad/src/components/PersonalProjects.tsx); [About.tsx:176](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx)).
- The H2s split the sentence across a styled `<span>` ("A few things <span>I've worked on.</span>"), so a translation must keep two separately styled halves ([Projects.tsx:112](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx); [About.tsx:85](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx)).
- The counts "Six projects..." and "Five personal projects..." are hard-coded and will go stale when the arrays change ([Projects.tsx:115](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx); [PersonalProjects.tsx:80](/Users/astridcoenrad/Documents/coenrad/src/components/PersonalProjects.tsx)).
- The hack sequence restores "I build apps." by name and quotes the hero ([HackSequence.tsx:257](/Users/astridcoenrad/Documents/coenrad/src/eggs/HackSequence.tsx)). A translated hero would need a matching edit there.

**Text-expansion risks (portfolio, for Indonesian)**
- `type-button` and `type-button-lg` are defined as "no wrap" ([DESIGN.md:79-80](/Users/astridcoenrad/Documents/coenrad/DESIGN.md)). Any longer Indonesian button label will overflow its border instead of wrapping.
- The desktop nav packs five `whitespace-nowrap` links, two buttons and the name block into one `h-16` row from the `md` breakpoint (768px) up ([Navbar.tsx:36, 60-93](/Users/astridcoenrad/Documents/coenrad/src/components/Navbar.tsx)). The kicker "Software Engineer & Tech Mentor" is `lg:whitespace-nowrap` (line 52).
- The typewriter word is `whitespace-nowrap` inside `type-display` (72px at lg) ([Hero.tsx:110](/Users/astridcoenrad/Documents/coenrad/src/components/Hero.tsx)). A longer Indonesian word such as "kurikulum." will push width on small screens.
- The flip-card back is `position: absolute; inset: 0` inside a `min-h-[320px]` card ([index.css:118-122](/Users/astridcoenrad/Documents/coenrad/src/index.css); [About.tsx:97](/Users/astridcoenrad/Documents/coenrad/src/components/About.tsx)). Longer anecdotes will overflow the back face, because the front face sets the height.
- Uppercase eyebrows and labels at 11-12px (`type-eyebrow`, `type-micro`) on chips placed with absolute positioning over images (project category and company chips) have no room to grow ([Projects.tsx:150-160](/Users/astridcoenrad/Documents/coenrad/src/components/Projects.tsx); [PersonalProjects.tsx:105-110](/Users/astridcoenrad/Documents/coenrad/src/components/PersonalProjects.tsx)).
- The terminal modal has a fixed `h-[540px]`. It scrolls, so expansion is safe ([TerminalModal.tsx:180](/Users/astridcoenrad/Documents/coenrad/src/components/TerminalModal.tsx)).
- The pixel font VT323 is used only for numbers and game text (`type-pixel*`). Indonesian needs no diacritics, so glyph coverage is not a risk ([DESIGN.md:61, 85-87](/Users/astridcoenrad/Documents/coenrad/DESIGN.md)).

**Kotakata**
- English pluralization bugs from template strings: "Kata works for 1 days" and the block text "train for %1 rounds", which renders "train for 1 rounds". The hint itself quotes it: `For example: put "train for 1 rounds" under the collect blocks.` ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- The same key translates as singular in Indonesian and plural in English: `levels: {id: "Level", en: "Levels"}`. "Coming soon" appears as both "Segera" / "Soon" and "Segera hadir" / "Coming soon" ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- The term collection has several names: "Buku Kata" / "Kata's notebook" / "Notebook" / "ADDED TO THE NOTEBOOK", plus "Kartu istilah" / "Term cards" ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Some English strings drop the framing of the Indonesian. "Pemilik kedai meminta cerita yang pasti berakhir dengan titik..." (the tavern owner asks for...) becomes "Set temperature to 0 and get the bard to finish the sentence with a full stop..." ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Animals are "hewan" in Indonesian and "critters" in English, which is a register shift ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- Shouted labels: "KUIS KILAT", "PETUNJUK", "TANTANGAN BONUS", "▶ JALANKAN". "JALANKAN" is 9 letters against "RUN" at 3, so these buttons need about three times the width in Indonesian ([bundle](https://aastr.id/kotakata/assets/index-BBk7EAvG.js)).
- The meta description exists only in Indonesian and there are no OG tags ([live HTML](https://aastr.id/kotakata/)).

### Inferences
- Fix first, in order of visitor impact: metadata, the garbled About.tsx:17 sentence, the hero lead's casing, stock-photo alt text, and the XP-bar "metrics" that read as invented numbers. These affect credibility more than style does.
- Before translating the portfolio, the concatenated toast and heading strings need restructuring, and the no-wrap button roles need a wrapping fallback or width budget.
- Kotakata already appears to handle Indonesian-first lengths (its default `lang` is `id`). The portfolio's layout was designed around English lengths only.

### Gaps
- I did not render the portfolio in a browser at Indonesian lengths, so the overflow risks above come from reading the CSS and classes. I did not measure them.
- I did not check the Kotakata canvas text for overflow.

## 5. Does any doc define voice or tone rules?

### Takeaway
No. DESIGN.md covers colour, type roles, spacing, shape, layers and inline styles, and it says nothing on voice, tone, capitalization, language or microcopy. The only writing rules nearby are the user's private CLAUDE.md style skills, which govern Claude's output and are not product copy guidelines.

### Cited findings
- DESIGN.md's sections are Colour, Type, Spacing, Shape and depth, Layers, Inline styles. A grep for "voice|tone|copy|language|bahasa|i18n|writing" matches only the word "copy" in the sense of copying a file ([DESIGN.md:4, 13, 50](/Users/astridcoenrad/Documents/coenrad/DESIGN.md)).
- `type-eyebrow` is uppercase through CSS and `type-button` is no-wrap ([DESIGN.md:79-82](/Users/astridcoenrad/Documents/coenrad/DESIGN.md)). These are the only text-presentation rules. Much of the portfolio still hard-codes uppercase in the strings ("WORK WITH ME ↵", "SEE THE WORK ➔"), which duplicates the type role's job.
- AGENTS.md's only copy-related rule is about escaping apostrophes in single-quoted strings ([AGENTS.md](/Users/astridcoenrad/Documents/coenrad/AGENTS.md), "Code quality").
- PROJECT_DOCUMENTATION.md describes features such as the Execute button and XP badges without tone guidance ([PROJECT_DOCUMENTATION.md:67, 82](/Users/astridcoenrad/Documents/coenrad/PROJECT_DOCUMENTATION.md)).
- The original plan mentions copy only for layout: "hero copy scales down" ([plans/design-a-personal-portfolio-federated-lighthouse.md:162](/Users/astridcoenrad/Documents/coenrad/plans/design-a-personal-portfolio-federated-lighthouse.md)).
- The user's global CLAUDE.md says to apply the `bahasa-indonesia` skill to Indonesian answers and the `unslop` skill to English writing. Its scope is Claude's prose, and it explicitly excludes code and file contents ([~/.claude/CLAUDE.md](/Users/astridcoenrad/.claude/CLAUDE.md)).

### Inferences
- Since DESIGN.md is shared between the portfolio and Kotakata, it is the natural home for a short voice and microcopy section. The section should cover person and address form per audience, CTA verb and glyph rules, casing, date and number formats, preferred spellings (curricula or curriculums, US or UK), and the ID/EN code-mixing policy. `scripts/check-design.mjs` could enforce a few of these mechanically, such as banning hard-coded uppercase in strings that already use an uppercase role.

### Gaps
- The Kotakata repo might have its own copy or i18n notes. It is not on disk, so I could not check.
