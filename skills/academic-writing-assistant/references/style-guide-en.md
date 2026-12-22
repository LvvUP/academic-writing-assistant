# English Academic Style Guide

Prefer clear verbs, identifiable subjects, varied rhythm, and evidence-bounded claims. Inflated vocabulary does not make scholarship more rigorous. Preserve the user's target language and requested register; SCI or a publisher name does not define a single house style.

## Common revision patterns

- Replace heavy nominalizations when meaning is unchanged: `perform an analysis of` → `analyze`, `conduct an investigation into` → `investigate`.
- Break tangled connective chains while keeping the actual causal or conditional relation.
- Keep subjects and main verbs close; retain qualifications where their scope is clear.
- Fix agreement, articles, and countability without inventing research details.
- Remove genuine repetitions, not meaningful frequency, uncertainty, or scope.

A generic opener can be cut or replaced with a problem supplied by the author. Never invent a numerical threshold, dataset, or mechanism to make prose sound concrete.

## Natural scholarly prose (De-AI polishing)

LLM-generated academic English often relies on ornate clichés, symmetrical filler, and inflated wrap-ups. Aim for the plain, precise prose active scholars in the field actually publish.

### High-frequency English AI clichés and scholarly alternatives

| AI cliché / inflated phrasing | Issue | Natural scholarly alternative / action |
|---|---|---|
| `delve into` | Overused theatrical verb | `examine`, `analyze`, `investigate`, `explore` |
| `tapestry` / `rich tapestry` | Literary cliché in academic prose | Cut, or name the actual structure (`set of factors`, `pattern`, `corpus`) |
| `testament to` | Promotional framing | `reflects`, `indicates`, `is consistent with` (within evidence) |
| `underscore(s)` / `highlight(s)` (overused) | Vague emphasis verb | `show(s)`, `indicate(s)`, `demonstrate(s)` (if warranted), or state the result directly |
| `pivotal` / `paramount` / `crucial` (stacked) | Unbacked importance inflation | Cut, or state the specific role supplied by the author (`key`, `primary`, `necessary for X`) |
| `multifaceted` / `intricate` / `nuanced` | Generic praise replacing specifics | State the actual dimensions supplied, or cut if unsupported |
| `foster` / `bolster` / `garner` | Formulaic promotional verbs | `promote`, `support`, `strengthen`, `receive` / `attract` (if evidence fits) |
| `meticulous(ly)` / `rigorous(ly)` (self-praise) | Asserts quality instead of showing method | Cut self-praise; let the reported protocol speak |
| `seamless(ly)` / `robust` (unverified) | Implies engineering/statistical properties not shown | Cut, or keep `robust` only when robustness checks are actually reported |
| `paves the way for` / `opens new avenues` | Empty paragraph-ending hype | Cut; state only author-confirmed implications or next steps |
| `It is worth noting that` / `Notably,` (repeated) | Throat-clearing filler | Cut the opener and state the point directly |
| Overuse of `leverage` / `utilize` | Inflated substitutes for plain verbs | `use`, `apply`, `draw on` (keep `leverage` as a finance/mechanics term) |
| `comprehensive` / `holistic` (unbounded) | Overstates coverage | Name the actual scope (`three-site`, `five-year`) or cut |
| `realm` / `landscape` (non-technical) | Grandiose filler | `field`, `area`, `literature` (keep domain terms like `energy landscape`) |

### Structural naturalization principles

1. **Cut throat-clearing transitions**: Remove chained sentence/paragraph openers (`Moreover,`, `Furthermore,`, `Additionally,`, `In addition,`, `In conclusion,`) when ideas already follow logically; use explicit logical links (`By contrast,`, `Under this condition,`, `However,`) only when they carry meaning.
2. **Break mechanical symmetry and triplets**: Avoid repetitive `Not only X, but also Y`, `From A to B, and from C to D`, or forcing every paragraph into three balanced clauses; let argument structure dictate form.
3. **Drop inflated paragraph endings**: End a paragraph on its evidence or direct interpretation rather than tacking on a generic takeaway ("underscoring the broader significance of these findings").
4. **Vary sentence length and subjects**: Alternate concise claim sentences with qualified evidence sentences; avoid opening consecutive sentences with `This study…`, `The results…`, or `We…`.
5. **Prefer direct verbs over filler**: Tighten `plays a pivotal role in facilitating` to the exact verb supported by the material.

### Fidelity red lines for de-AI polishing

- **Preserve load-bearing hedges and scope**: Keep `may`, `often`, `in part`, `under conditions X`, and explicit caveats; stripping hedges to sound crisp is an unauthorized L3 change.
- **Never fabricate specificity**: If removing vague clichés leaves a thin sentence, keep the supported meaning and suggest outside the text what data or mechanism the author could add.
- **Keep claim strength intact**: Trimming promotional adjectives must not silently downgrade well-supported theorems or statistically backed results.
- **Keep genuine domain terms**: Terms such as `energy landscape`, `fitness landscape`, `leverage` (finance/mechanics), or `foster care` are technical vocabulary, not clichés.

## Frequent issues in English written by Chinese-speaking authors

| Pattern | Synthetic example | Revision | Note |
|---|---|---|---|
| Uncountable nouns pluralized | many researches / informations / evidences | much research / information / evidence; many studies | Free surface |
| Missing or extra articles | We conducted survey to study the problem of the turnover. | We conducted a survey to study turnover. | Free surface |
| Empty background opener | With the rapid development of society, X has attracted more and more attention. | State the specific problem the author supplied. | Cutting is L2; adding new facts needs material |
| "play an important role" | X plays an important role in Y. | Name the role if supplied; otherwise keep or flag | Do not invent the mechanism |
| Sentence-initial numerals | 25 participants were recruited. | Twenty-five participants were recruited. | Value unchanged |
| Misused `respectively` | A is 0.8 respectively. | Use only with matched parallel lists | One-to-one mapping is locked |
| Comma splices | The procedure is simple, it is inexpensive. | The procedure is simple and inexpensive. | Free surface |
| Dangling modifiers | Using this method, the yield improved. | Using this method, we improved the yield. | Check agent; do not add unperformed actions |
| `etc.` in formal lists | such as A, B, etc. | such as A and B | Do not drop informative items |
| Ambiguous 显著 | 得分显著提高 → The scores improved significantly. | Keep `significantly` with statistical test; if only "noticeably", confirm with author | Load-bearing; absent test ≠ no test done |
| Direct translation of 证明 | Experiments prove that… | Experiments show / indicate that… | Only mathematical/logical proofs "prove" |

Synthetic minimal-edit example: `This paper carries out an analysis of the survey responses.` → `This paper analyzes the survey responses.` Grammar and phrasing tighten without adding unprovided subgroup findings.

## Hedging and precise vocabulary

Interpret hedges in context (`can` for capability vs `may` for uncertainty) rather than on a single rigid ladder. Not automatic synonyms:

| Source | Why replacement needs L3 review |
|---|---|
| `better results` → `more accurate results` | Adds a specific property |
| `many experiments` → `extensive experiments` | Adds a breadth claim |
| `significant improvement` → `consistent improvement` | Turns significance into repeatability |
| `performs well` → `outperforms existing approaches` | Adds a comparison |
| `associated with` → `leads to` | Adds causation |
| `suggests` → `demonstrates` | Strengthens evidential claim |
| `participants reported` → `participants experienced` | Turns self-report into observed fact |

## Discipline register, tense, and CN→EN translation

- **Discipline register**: Follow the field rather than forcing one house style—humanities and law often use longer argumentative paragraphs and footnotes; clinical sciences favor structured concise reporting; mathematics follows definition–theorem–proof. See [field-adapter.md](field-adapter.md).
- **Tense and voice**: Match tense to sentence function (general method, completed observation, table display, interpretation, actual future plan); present and past tense legitimately coexist in one paragraph. First person and passive voice can both fit depending on the venue.
- **Translation from Chinese**: Translate the argument while preserving frequency, uncertainty, conditions, and comparison scope. Flag ceremonial phrases as L3 removal candidates rather than inventing concrete contributions. New translations do not receive fictional L1 correction counts.
