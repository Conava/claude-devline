# Project content: website copy, READMEs, documentation

Reference for project-facing writing. Applies to all languages and language-specific references add on top.

## READMEs

### Essential sections (in order)

1. **Project name**: clear, bold
2. **One-line description**: what it does, who it's for
3. **Visual demo**: GIF, screenshot, or link to live demo (this hooks readers)
4. **Installation**: step-by-step, copy-pasteable commands
5. **Usage**: minimal working example
6. **Configuration**: if applicable
7. **Contributing**: for open source
8. **License**

### Writing style

- **Select before you write.** The code and the brief hold far more than a reader needs. Keep what they need to understand, install, use or contribute, and leave out internals they can't act on and facts that are obvious from what the project is.
- **Conventional technical register.** Standard documentation wording that non-native readers and translation tools parse at once: "requires", "is responsible for", "depends on", a "Description" column. No idioms or chatty turns ("comes down to", "you own the result", "What you get").
- **Explicit over clipped.** Full forms ("it is", "there is"). Name the thing instead of a bare "it" or "the one" ("ends the cast", "the version your client needs"). Literal verbs: "contains" not "holds", "connects" not "bridges", "build" not "draw", "replace" not "stand in for". "A queue with one item", not "a queue of one". "Otherwise" not "else", "because" not "since", "if" for conditions.
- **"Of" for names and files.** "the control socket of doubletake", "the install commands in the README", "the updater of the Cast plugin", not "doubletake's control socket" or "the README's install commands". A short common noun can keep its 's ("each plugin's README"). Forcing "of" everywhere reads stilted.
- **Features say what the reader can do.** "Create your own shows of images, videos or music", "Put in a YouTube link and the plugin opens it in the YouTube app of the device", not a dry inventory ("The filmstrip contains the whole show"). Specs stay compact and exact ("up to 1080p60", "Chromecast only").
- **Easiest path first.** In setup, lead with what does the work for the reader (a setup button, a package) and give the manual guide as the alternative.
- **Troubleshooting lists causes to check.** Name each likely cause and what to do about it (same network, firewall port, VPN or guest network in between), not one vague hint.
- **Short sentences in place of ", and" chains.** Split two facts into two sentences, and give each sentence its actor ("The helper pushes the full state").
- **Labels and headers are plain nouns.** "Testing" not "How I tested it", "Description" not "What it holds". Checklist items in passive past ("Tests added or updated", "README updated"). Bullet labels without bold ("Queue:", not "**Queue:**").
- **Answer "what does this do?" in the first 10 seconds.** Don't make readers scroll.
- **Code blocks for every command.** Language-tagged, copy-pasteable.
- **Scan-friendly.** Headers, bullets, spacing. Not walls of text.
- **Honest about limitations.** "This doesn't support X yet" builds more trust than silence.
- **Keep the README as a high-level hub.** Link to detailed docs rather than putting everything in one file.

### Common mistakes

- Making readers guess what the project does
- Missing installation steps (people leave immediately)
- Outdated examples that don't work
- Explaining implementation details instead of usage

## Contributor guides and issue sections

- A list of rules gets one bullet per rule, each opening with a short plain label and a colon ("Scope:", "Tests:", "Commits:").
- Ask politely and say why the help matters ("Please report anything that doesn't work: I can only test on one setup").
- State the consequence of skipping a rule ("CI fails otherwise") and the exception, if there is one ("unless discussed first").
- Where the maintainer has a firm policy, state it firmly. Don't soften a rule into a suggestion.

## Website copy

### Core principles (UX writing)

- Users scan, they don't read.
- **User-centric language.** "What does the user need to know right now?" not "What do we want to say?"
- **Reduce cognitive load.** Shorter sentences, simpler words, fewer choices per screen.

### Page-specific guidance

#### Landing page / Hero
- Headline: what you do + for whom, in under 10 words
- Subheadline: the key benefit or differentiator
- CTA: specific action ("Start your free trial" > "Get started" > "Learn more")
- No jargon in above-the-fold content

#### Feature pages
- Lead with the user's problem, not your feature
- One feature per section with a concrete example
- Screenshots or visuals for every feature

#### Pricing page
- Transparent. No "contact us for pricing" unless enterprise.
- Comparison table for tiers
- Anchor the most popular plan visually

### Microcopy that matters

- Button text: "Start my free trial" (personal) > "Start your free trial" > "Submit"
- Error messages: say what went wrong AND how to fix it
- Empty states: guide the user to the first action, don't just say "Nothing here yet"
- Loading states: set expectations ("This takes about 30 seconds")

## Technical documentation

### Diátaxis framework (4 types)

| Type | Purpose | Style | Example |
|------|---------|-------|---------|
| **Tutorial** | Learning | Step-by-step, hand-holding, complete | "Build your first app" |
| **How-to guide** | Solving a problem | Goal-oriented, assumes knowledge | "How to configure SSO" |
| **Reference** | Looking up facts | Concise, indexed, complete | "API endpoint reference" |
| **Explanation** | Understanding | Conceptual, narrative | "How authentication works" |

**Don't mix types.** A tutorial that stops to explain theory loses the reader. A reference that tries to teach is too verbose to scan.

### Style (Google Developer Docs)

- Present tense, active voice, in the conventional register from the README section above.
- Use "you" for the reader, not "the user" or "one"
- Code examples must be runnable: test them
- Change docs in the same commit as code: keeps them fresh

### Common doc failures

- Docs that describe the API but never show how to USE it
- Missing "getting started": the first 5 minutes experience
- Assuming context the reader doesn't have
- Outdated examples (the #1 trust destroyer)
