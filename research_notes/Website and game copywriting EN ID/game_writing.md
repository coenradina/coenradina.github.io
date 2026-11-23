# Writing for video games: UI text, tutorials, feedback, naming and voice (small web, educational and puzzle games)

Scope note. These notes target a small browser block-coding puzzle game that teaches machine-learning terms (Kotakata). Localization craft belongs to another researcher. String constraints that affect localization are included here. Research date 2026-11-07. About 25 search and fetch calls. Several primary sources (Hodent's talk video, Apple HIG, Duolingo's design site, one O'Rourke PDF) did not render, so some points rest on abstracts or search summaries. Each such case is flagged.

## 1. Tutorial and onboarding text: show, don't tell; teach by doing; how much players read

### Takeaway
Practitioner evidence agrees that players skip tutorial text, and that putting the lesson into a constrained first action works much better than explaining it. One small, documented playtest went from 2 of 10 players understanding the rules (text tutorial) to almost all of them (in-play prompt). Celia Hodent's GDC framing splits onboarding into removing barriers, active tutorials and motivation. Zachtronics is the counterexample: a manual can work, but only for a self-selected programmer audience.

### Cited findings
- Abhinav Sarangi's team built a two-rule, two-button game. With a text-heavy tutorial, 2 of 10 playtesters understood the rules. Cutting text raised that to 5 of 10. Moving the lesson into play (a prompt appears when the player first meets the sheriff, and the sheriff keeps coming back until the player lets it pass) raised understanding to "almost 100%". Players tapped quickly through text, and the team's conclusion was that players do not read tutorial text and learn by doing. They also advised against explaining rules to struggling playtesters. — [Game Developer, "No one reads text in a tutorial", 2015](https://www.gamedeveloper.com/business/no-one-reads-text-in-a-tutorial)
- Roblox's design guide says that the more text a player must read, the more likely they are to misread or forget it. It recommends teaching through actions. — [Roblox Creator Docs, Onboarding techniques](https://create.roblox.com/docs/en-us/production/game-design/onboarding-techniques)
- GDevelop cites a Nielsen Norman Group figure that web users read about 20 to 28% of the words on a page. This is a web-reading figure, not a game study. — [GDevelop blog, "Text-Based Game Tutorials Don't Work"](https://gdevelop.io/blog/improve-game-tutorials)
- Celia Hodent (then at Epic Games) gave "The Gamer's Brain, Part 2: UX of Onboarding and Player Engagement" at GDC 2016. It covers common onboarding pitfalls and uses Fortnite examples. Its published outline has three parts: "Discovery: Remove barriers", "Learning: Active Tutorials", "Immersion: About Motivation". — [Class Central listing of the GDC talk](https://classcentral.com/course/youtube-the-gamer-s-brain-part-2-ux-of-onboarding-and-player-engagement-158058); [GDC Vault](https://gdcvault.com/play/1022951/contactUs); [Game Developer announcement, Jan 2016](https://www.gamedeveloper.com/design/attend-gdc-for-epic-insight-into-the-psychology-of-player-engagement)
- A secondary write-up of a Hodent interview says onboarding means more to players when it tells them why a concept is worth learning. This is a paraphrase, not her wording. — [Acagamic onboarding plan (moved page)](https://acagamic.com/blog/2023/game-onboarding-plan/)
- Zachtronics skipped an in-game tutorial for TIS-100 and shipped a manual styled like early-1980s computer documentation, which players were told to print. The studio said a "go read the manual" tutorial looked bad on paper but was "apparently ... pretty effective". Zach Barth tied this to a niche programmer audience. — [Game Developer, "Things we create tell people who we are: Designing Zachtronics' TIS-100"](https://gamedeveloper.com/design/-things-we-create-tell-people-who-we-are-designing-zachtronics-i-tis-100-i-)
- Shenzhen I/O used the same dense-manual approach with story mixed in. Reviews were split. Some players praised the manual and others named it the main barrier for novices. — [Wikipedia, Shenzhen I/O](https://en.wikipedia.org/wiki/Shenzhen_I/O); [GamingOnLinux Steam reception thread](https://gamingonlinux.com/2016/12/the-circuit-building-simulator-shenzhen-i-o-gets-overwhelmingly-positive-reviews-from-steam-users)
- Human Resource Machine teaches through a supervisor character who restates the task and shows sample input and output. An educational analysis says it uses "induction / refinement" as its learning mechanism, and argues the game only partly meets its goals because it gives beginners little support. — [Superjump, "Integrating learning with gameplay in Human Resource Machine"](https://www.superjumpmagazine.com/integrating-learning-with-gameplay-human-resource-machine/)
- Blockly's design guide says conditionals and loops are the hardest blocks for new users. It recommends putting them in separate toolbox categories, and says mutator blocks (configured through a secondary dialog) need explicit instruction and should be avoided in apps for young children. This argues for introducing one hard concept at a time. — [Blockly docs, Block design](https://docs.blockly.com/guides/design/blocks/)
- The Microsoft Style Guide says each step should start with an imperative verb after an optional location phrase ("On the **Design** tab, select **Header Row**."), use one step per action, and fit all steps on one screen. — [Microsoft Style Guide, Writing step-by-step instructions](https://learn.microsoft.com/en-us/style-guide/procedures-instructions/writing-step-by-step-instructions)

### Inferences
- For a block-coding puzzle, the first level can be the tutorial. Give the player one block, one slot and one goal, and limit text to an imperative line that names the action and its location ("Drag **predict** into the empty slot.").
- Introduce one new block or term per level. Blockly's warning about loops and conditionals suggests staging hard concepts separately.
- Put the "why" next to the "how". One sentence on why the concept matters is worth more than paragraphs of mechanics.
- A Zachtronics-style manual or glossary page can exist as optional reference, but it should not be the main way to learn a game aimed at non-programmers.
- Plan to playtest with about five new players per build, as Sarangi's team did, and watch where they skip text.

### Gaps
- I could not watch or read Hodent's GDC 2016 talk or *The Gamer's Brain* directly. Specific claims (for example, about cognitive load, attention limits, or "learning by doing" as her wording) need checking against the book or the GDC Vault video.
- I found no game-specific study measuring what percentage of tutorial text players read. The 20 to 28% figure is from web usability.
- I found no developer postmortem for Lightbot's tutorial or hint design.

## 2. Hints and failure messages in puzzle and educational games

### Takeaway
How feedback is framed has measurable effects on persistence. Rewarding effort and strategy ("brain points") kept more low performers playing, and a robot that blamed itself for bugs got novices through more levels. Hints are not automatically helpful. In Refraction, every one of four hint designs lowered performance compared with no hints, and tutoring research shows that players click through tiered hints to reach the answer. Explanatory feedback ("here is why") generally beats bare right/wrong on transfer and attitude, but results on misconceptions are mixed.

### Cited findings

Framing and growth mindset
- O'Rourke et al., "Brain Points" (CHI 2014). In the fractions game Refraction, points awarded for effort, strategy use and incremental progress made more low-performing children persist, and increased time played, strategy use and perseverance after a challenge, compared with a control. The abstract reports about 15,000 children. — [O'Rourke et al. 2014 PDF](https://grail.cs.washington.edu/wp-content/uploads/2015/08/orourke2014bpa.pdf); [DBLP](https://dblp.uni-trier.de/rec/conf/chi/ORourkeHBDP14.html)
- A follow-up with about 25,000 children found that growth-mindset animations (telling players their brain grows) made many players quit, while brain points encouraged persistence. Awarding brain points at random had no effect. The incentive works only when it rewards the actual behaviour. — [O'Rourke et al. 2016, via Unpaywall](https://unpaywall.org/10.1145%2F2876034.2876040)
- A later paper notes the brain-points system could be gamed by finding easy ways to earn points without learning. — [eScholarship paper](https://escholarship.org/content/qt85d7s4kz/qt85d7s4kz.pdf)
- Lee and Ko (ICER 2011) tested Gidget, a debugging game whose robot is a fallible character that blames itself when the code fails. 116 novice programmers on Mechanical Turk could quit at any time. Those who saw the personified Gidget (communication style, sound, image) finished significantly more levels and played longer, with a mean of 50.1 minutes against 39.4 for the control. The authors conclude that how tool feedback is portrayed affects motivation and learning. — [Lee and Ko 2011 PDF](https://faculty.washington.edu/ajko/papers/Lee2011Gidget.pdf)

Hints
- O'Rourke, Ballweber and Popović, "Hint Systems May Negatively Impact Performance in Educational Games" (L@S 2014). In Refraction, data from about 50,000 students showed that all four hint designs lowered performance compared with a no-hint baseline. Hints that players had to earn slightly increased persistence but did not improve performance. The authors say hint designs that work in intelligent tutoring systems may not transfer to games. — [Search summary of abstract; PDF](https://grail.cs.washington.edu/wp-content/uploads/2015/08/orourke2014hsm.pdf); [DBLP](https://dblp.uni-trier.de/rec/conf/lats/ORourkeBP14.html)
- A CHI 2020 late-breaking paper points out that the Refraction hints did not adapt to the player's partial solution, and proposes progress-aware adaptive hints. — [Drey et al., CHI 2020 LBW](https://www.uni-ulm.de/fileadmin/website_uni_ulm/iui.inst.100/institut/Papers/Prof_Rukzio/2020/Tobias_Drey-Adaptive_Hints-CHI2020_LBW.pdf)
- In tutoring systems, a "bottom-out hint" is the final hint level that gives the answer. "Help abuse" means requesting hints that are not needed, often clicking through levels too fast to read them. The LearnLab wiki treats this as a form of "gaming the system". The often-cited Aleven et al. (2006) Geometry Tutor figure is that students misused help on 36% of actions, or 14% when rapid repeated requests count as one. I saw this figure only in search summaries, not in the original paper. — [LearnLab wiki, Help abuse](https://learnlab.org/research/wiki/index.php/Help_abuse)
- In Aleven et al.'s review "Help helps, but only so much", students who clicked rapidly through hints viewed 68% of the levels before the last one for under one second. The same review describes a "Help Tutor" that gave real-time feedback on how students sought help. — [Aleven et al. 2016 review](https://typeset.io/pdf/help-helps-but-only-so-much-research-on-help-seeking-with-3nwq0kjvus.pdf)
- Shih, Koedinger and Scheines (2008) argue that some bottom-out hint use is productive, because the final hint works as a worked example. They model how to tell that use apart from abuse. — [Shih et al. 2008, EDM](https://www.cmu.edu/dietrich/philosophy/docs/scheines/Shih_Koedinger_Scheines_2008_EDM.pdf)
- A 2026 arXiv chapter says that very fine-grained hint steps can encourage hint abuse. — [arXiv 2603.07311](https://arxiv.org/pdf/2603.07311)
- Human Resource Machine offers task reminders, sample output and hints on some levels. A reviewer found them useful as difficulty rose, though another analysis says beginner support is thin overall. — [Wikipedia, Human Resource Machine](https://en.wikipedia.org/wiki/Human_Resource_Machine); [Superjump](https://www.superjumpmagazine.com/integrating-learning-with-gameplay-human-resource-machine/)

Explanatory versus corrective feedback
- Mayer's multimedia-learning handbook states a "feedback principle": novices learn better with explanatory feedback than with corrective feedback alone. — [Cambridge Handbook of Multimedia Learning, Feedback principle](https://www.cambridge.org/core/books/abs/cambridge-handbook-of-multimedia-learning/feedback-principle-in-multimedia-learning/53CC000F22D0CE12871CF23B6652A07D)
- Moreno (2004), a discovery-learning game: the explanatory-feedback group scored higher on transfer and rated the game as more helpful, with similar interest and motivation to the corrective group. — [SERC summary of Moreno 2004](https://serc.carleton.edu/resources/40398.html)
- Demedts et al., fraction game, 288 fourth graders: both feedback types improved near transfer. Math anxiety dropped in the explanatory adaptive feedback condition, while math motivation fell in the corrective and control groups. The search summary says only the corrective group improved on far transfer, which conflicts with Moreno, so treat it as unresolved. — [Tampere University research portal](https://researchportal.tuni.fi/en/publications/the-effectiveness-of-explanatory-adaptive-feedback-within-a-digit/)
- A 2025 JCAL follow-up found correctness rose more with explanatory adaptive feedback, but misconception errors did not fall in either version. — [JCAL via Crossref](https://api.crossref.org/works/10.1111%2FJCAL.70104)
- A 2026 dissertation using large-scale logs from language-learning games found outcome feedback prompted correct responses more than process feedback overall, and hints were the least effective process feedback, possibly because of working-memory load. Some well-phrased informational and metalinguistic feedback did beat outcome feedback. Wording quality mattered. — [TDX dissertation](https://www.tdx.cat/handle/10803/698092)

### Inferences
- Write failure text that blames the program, not the player, and tell them what happened. Gidget suggests a character can take the blame ("Hmm, my model guessed 'cat' for every picture. I think I skipped a step."). Avoid "Wrong!" and avoid praising intelligence.
- Reward strategy and progress, not just completion. A short line such as "You tried a new order of blocks" is the brain-points idea in text form. Do not add standalone "your brain is growing" messages, which made players quit in the follow-up study.
- Make the first hint level adaptive where possible: point at the part of the player's current program that differs from a solution, rather than giving a generic tip.
- Keep hint tiers few (for example: restate goal, point at the relevant block, show a worked example) and add friction or a short delay before the final tier. Treat the last tier as a worked example with an explanation of why it works.
- Pair every "not quite" with one sentence of why. That explanation is where the ML term gets taught.
- Instrument hint use. The Refraction result means a hint system needs testing against a no-hint build.

### Gaps
- I could not read the full Refraction hint paper (PDF did not render), so I lack details on the four hint designs.
- I found no published writing guidance from Lightbot, Zachtronics or Tomorrow Corporation on failure-message wording.
- Duolingo's public material on its in-lesson correct/incorrect copy did not render. See section 5 for its voice guidance.

## 3. Introducing technical vocabulary without overwhelming players

### Takeaway
Direct evidence on "real term versus friendly term" in games is thin. Block-language designers favour fewer, higher-level blocks with careful wording and simple per-block help, and Scratch's design goal was no prior experience. A reasonable reading of the evidence is: teach the real term, but attach it to a concrete action first, one term at a time, with an always-available plain definition.

### Cited findings
- Blockly favours one high-level block that wraps a whole expression over many low-level ones, optimizes "for the 95% case", and says not to "blindly convert your entire API into blocks". — [Blockly docs, Block design](https://docs.blockly.com/guides/design/blocks/)
- Blockly's guide says its purpose is to get users past the initial learning curve so they can move to text languages. It also makes variable names case-insensitive because novices do not expect `location_X` and `location_x` to differ. — [Blockly, Block vs text-based languages](https://developers.google.com/blockly/guides/design/languages)
- A PPIG 2017 paper on block design advises careful word choice and simple, accessible documentation for each block, and reports that some users found verbose block labels a problem. — [PPIG 2017, Holwerda](https://www.ppig.org/files/2017-PPIG-28th-DC-holwerda.pdf); see also [Google, Tips for Creating a Block Language](https://developers.google.cn/static/blockly/publications/papers/TipsForCreatingABlockLanguage.pdf)
- Scratch's design paper says a central goal was introducing programming to people with no prior experience, which shaped many design decisions. — [Maloney et al. 2010, "The Scratch Programming Language and Environment"](https://scispace.com/pdf/the-scratch-programming-language-and-environment-8306uywoc2.pdf)
- Scratch blocks read as plain-English event phrases ("when clicked", "when key pressed"), and the command palette stays visible to invite exploration. — [Maloney et al. 2008, "Programming by Choice"](https://www.cs.swarthmore.edu/~turnbull/cs91/f09/paper/maloney08.pdf)
- Human Resource Machine teaches assembly-like concepts through office metaphors (an employee carrying boxes from an inbox to an outbox) and an analysis lists "Building Blocks of Programs" as one of its three learning objectives. — [Superjump](https://www.superjumpmagazine.com/integrating-learning-with-gameplay-human-resource-machine/)
- Xbox Accessibility Guideline 101 (summary page) says critical UI text should not require reading ability beyond lower secondary education. The deep-dive page I fetched did not include that line, so the two versions may differ. — [XAG 101 on Microsoft Learn](https://learn.microsoft.com/da-dk/gaming/accessibility/xbox-accessibility-guidelines/101)
- Oppia's writing guide (a learning platform) tells writers to avoid directional words like "above" and "below" in instructions, for screen-reader users. — [Oppia writing style guide](https://github.com/oppia/oppia/wiki/Writing-style-guide)

### Inferences
- Name the block with the real ML term when the term is the learning goal (for example **train**, **predict**, **label**), and put a plain gloss right under it or in a tooltip ("train: show the model examples"). Players learn the term by using it, which matches the learn-by-doing evidence in section 1.
- Introduce each term at the moment it becomes useful, in one level, then reuse it unchanged. Synonyms ("fit", "learn", "train" for the same block) would break the glossary.
- Keep a glossary the player can open, with entries unlocked as terms appear. Write each definition in one sentence at a lower-secondary reading level and give one in-game example.
- Use a concrete metaphor in the level art or narrator text (as Human Resource Machine does with office work), but keep the block label technical so the term carries over to real life.

### Gaps
- I found no controlled study comparing real versus friendly block names in a coding game.
- I found no published reasoning for Scratch's specific label choices, such as "when flag clicked" or "repeat".
- Glossary and tooltip patterns in commercial educational games are mostly undocumented in sources I could reach.

## 4. UI string conventions: verbs, menus, glossaries, length, placeholders, concatenation, fonts

### Takeaway
Use full sentences with named placeholders, never stitched fragments. Budget about 30% extra length. Use verbs for actions and keep one consistent term per concept. For text size and layout, the Xbox Accessibility Guidelines give concrete numbers: at least 18 px body height on PC at 1080p, scalable to 200%, lines of 80 characters or fewer, sentence case available, and left-aligned body text.

### Cited findings
- Sentences should not be built from fragments, because translators cannot see the whole sentence and grammar or word order breaks. — [OpenHarmony docs, Hard coding and concatenation prevention](https://gitcode.com/openharmony/docs/blob/master/en/application-dev/internationalization/l10n-hard-coding-concatenate.md)
- Unreal guidance says concatenation is not localizable and recommends format strings with arguments. — [Unreal Garden, UI localization](https://unreal-garden.com/tutorials/ui-localization/)
- Indexed or named placeholders let translators reorder variables, since word order differs between languages. — [Codemia, parameters in strings.xml (Android)](https://codemia.io/knowledge-hub/path/are_parameters_in_stringsxml_possible_duplicate); [Highrise localization docs](https://create.highrise.game/learn/studio/create/scripting/advanced/localization)
- Keep placeholder indexes stable, because renumbering breaks existing translations. Provide context for every string, including where it appears, plus screenshots. — [Don't Starve Together API docs, localization best practices](https://vietnd69.github.io/dst-api-webdocs/docs/api-vanilla/localization/best-practices)
- One guide recommends designing for 30% longer text, with flexible button sizes and text areas that wrap or scroll. — [IF craft corpus, Localization considerations](https://pvliesdonk.github.io/if-craft-corpus/corpus-docs/audience-and-access/localization_considerations)
- XAG 101 minimum body heights (lowest descender to highest ascender): console 26 px at 1080p and 52 px at 4K; PC 18 px at 1080p and 36 px at 4K; mobile 18 px at 100 DPI, 36 at 200 and 72 at 400. Players should be able to scale text to 200% without losing content. Icons and glyphs scale with text. — [XAG 101 text display deep dive](https://devdocs.xbox.com/build/game-principles/accessibility/xag-deep-dives/xag-101-text-display.md)
- XAG 101 layout rules for text blocks longer than two lines: line width of 80 characters or fewer (40 for CJK), line spacing at least 1.5x, paragraph spacing at least 2x line spacing, letter spacing at least 0.12x font size, word spacing at least 0.16x. Text that scales must stay readable through scrolling, popouts or abbreviations, and must never need two-axis scrolling. — [XAG 101 deep dive](https://devdocs.xbox.com/build/game-principles/accessibility/xag-deep-dives/xag-101-text-display.md)
- XAG 101 also says: offer a sentence-case option instead of ALL CAPS or all lowercase (one- or two-word labels are exempt); align text by language direction rather than centering or justifying; include at least one sans-serif typeface; offer a non-stylized alternative to any stylized font; and make sure fonts include full character sets for every supported language. — [XAG 101 deep dive](https://devdocs.xbox.com/build/game-principles/accessibility/xag-deep-dives/xag-101-text-display.md)
- Microsoft's style guide: use parallel structure in headings ("Create a profile", "Add an account"), start steps with imperative verbs, and say where the action happens before naming the action. — [Microsoft Style Guide](https://learn.microsoft.com/en-us/style-guide/procedures-instructions/writing-step-by-step-instructions)
- Duolingo's brand voice guide lists brief, active, direct and gender-neutral as traits, and lists passive voice, aggressive phrasing and gendered language as things to avoid. — [Duolingo design site, Voice (now redirects)](https://design.duolingo.com/writing/voice)
- A localization style guide can be a short text file or a full document on each character's personality and tone, and translators who have one ask fewer questions. — [Medium, "Why do you need a game localization style guide?"](https://medium.com/indie-localizers-meet-web-app-bot-game-developers/why-do-you-need-a-game-localization-style-guide-44b22b111713)

### Inferences
- Buttons: label with the verb that names the result ("Run", "Reset level", "Next level", "Try again", "Show hint"), not "OK" or "Yes". Pause menus usually need only Resume, Restart level, Settings and Quit to map; keep that order the same everywhere.
- Keep one string table with an ID, the English text, a context note, a maximum length and a list of placeholders for each string. Write "Level {level}: {name}" as one string. For counts, use separate singular and plural strings or ICU plural syntax.
- With a pixel font, check full glyph coverage (accents, Indonesian characters, quotes, ellipsis) early. Offer a readable non-pixel fallback for body text and long hints, as XAG asks for stylized fonts. Test the longest translated strings in the real font at 200% scale.
- Avoid ALL CAPS for anything longer than two words, even if the pixel art style invites it.
- Keep a short terms list (block names, UI verbs, ML terms) and enforce one word per concept across buttons, hints and glossary.

### Gaps
- Apple's Human Interface Guidelines page on alerts did not render, so I cannot cite Apple's current rules on button verbs, OK/Cancel and capitalization.
- I found no source on pixel or bitmap font constraints specifically (cell widths, glyph sets, kerning) for game text.
- I found no published string-length limits for web games, beyond the 30% expansion rule and XAG line widths.

## 5. Character and narrator voice: keeping a mascot consistent; tone documents

### Takeaway
The best public example of a written mascot voice is Duolingo's: a fixed voice (expressive, playful, embracing, worldly), a tone that shifts with the player's state, and rules for how Duo speaks and when to drop the jokes. Research on Gidget shows that a personified, self-blaming character can raise persistence in a coding game. Studios keep voices consistent with a living story bible or style guide that covers tone, language, characters and per-character quirks.

### Cited findings
- Duolingo's guide describes Duo as helpful, persistent and supportive with "a touch of awkwardness", and says he should never come across as negative. His voice is the brand voice turned up: expressive, playful, embracing, worldly. He speaks in text, often signed "Hi, it's Duo", or in speech bubbles, and makes no sounds. Staying in character is treated as essential. — [Duolingo design site, Duo](https://design.duolingo.com/writing/duo)
- Duolingo separates voice (constant) from tone (changes with context). Tone adapts to the reader's state of mind. For serious topics, writers drop the exuberance and exclamation points. — [Duolingo design site, Tone](https://design.duolingo.com/writing/tone); [Voice](https://design.duolingo.com/writing/voice)
- Note: these design.duolingo.com pages now redirect to [Duolingo's blog design hub](https://blog.duolingo.com/hub/design/). The points above come from search summaries of the pages, not a fresh fetch.
- Duolingo built a custom text-to-speech voice for each character and says writing Stories with the characters helped uncover their personalities. — [Duolingo blog, Character voices](https://blog.duolingo.com/character-voices)
- Gidget's personified, self-blaming robot kept novice programmers playing longer and finishing more levels than a neutral version. — [Lee and Ko 2011](https://faculty.washington.edu/ajko/papers/Lee2011Gidget.pdf)
- Human Resource Machine uses a supervisor character to deliver task reminders and hints, which keeps instructional text inside the fiction. — [Wikipedia, Human Resource Machine](https://en.wikipedia.org/wiki/Human_Resource_Machine)
- Game Developer describes a story bible as a "living document" that sets tone, language, characters and narrative summary so the team writes consistently. — [Game Developer, Building a basic story bible for your game](https://www.gamedeveloper.com/design/building-a-basic-story-bible-for-your-game)
- A sample game-writing style guide says recurring characters' punctuation quirks must stay consistent. — [Overfall game writing style guide (Scribd)](https://www.scribd.com/document/348977012/Overfall-GameWritingStyleGuide-pdf)
- The growth-mindset follow-up found that narrator-style "your brain is growing" animations made many players quit. — [O'Rourke et al. 2016](https://unpaywall.org/10.1145%2F2876034.2876040)

### Inferences
- Write a one-page voice sheet for the narrator or mascot: three or four traits with a "this, not that" example for each, a tone table (first try, success, small mistake, repeated failure, hint request, quitting), punctuation rules, and words the character never uses.
- Let the character own mistakes. When a run fails, the mascot or the "model" says what it did wrong, which shifts blame from the player as in Gidget.
- Tone down when the player is stuck. After repeated failures, drop jokes and exclamation marks and give clear, short help, as Duolingo does for serious moments.
- Keep the character out of menus and system UI (Settings, Save, errors that are real bugs). Personality belongs in level text, hints and results, and plain wording works better for controls.
- Do not let the mascot preach about mindset. Reward specific behaviour instead.

### Gaps
- I found no public tone document from a small indie puzzle studio.
- The IGDA Game Writing SIG resources did not come up in searches, so I have nothing to cite from them.
- I found no study on how often a mascot should speak before players start ignoring it.
