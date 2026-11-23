# English website copywriting and UX writing for designer/developer portfolio sites

Research date: 2026-11-07. Primary sources fetched directly: Mailchimp Content Style Guide, Microsoft Writing Style Guide, GOV.UK A to Z style guide, Atlassian Design System, NN/g. Some items (Polaris, Podmajersky, Yifrah, NN/g link-text article) could not be fetched and are flagged.

## What do established style guides say about voice vs tone, plain language, sentence case, button labels, and error messages?

### Takeaway
The guides agree on a few rules. Voice stays fixed and tone shifts with the reader's emotional state. Write plain, short, front-loaded copy. Use sentence case. Buttons say what happens, verb first. Errors say what went wrong and how to fix it, with no blame and no jokes. Humor is optional, it comes after clarity, and it belongs in success moments, never in error or stress moments.

### Cited Findings

**Voice vs tone**
- Mailchimp: voice stays consistent while tone adapts. Its comparison is that you talk differently at dinner with close friends than in a meeting with your boss. Quote: "Our voice doesn't change much from day to day, but our tone changes all the time." — [Mailchimp Voice and tone](https://styleguide.mailchimp.com/voice-and-tone/)
- Mailchimp voice traits, written as contrast pairs: "smart but not snobbish", "weird but not inappropriate", "wry over farcical, subtle over noisy" ("winking" rather than shouting), "plainspoken over hyperbolic", "translators, not gatekeepers". — [Mailchimp](https://styleguide.mailchimp.com/voice-and-tone/)
- Mailchimp on humor: use it only when it fits and comes naturally. Forced humor can be worse than none. When in doubt, stay straight-faced. Consider the reader's state of mind, and put clarity above entertainment. — [Mailchimp](https://styleguide.mailchimp.com/voice-and-tone/)
- Microsoft: voice is "constant regardless of who we're talking to", and tone ranges "from serious to empathetic to lighthearted" depending on context and "the customer's state of mind." There are three voice principles: warm and relaxed ("Occasionally, we're fun"), crisp and clear ("We write for scanning first, reading second"), and ready to lend a hand. Motto: "Bigger ideas and fewer words." — [Microsoft brand voice](https://learn.microsoft.com/en-us/style-guide/brand-voice-above-all-simple-human)
- Atlassian voice traits: bold, optimistic, "practical, with a wink." Playfulness is added only when it fits. Delight comes after trust and means "little flourishes, not humor or being cheeky." Use the wink when users feel successful, joyful, proud, or relieved. Avoid it when users feel apprehension, confusion, annoyance, fear, anger, or stress, and with deadlines, errors, new users, or new concepts. A playful line may amuse once and annoy on repeat. Playful language may not translate for a global audience. — [Atlassian Voice and tone](https://atlassian.design/foundations/content/voice-tone)
- Atlassian: be more practical when people are overwhelmed, stressed, or blocked by errors. "All UI content should be practical at minimum. Give quick, clear answers and get out of the way." — [Atlassian](https://atlassian.design/foundations/content/voice-tone)

**Plain language and brevity**
- GOV.UK: "All content on GOV.UK should be written in plain English." Its words-to-avoid list includes "utilise" (use "use"), "deploy" (use "use" outside software and military), metaphors like "hub", "portal", "one-stop shop", and "in order to". — [GOV.UK A to Z style guide](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/)
- GOV.UK: "Check sentences with more than 25 words to see if you can split them." Avoid semicolons, because readers often misread them. — [GOV.UK A to Z](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/)
- Microsoft's top 10 tips, with their own before/after pairs:
  - "Bigger ideas, fewer words": "If you're ready to purchase Office 365 for your organization, contact your Microsoft account representative." becomes "Ready to buy? Contact us."
  - "Write like you speak": "Invalid ID" becomes "You need an ID that looks like this: someone@example.com"
  - "Get to the point fast": lead with what matters and front-load keywords.
  - "Revise weak writing": start with a verb, cut "you can", and avoid "there is/are". "You can access Office apps across your devices, and you get online file storage and sharing." becomes "Store files online, access them from all your devices, and share them with coworkers."
  - No end punctuation on headings. Use the Oxford comma.
  - Source: [Microsoft Top 10 tips](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice)

**Contractions (the guides conflict)**
- Microsoft recommends contractions ("it's, you'll, you're, we're, let's") to sound friendly. — [Microsoft Top 10](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice). GOV.UK says the opposite: "Avoid negative contractions like can't and don't". Use "cannot" and avoid "should've"/"would've". — [GOV.UK A to Z](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/). GOV.UK serves a very broad audience, including people with lower literacy, so for a personal site Microsoft's conversational default is the closer fit.

**Sentence case**
- Microsoft: "When in doubt, don't capitalize." Default to sentence case. Examples: "Join Us Online" becomes "Join us online", and "Limited-Time Offer" becomes "Limited-time offer". — [Microsoft Top 10](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice)
- GOV.UK: "Always use sentence case, even in page titles and service names." No block capitals for large amounts of text, because they are hard to read. — [GOV.UK A to Z](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/)
- Mailchimp: sentence case for headings, subheadings, buttons, and form fields. It still uses title case for page titles, form titles, and main navigation, so it is less strict than Microsoft and GOV.UK. — [Mailchimp Web elements](https://styleguide.mailchimp.com/web-elements/)

**Button labels and links**
- Mailchimp: buttons use verbs and sentence case (examples: "Sign up free", "Email us"). Don't write "Click here!", "Click for more information", or "Read this." Leave articles out of link text: "Read the [automation guide]", not "Read [the automation guide]". Don't link trailing punctuation. — [Mailchimp Web elements](https://styleguide.mailchimp.com/web-elements/)
- GOV.UK: "Front-load your link text with the relevant terms and make them active and specific." Don't use "click", because not everyone clicks. Use "select". — [GOV.UK A to Z](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/)
- Atlassian button guidance, via search snippet: the label should tell users what will happen when the button triggers an action. — [Atlassian design system (search result)](https://atlassian.design/foundations/content)
- Google Lighthouse's SEO audit flags generic link text such as "click here" and "learn more". — [Chrome Lighthouse: link text](https://developer.chrome.com/docs/lighthouse/seo/link-text/)

**Error messages (NN/g, Neusesser & Sunwall, May 2023)**
- Visibility: place the error next to its source. Use redundant cues (text, color, and icon, never color alone). Match visual weight to severity, and save modals for severe errors. Don't flag errors early, for example when an empty field merely loses focus.
- Communication: use plain language and hide codes. Say what the specific problem is; "An error occurred" is the anti-pattern. Offer a remedy. Keep the tone positive and nonjudgmental, avoiding words like "invalid" and "incorrect" and humor that wears thin. Bad example: Disney answers an over-filtered search with puns instead of saying no results match.
- Efficiency: preserve what the user typed, suggest likely fixes, and explain the rule in brief.
- For total outages, pair the apology with something engaging. Examples: Twitter's "Fail Whale", and ChatGPT teaching users about its capabilities while it was down.
- Source: [NN/g Error-Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/)

### Inferences
- A pixel/game portfolio can use the Atlassian rule directly: plain wording on functional controls (nav, contact, form errors, 404 recovery link) and the "wink" in success and discovery moments (easter eggs, form sent, game won).
- A workable house rule for an English portfolio: sentence case everywhere, verb-first buttons of about 2–4 words, contractions on, link text that names the destination, and no "click here" or "learn more".

### Gaps
- Shopify Polaris's content pages (actionable language) now redirect to shopify.dev, and I didn't retrieve them. Google developer docs style was not fetched.
- I couldn't confirm Podmajersky's button-label limit at the source. Secondary summaries say "roughly three words max"; treat that as unverified. Her book's text patterns (Strategic Writing for UX, 2nd ed. 2025, ch. 4) are paywalled.
- GOV.UK's "reading age 9" guidance is often cited but wasn't on the A–Z page I fetched.

## What does research say about how people read web pages, and about link/CTA text?

### Takeaway
People scan. They read the first lines and the first words of lines, then skip on. Halving the word count, making text scannable, and dropping promotional language each measurably improved usability in NN/g testing. All three together improved it by 124%. Headings, link text, and CTA text should start with their information-carrying words.

### Cited Findings
- 79% of test users always scanned new pages, and only 16% read word by word. — [NN/g How users read on the web](https://www.nngroup.com/articles/how-users-read-on-the-web/)
- NN/g built five versions of one site and measured them against a promotional ("marketese") control. Concise text (about half the words) was 58% better. Scannable layout was 47% better. Objective, non-promotional language was 27% better. All three combined were 124% better. The proposed reason: hype makes readers filter out exaggeration before they reach the facts. — [NN/g](https://www.nngroup.com/articles/how-users-read-on-the-web/). (The article doesn't give a participant count.)
- F-pattern: identified in 2006 and reconfirmed in 2017, when a study of 47 participants showed it was the "same today as 11 years ago". The first lines and the first words of each line get the most fixations. It also appears on mobile, and mirrored in right-to-left languages. — [NN/g F-shaped pattern](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/)
- Other scanning patterns: layer-cake (headings only), spotted (hunting for links, numbers, or words), marking (eyes fixed while scrolling, common on mobile), bypassing (skipping repeated first words of list items), and commitment (reading everything, only when users are highly motivated). — [NN/g F-pattern](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/)
- NN/g counters to F-scanning: put the most important points in the first two paragraphs, start headings with the most informative words, bold key phrases, use bullets, use descriptive link text instead of "click here" or "more", and cut content. — [NN/g F-pattern](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/)
- The "bypassing" pattern means list items that all start with the same word ("Designed…, Designed…, Designed…") lose their opening words. — [NN/g F-pattern](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/)
- Screen reader users often call up a list of a page's links, so each link must make sense out of context. — secondary accessibility guidance, e.g. [Texas A&M link text](https://accessibility.tamu.edu/foundations/concepts/link-text.html)

### Inferences
- On a portfolio, the hero line, project titles, and the first sentence of each case study do most of the work. Treat the first 2 lines of each section as the only lines that are sure to be read.
- Promotional self-description ("passionate, innovative, pixel-perfect") is the same "marketese" that cost 27% in NN/g's test. Concrete, checkable claims do better.

### Gaps
- No Baymard data found specifically on CTA wording. Baymard's work is mostly e-commerce checkout and wasn't fetched.
- NN/g's own link-text article was not retrieved. The "descriptive, unique, start with keywords" phrasing is a secondary citation.
- No reliable study found on ideal hero-line or about-page word counts.

## What makes portfolio and case-study copy effective for hiring managers and clients?

### Takeaway
Hiring managers skim. They want 3–5 well-chosen projects that each state the problem, your specific role, constraints, the decisions you made (including rejected options and why), and the outcome. Reviewers favor honest scoping of your own contribution and a visible process over polished final screens.

### Cited Findings
- NN/g surveyed 204 UX professionals involved in hiring (Rachel Krause, "5 Steps to Creating a UX-Design Portfolio", Aug 2019). — [NN/g](https://nngroup.com/articles/ux-design-portfolios/)
- Hiring managers rarely read a portfolio in full. Make it scannable, and decide on your top three takeaways before writing. — [NN/g](https://nngroup.com/articles/ux-design-portfolios/)
- Choose 3–5 projects, quality over quantity, matched to the target job. If time is short, use 1–2 in-depth projects that show range. — [NN/g](https://nngroup.com/articles/ux-design-portfolios/)
- Case-study structure: the problem; your role and collaborators; how you reached the solution; whether it worked; challenges and abandoned concepts; business and user impact; lessons learned. Include process artifacts (sketches, whiteboards, research). — [NN/g](https://nngroup.com/articles/ux-design-portfolios/)
- Hiring-manager quotes: "Show me how you started with an opportunity and produced real value for a user and the organization." / "I'm curious to know what isn't in the design and why, just as much as I'd like to know why elements made it in." / "Don't just show me the finished product. I want to see the messy process…" — [NN/g](https://nngroup.com/articles/ux-design-portfolios/)
- Pitfalls: showing only polished final work, too much detail to scan, leaving out unbuilt candidate solutions, flashy templates that distract from content, and student projects presenting made-up constraints and personas as real. — [NN/g](https://nngroup.com/articles/ux-design-portfolios/)
- Secondary sources say managers prefer candidates who are truthful about their individual contribution versus team work. — summarized in [UX Design Institute](https://www.uxdesigninstitute.com/blog/hiring-managers-ux-portfolio/). Their recommended count varies (2–3 vs 3–5 case studies). Treat these as softer than NN/g's survey.

### Inferences
- A copy template per project follows from NN/g's structure. Title = outcome or problem, not the client name alone. One-line summary: "[What] for [whom], [result]." Then Role, Team, Timeline, Tools as a scannable metadata row. Then Problem, Decisions (with a rejected option), Result, What I'd change.
- For a developer-designer, "decisions and trade-offs" may include technical ones (performance, accessibility, stack choices). These answer the same "why" question managers ask.
- Say "I" for your own work and "we" for team work, consistently. It is the cheapest way to signal the honest scoping managers ask for.

### Gaps
- NN/g's survey is from 2019. I found no newer primary survey of hiring managers; 2026 blog posts (Lyssna, Muzli, UX Planet) are vendor or opinion content and weren't verified.
- I found no primary source specific to developer (non-UX) portfolios or to freelance-client buying behavior.
- About-page best practices: I found no primary research. This remains a gap.

## How should playful, personality-heavy sites (pixel-art or game-like portfolios) balance humor with clarity?

### Takeaway
Every source points the same way: clarity first, and humor as a small flourish in low-stakes or celebratory moments. Keep it out of moments where the user is blocked, confused, or doing something important. Repeated jokes wear out. 404 and empty states are the accepted places to play, as long as they still explain what happened and give a way forward.

### Cited Findings
- Atlassian: delight is "little flourishes, not humor or being cheeky". Use it after trust exists, in success, joy, or relief moments. Avoid it with errors, stress, new users, or new concepts. Watch frequency and global audiences. — [Atlassian](https://atlassian.design/foundations/content/voice-tone)
- Mailchimp: humor only if natural, because forced humor is worse than none. "Wry over farcical, subtle over noisy." — [Mailchimp](https://styleguide.mailchimp.com/voice-and-tone/)
- NN/g criticizes Disney's pun-filled "no results" message because it didn't explain the actual problem. Humor in errors also "may wear thin" with frequent errors. — [NN/g Error-Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/)
- NN/g notes that whimsy can work in total-failure moments (Twitter's Fail Whale) when paired with an apology. — [NN/g](https://www.nngroup.com/articles/error-message-guidelines/)
- NN/g calls out 404 pages for jargon ("404"). Plain language should explain the problem. — [NN/g](https://www.nngroup.com/articles/error-message-guidelines/)
- A secondary humor guide lists 404/500 pages and empty or no-results states as safer places for humor. It lists payments, data loss, and security as unsafe, and warns against humor that implies user fault, and against sarcasm. — [TechBuzz Online, Error message humor](https://techbuzzonline.com/error-message-humor-guidelines) (secondary, unvetted)
- A critique of "snarky UI" argues that snark obscures intent and reduces trust. — [engineered.at, The age of snarky UI](https://engineered.at/articles/the-age-of-snarky-ui) (opinion piece)

### Inferences
- A practical rule for a game-like portfolio is "flavour text, plain verbs". Game-world wording can live in decorative lines, tooltips, easter eggs, and success messages. Navigation labels, CTAs ("Email me", "View case study"), form labels, and error text stay literal. If a label must be in-world, pair it with a plain sub-label or an accessible name.
- 404 pattern: one line of character or joke, one plain sentence ("This page doesn't exist or has moved"), and one or two literal links (home, projects).
- Joke budget: since repeated quips annoy, put humor in once-per-visit moments, not in recurring UI like nav or toasts.
- Recruiters and screen-reader users must be able to reach the plain content (who you are, what you did, how to contact you) without playing the game.

### Gaps
- I found no published research on game-like or 3D portfolios (e.g. Bruno Simon's) and how hiring managers react to them. A search for documented accessibility fallbacks returned nothing relevant.
- Kinneret Yifrah's book guidance on humor couldn't be reached in primary form.

## Concrete before/after examples of microcopy improvements

### Takeaway
The best-sourced before/after pairs come from Microsoft's style guide and NN/g. They share a pattern: cut words, lead with the verb or the key fact, replace labels that blame the user with instructions, and name the specific problem.

### Cited Findings
- "If you're ready to purchase Office 365 for your organization, contact your Microsoft account representative." becomes "Ready to buy? Contact us." — [Microsoft](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice)
- "Invalid ID" becomes "You need an ID that looks like this: someone@example.com" — [Microsoft](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice)
- "You can access Office apps across your devices, and you get online file storage and sharing." becomes "Store files online, access them from all your devices, and share them with coworkers." — [Microsoft](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice)
- "Templates provide a starting point for creating new documents…" becomes "Save time by creating a document template…" (lead with the benefit). — [Microsoft](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice)
- "Join Us Online" becomes "Join us online" (sentence case). "Move a tile." becomes "Move a tile" (no period on headings). "Android, iOS and Windows" becomes "Android, iOS, and Windows". — [Microsoft](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice)
- "Read [the automation guide]" becomes "Read the [automation guide]". "Click here!" should be replaced with the destination name. — [Mailchimp Web elements](https://styleguide.mailchimp.com/web-elements/)
- "Click" becomes "Select". Link text should be front-loaded and specific. — [GOV.UK A to Z](https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/)
- "An error occurred" becomes a specific problem plus a remedy. "Invalid/incorrect" wording gets reframed without blame (Target frames the same-day shipping rule as a spending threshold). Over-filtered search puns become "no results match these filters" plus a suggestion. — [NN/g](https://www.nngroup.com/articles/error-message-guidelines/)
- An NN/g positive example: email apps warn before you send a message that mentions an attachment when none is attached. — [NN/g](https://www.nngroup.com/articles/error-message-guidelines/)

### Inferences
These portfolio-specific rewrites apply the cited rules. They are illustrative, not sourced examples:
- "Hi, I'm a passionate designer who loves creating beautiful experiences" becomes "[Name] designs and builds [specific thing] for [audience]." (drops marketese and front-loads the facts)
- "Click here to see my work" becomes "See projects"
- "Submit" (contact form) becomes "Send message"
- "Invalid email" becomes "Add an email like name@example.com so I can reply"
- "404 – Page not found" becomes "This page wandered off. Try the [projects] or go [home]." (one wink, then plain recovery)

### Gaps
- Kinneret Yifrah's and Torrey Podmajersky's published before/after examples weren't accessible (books, paywalled). Sarah Richards' Content Design wasn't fetched. Empty-state guidance (NN/g, "Designing Empty States in Complex Applications: 3 Guidelines", 2021, https://www.nngroup.com/articles/empty-state-interface-design/) was found but not read. Its video summary says empty states can increase confidence, improve learnability, and help users start key tasks. — [NN/g video](https://www.nngroup.com/videos/empty-states-in-application-design-guidelines/)
