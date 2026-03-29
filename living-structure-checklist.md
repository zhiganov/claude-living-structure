# Living Structure Checklist

Based on Christopher Alexander's 15 Properties of Living Structure from *The Nature of Order* (2002-2005).

Each property is both a diagnostic question ("does this system have it?") and a generative transformation ("apply this to improve it"). Items are scored: `[x]` present, `[~]` partial, `[ ]` missing, `[n/a]` not applicable.

Use the domain-specific questions relevant to what you're evaluating. Skip domains that don't apply.

---

## 1. Levels of Scale (`scale`)

Centers exist at many sizes, with smooth transitions between adjacent levels.

**In software:**
- [ ] Multiple levels of abstraction (tokens → functions → modules → layers → services)
- [ ] Smooth size ratios between adjacent levels (~2:1 to 5:1)
- [ ] No missing levels (no 500-line functions skipping intermediate structure)
- [ ] Many small centers, fewer large ones

**In UI:**
- [ ] Visual hierarchy with clear size relationships (headings → sections → cards → details)
- [ ] Spacing scale is consistent (4px, 8px, 16px, 32px — not random values)
- [ ] Interactive elements exist at multiple scales (page actions → section actions → inline actions)
- [ ] Information density varies smoothly from overview to detail

**In governance:**
- [ ] Decision-making exists at multiple levels (individual → team → org → community)
- [ ] Smooth delegation between levels — no jarring jumps from "everyone decides" to "one person decides"
- [ ] Feedback loops at each level

**In community:**
- [ ] Groups at multiple scales (pairs → small groups → working groups → full community)
- [ ] Newcomers can participate at small scale before taking on larger roles

## 2. Strong Centers (`centers`)

Clear cores that orient everything else. The master property.

**In software:**
- [ ] A new team member could be told "the first thing to know is X" and X would orient them
- [ ] Core domain logic is prominent, not buried under infrastructure
- [ ] Strong centers at every scale (system, module, class, function)

**In UI:**
- [ ] Each page/view has a clear primary action or focal point
- [ ] The most important information is the most visually prominent
- [ ] Navigation guides users toward core functionality, not peripheral features

**In governance:**
- [ ] Clear purpose statement that orients all decisions
- [ ] Core principles that people reference when disagreeing
- [ ] Decision-making authority is clear and anchored

**In community:**
- [ ] Shared identity or mission that members rally around
- [ ] Key rituals or gatherings that anchor the community
- [ ] Points of contact that newcomers find naturally

## 3. Boundaries (`boundaries`)

Thick, well-defined edges that protect centers and mediate inside/outside.

**In software:**
- [ ] Inputs validated and parsed at system edges, not deep inside
- [ ] Error handling at boundaries keeps the core clean
- [ ] APIs as explicit interfaces between modules
- [ ] Boundaries are substantial (not thin wrappers) with their own internal structure

**In UI:**
- [ ] Clear visual separation between sections (cards, dividers, whitespace)
- [ ] Modal/dialog boundaries clearly distinguish context from content
- [ ] Form validation provides clear feedback at input boundaries

**In governance:**
- [ ] Clear scope definitions — what this body can and cannot decide
- [ ] Explicit handoff points between roles and stages
- [ ] Process boundaries (proposal → discussion → decision → implementation) are well-defined

**In community:**
- [ ] Membership boundaries are clear but permeable (how to join, what members do)
- [ ] Code of conduct defines behavioral boundaries
- [ ] Space boundaries (public vs member-only channels)

## 4. Alternating Repetition (`alternation`)

Dual structures repeat and alternate, each strengthening the other.

**In software:**
- [ ] Data and code alternate coherently — both are well-designed
- [ ] Tests and production code are both coherent entities
- [ ] Structure and behavior co-evolve in healthy rhythm

**In UI:**
- [ ] Content and action alternate — read, then act, then read
- [ ] Dense and sparse areas alternate — not uniformly packed or empty
- [ ] List items alternate visual weight (headers vs content)

**In governance:**
- [ ] Deliberation and decision alternate — not all talk, not all decree
- [ ] Planning and execution alternate at sustainable rhythm
- [ ] Individual reflection and group discussion alternate

**In community:**
- [ ] Online and offline interaction alternate
- [ ] Work and social activities alternate
- [ ] Giving and receiving alternate among members

## 5. Positive Space (`positive`)

Every part — foreground and background — is coherent and purposeful.

**In software:**
- [ ] Functions make sense in isolation, not just as fragments of callers
- [ ] Utility/helper code is coherent, not a random grab-bag
- [ ] Glue code has its own clear form

**In UI:**
- [ ] Empty states are designed, not just "no data" text
- [ ] Background areas are intentional (whitespace, subtle patterns), not leftover
- [ ] Every screen state (loading, empty, error, populated) is deliberately designed

**In governance:**
- [ ] Non-decision time is productive (information gathering, relationship building)
- [ ] Supporting roles (facilitators, note-takers) have meaningful scope
- [ ] Process between decisions is structured, not dead time

**In community:**
- [ ] Spaces between events are active (async channels, shared resources)
- [ ] Peripheral members have meaningful ways to participate
- [ ] The community's "background" (documentation, archives) is maintained

## 6. Good Shape (`shape`)

Simple parts compose into elegant wholes.

**In software:**
- [ ] Complex behavior emerges from composition of simple functions/types
- [ ] Code reads like the problem — the language fits
- [ ] Minimal machinery — surprisingly little code for what it accomplishes

**In UI:**
- [ ] Components are simple but combine into rich interfaces
- [ ] Consistent component vocabulary across the app
- [ ] Forms, cards, and lists feel like natural expressions of the data

**In governance:**
- [ ] Simple rules produce sophisticated outcomes
- [ ] Process steps compose naturally without excessive coordination
- [ ] Roles combine flexibly for different situations

**In community:**
- [ ] Simple rituals create rich social dynamics
- [ ] Easy-to-explain norms produce complex emergent behavior

## 7. Local Symmetries (`symmetry`)

Similar things look similar. Differences are meaningful, not accidental.

**In software:**
- [ ] Analogous operations have analogous structure (CRUD, handlers, tests)
- [ ] When code breaks symmetry, the reason is evident
- [ ] Meaningful differences are immediately visible because similar things are consistent

**In UI:**
- [ ] Similar actions use the same component patterns
- [ ] Card layouts, button styles, and form patterns are consistent
- [ ] Breaking visual consistency signals genuine difference, not carelessness

**In governance:**
- [ ] Similar decisions follow similar processes
- [ ] Different treatment of different cases is explicit and justified
- [ ] Roles with similar scope have similar authority

**In community:**
- [ ] Members at similar levels have similar privileges
- [ ] Events of similar types follow similar formats
- [ ] Exceptions are explicit and explained

## 8. Deep Interlock and Ambiguity (`interlock`)

Centers hook into each other at boundaries. Hierarchy is flexible, not rigid.

**In software:**
- [ ] Higher-order functions, callbacks, and DI let centers collaborate loosely
- [ ] Shared interfaces serve both producers and consumers
- [ ] Multiple valid perspectives on the system (by feature, by layer, by flow)

**In UI:**
- [ ] Components share state meaningfully (not just prop drilling)
- [ ] Navigation allows multiple paths to the same content
- [ ] Features cross-reference each other naturally

**In governance:**
- [ ] Cross-functional teams — people belong to multiple groups
- [ ] Decisions consider multiple stakeholder perspectives
- [ ] Authority overlaps productively rather than creating turf wars

**In community:**
- [ ] Members participate in multiple sub-groups
- [ ] Events serve multiple purposes (social + productive)
- [ ] Roles are flexible rather than rigidly assigned

## 9. Contrast (`contrast`)

Distinct parts are clearly differentiated at a glance.

**In software:**
- [ ] UI code looks different from database code looks different from business logic
- [ ] Clear architectural layers with different character
- [ ] Read vs write paths are appropriately differentiated

**In UI:**
- [ ] Primary actions are visually distinct from secondary ones
- [ ] Active/selected states are clearly different from inactive
- [ ] Different content types (text, data, media) have distinct visual treatment

**In governance:**
- [ ] Decision vs discussion phases are clearly marked
- [ ] Binding decisions vs advisory recommendations are distinguished
- [ ] Roles have clearly different responsibilities

**In community:**
- [ ] Events, channels, and spaces have distinct character
- [ ] Newcomer experience is clearly different from veteran experience (intentionally)

## 10. Gradients (`gradients`)

Controlled transitions replace sharp jumps.

**In software:**
- [ ] Public-to-private gradient in modules (interface first, details deeper)
- [ ] Files organized with most important info near top
- [ ] Complexity increases gradually as you go deeper

**In UI:**
- [ ] Progressive disclosure — simple first, details on demand
- [ ] Onboarding guides users from simple to advanced features gradually
- [ ] Color/density gradients guide attention naturally

**In governance:**
- [ ] Participation levels from observer → contributor → decision-maker
- [ ] Proposal maturity gradients (idea → draft → reviewed → approved)
- [ ] Accountability increases gradually with authority

**In community:**
- [ ] Onboarding is gradual — lurk → participate → contribute → lead
- [ ] Trust is built incrementally, not granted or denied in bulk
- [ ] Commitment levels form a spectrum, not a binary

## 11. Roughness (`roughness`)

Pragmatic adaptation over artificial perfection.

**In software:**
- [ ] "Good enough" solutions where exactness doesn't matter
- [ ] Rules relaxed for readability when strict compliance hurts clarity
- [ ] TODOs and known limitations are acknowledged honestly

**In UI:**
- [ ] Real user workflows are accommodated, even when they break the "ideal" flow
- [ ] Edge cases are handled practically, not hidden
- [ ] The UI adapts to content variation (long names, missing data) without breaking

**In governance:**
- [ ] Process adapts to circumstances rather than rigidly following procedure
- [ ] Exceptions are allowed with justification
- [ ] Perfect isn't required — "good enough to act on" is sufficient

**In community:**
- [ ] Rules are guidelines, not straitjackets
- [ ] Members are human — mistakes are tolerated
- [ ] The community has character and quirks, not corporate polish

## 12. Echoes (`echoes`)

Recurring structural themes across scales and parts.

**In software:**
- [ ] Consistent idioms throughout (error handling, data transformation, state management)
- [ ] Patterns at one level echo at others (message-passing echoes API calls)
- [ ] Team has shared vocabulary for recurring patterns

**In UI:**
- [ ] Design tokens (colors, spacing, radii) repeat consistently
- [ ] Interaction patterns recur (swipe, tap, long-press mean the same everywhere)
- [ ] Component patterns echo at different scales (card → section → page share structure)

**In governance:**
- [ ] Decision-making patterns echo across levels (team decisions mirror org decisions)
- [ ] Communication patterns are consistent (same update format everywhere)
- [ ] Values echo in policies, which echo in daily practice

**In community:**
- [ ] Communication norms are consistent across channels
- [ ] Welcoming patterns repeat for every newcomer
- [ ] Core values echo in events, docs, conversations

## 13. The Void (`void`)

Quiet spaces that allow life to bloom. Not everything is busy.

**In software:**
- [ ] Stable, slow-changing foundations create space for innovation above
- [ ] Breathing room in code — whitespace, clear sections
- [ ] Core abstractions don't over-constrain; they leave room for varied use

**In UI:**
- [ ] Generous whitespace — not everything competes for attention
- [ ] Pages have clear quiet areas that rest the eye
- [ ] Dashboard isn't maximally packed — empty space is designed

**In governance:**
- [ ] Slack in the process — not every minute is agenda'd
- [ ] Space for dissent, reflection, and changing your mind
- [ ] Not every topic needs a decision — some just need airing

**In community:**
- [ ] Low-pressure spaces alongside high-energy ones
- [ ] Permission to not participate in everything
- [ ] Archives and knowledge bases that sit quietly until needed

## 14. Simplicity and Inner Calm (`calm`)

Complex but coherent. Effortless-feeling precision.

**In software:**
- [ ] No unnecessary complexity — every piece serves a real purpose
- [ ] Solutions follow the natural contours of the problem
- [ ] Code reads as a clear story from top to bottom

**In UI:**
- [ ] Interface feels unhurried — no cognitive overload
- [ ] Features are discoverable without being overwhelming
- [ ] The most common tasks feel effortless

**In governance:**
- [ ] Process is proportional to stakes — lightweight for small decisions, thorough for big ones
- [ ] Rules are few but sufficient
- [ ] Meetings end on time without feeling rushed

**In community:**
- [ ] Culture is welcoming without being performative
- [ ] Communication is clear without being bureaucratic
- [ ] The community feels like it runs itself

## 15. Not-Separateness (`fit`)

Deeply adapted to context. Doesn't call attention to itself.

**In software:**
- [ ] Adapted to users' real workflows, not imagined ideal ones
- [ ] Follows platform conventions and ecosystem norms
- [ ] Evolves through many small adjustments based on real feedback

**In UI:**
- [ ] Feels native to the platform (web, mobile, desktop)
- [ ] Users don't notice the interface when it's working — it's invisible
- [ ] Design decisions optimize for long-term usability, not demo-day impressions

**In governance:**
- [ ] Process fits the culture, not imposed from outside
- [ ] Governance evolves with the organization, not frozen in founding documents
- [ ] People follow the process because it works, not because it's enforced

**In community:**
- [ ] The community fits its members' real lives and schedules
- [ ] Norms evolved organically from actual interactions
- [ ] The community feels like it belongs to its members, not to its organizers

---

## Sources

- Christopher Alexander, *The Nature of Order*, Vol. 1: *The Phenomenon of Life* (2002)
- Christopher Alexander, *The Battle for the Life and Beauty of the Earth* (2012)
- Nikos Salingaros, *Algorithmic Sustainable Design* — ch. 11 of *Architecture's New Scientific Foundations*
- Ben Christel, ["Christopher Alexander's Fifteen Properties of Living Structure in Software"](https://benchristel.neocities.org/posts/alexandrian-software/) (2024)
- Richard Gabriel, *Patterns of Software: Tales from the Software Community* (1996)
