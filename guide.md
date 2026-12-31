# How to describe a journey

## 1. What this category decides, and its border

A journey describes the path a person takes across interfaces and touchpoints to reach an outcome: its character and signature moment, who starts it, what happens in which order, what choices and exits exist, and what the person thinks and should feel along the way. People recognise a journey less by step count than by **where commitment is asked relative to proof**, **how safe it feels to go back or leave**, and **its emotional peak and ending** (Peak-End Rule).

It stops at the border of its neighbours:

- How a single screen looks or behaves (including app-wide navigation chrome like breadcrumbs or sidebars) is UI (`cdsu`).
- How a single page is laid out is pages (`cdsp`); public reference pages are web (`cdsw`).
- How a single work (an article, video, or deck) is divided is outlines (`cdso`).
- What narrative is told is stories (`cdss`); how words are phrased is tone (`cdst`).
- One generated funnel for a request belongs to a funnel generator (`cgsj`).

## 2. Where to start: essence and the first five

Fill in `essence` (`character`, `signature`, `never`) first: those three already make an entry comparable across categories. Then fill in the five `frame` fields and the ordered `[[part]]` steps:

1. `actor` — one person or role whose point of view this journey follows.
2. `trigger` — what brings them to step 1.
3. `goal` — what counts as arriving.
4. `scope` — `flow`, `episode`, or `lifecycle`.
5. `ordering` — `strict`, `sequential`, or `free`.

When a journey branches or repeats, name a real target `part` id in `choices` (`option -> target-part`); branches converge by pointing to a shared downstream `part` id, and retry loops point back to an earlier `part` id. Use `when` to say what activates a conditional step (`required` still says whether it is mandatory or skippable once active). Keep `choices` for on-path options inside the journey and `exits` for step-specific off-ramps beyond the whole-journey defaults.

## 3. How to describe one well

- **Fields** hold structure and rules: essence, step order, progress cues, backtracking, channels, required vs optional steps, exits, and target feelings (`mindset` holds entry doubts; `feeling` holds the target state the step aims to leave the actor in; `time-budget` holds active actor effort in minutes).
- **Words (`words.md`)** explain what fields cannot hold: *why* a rule holds, why a person hesitates, how to pace reassurance without nagging, or multi-day calendar waits (also noted on a `wait` step's `system-response`).
- **What makers say alike about prompting journeys:** Models stumble on bare `"do not"` rules, so pair every `never` item with what to do instead in `words.md` (for example: show a working trial first, then offer sign-up). Explain the reason behind a safeguard so models apply it to edge cases. Give concrete step actions and off-ramps rather than vague labels, and prefer 3–5 diverse **examples** (`examples/<name>/`) covering happy, branching, and recovery paths—examples steer structure and rhythm better than long prose. When `example.toml` lists fields in `shows`, the example overrides those fields at its level and above (`like = false` marks a path to avoid); its `note` must say what to look at, why it works or fails, and what to ignore.

## 4. Sublevels and shared entries

- **Sublevels** (folders inside an entry) hold variants of the same actor and goal when circumstances change: `returning`, `guest`, `mobile`, or `error-recovery`. Override only changed whole-journey fields and list removed fields in `clear`. Because `[[part]]` is an ordered list, give the sublevel's step sequence when the steps change, or note small step tweaks in `words.md`.
- **Shared entries** (`shared/<name>/`) hold cross-cutting rules combined onto many journeys (`+ guest`, `+ interrupted`, `+ low-bandwidth`), such as saving drafts across steps or offering a support handoff.

## 5. Mixing

Mixing turns two or three journey entries into a new entry in `cdse` (recorded in `from`), not a lookup rule:

- **Can lie in between:** `time-budget`, `progress-cue`, `backtracking`, `persistence`, `abandon-rule`, `prerequisites` (trimmed via progressive disclosure), and `feeling` across steps.
- **Must be taken whole from one:** `actor`, `trigger`, `goal`, `scope`, and `ordering` (half of one traversal model and half of another leaves dead states). Take the main `[[part]]` spine from one entry and graft borrowed steps or exits cleanly; merge `never` vetoes while dropping or resolving any rule that contradicts the intended blend.
- **What usually goes wrong:** patchwork ("Frankenstein") flows that switch `progress-cue` or lose entered data mid-way, borrowed steps whose `choices` or `when` point to missing parts, or taking a brisk middle with an abrupt end that breaks the Peak-End impression.
- **`character` and `signature`:** merge the surviving adjectives in `character` without contradictions, and write a new `signature` of its own for the exact turn where the mixed traits meet.
- **How one adjective moves fields:** *"warmer"* moves `backtracking` toward `free`/`confirm`, `persistence` toward `saved`, `abandon-rule` toward `save-link`/`handoff`, relaxes upfront `prerequisites`, adds reassurance to `system-response`, and shifts `feeling` toward `reassured`/`calm`; *"brisker"* tightens `ordering` toward `strict`, drops optional steps, lowers `time-budget`, and shifts `feeling` toward `confident`.

## 6. Together with others

| Companion | Role together | Must agree | May contrast on purpose |
|---|---|---|---|
| `cdsu` ui | renders each app or web step | `progress-cue` with `navigation`; `backtracking` with `destructive-guard` and `error-recovery` | `density` (calm pace on compact expert screens) |
| `cdst` tone | writes prompts, labels, and receipts | step `mindset` and `feeling` with `warmth`, `directness`, and `certainty` | `formality` across `web` vs `mail` steps |
| `cdsp` pages | frames printed or page-based steps | `scope` and `ordering` with `page-types` and flow | visual weight between landing and arrival |
| `cdso` outlines | structures a work inside a step (demo, guide) | step goal with outline `aim` | internal `progression` inside a step's demo |
| `cdsm` motion | animates transitions and waits | `feeling` and wait reassurance with `move-duration` and `stillness` | brisk transitions inside a long `lifecycle` |
| `cdsl` looks / `cdsb` brand | holds identity across channels | cross-channel continuity (`web` to `mail`) so handoffs stay trusted | accent emphasis on `arrive` |

## 7. Invented sample

The block below is an invented `sample` for reference only; never add folders under `entries/` or `shared/` without the project owner.

```toml
# Invented sample: entry.toml
contract = 1
about = "First-time visitor tries a self-hosted tool and keeps a workspace."
state = "draft"

[fields]
character = ["brisk", "forgiving", "proof-first"]
signature = "Working output on the second step before asking for an email or account."
never = ["gate the trial behind sign-up", "drop work on back"]
actor = "Developer arriving from a link, cautious of sign-up walls."
trigger = "Follows a product link to see whether the tool fits their stack."
goal = "Runs a working trial and keeps or exports the result."
scope = "flow"
ordering = "sequential"
progress-cue = "none"
backtracking = "free"
persistence = "session"
time-budget = 5
abandon-rule = ["quiet"]

[[part]]
id = "land"
about = "Show what the tool does and let the person start without an account."
[part.fields]
stage = "discover"
channel = "web"
user-action = "Read the summary and pick a trial input."
system-response = "Two clear paths into the trial plus a link to docs."
required = "required"
choices = ["run prefilled example -> try", "paste own snippet -> try"]
exits = ["read docs", "leave"]
mindset = "Do I have to register before I see how it works?"
feeling = "reassured"

[[part]]
id = "try"
about = "Reach real output quickly."
[part.fields]
stage = "do"
channel = "web"
user-action = "Inspect live output or adjust input."
system-response = "Live result with options to keep a workspace or tweak input."
required = "required"
choices = ["keep workspace -> keep", "tweak input -> try"]
exits = ["export result", "reset"]
mindset = "Does it actually work on real input?"
feeling = "confident"

[[part]]
id = "keep"
about = "Save the workspace once value is proven."
[part.fields]
stage = "arrive"
channel = "web"
when = "actor chooses keep workspace in try"
user-action = "Create a workspace link or export a copy."
system-response = "Saved workspace URL and downloadable archive."
required = "optional"
choices = ["open workspace", "export copy"]
exits = ["skip saving"]
mindset = "Can I leave with my work without lock-in?"
feeling = "delighted"
```

## 8. This form follows ...

This form adopts concepts and field names from open UX, workflow, and accessibility schemes, departing only where `cds` separates human design (`HOW`) from analytics, operational backends, or code execution:

| Scheme | Taken | Departs and why |
|---|---|---|
| NN/g *Journey Mapping 101* & *Service Blueprints*, `journey-mapper` | `actor`, `trigger` (scenario), `goal`, `scope`, `stage`, `channel`, `user-action` (doing), `system-response` (frontstage/evidence), `mindset`, `feeling` | Leaves `pain`/`opportunity` to `cdsr` reviews and `backstage`/`support` to operational/generator systems |
| NN/g *Peak-End Rule* & *Progressive Disclosure*, *Zeigarnik Effect*, *Deceptive Patterns* | `character`, `signature`, `never`, `progress-cue`, `prerequisites`, `required`, `choices`, `exits`, `abandon-rule`, `feeling` | Drops screen-level toggles (`cdsu`) and gamification or legal enforcement counts |
| W3C *SCXML*, *MBUI Task Models*, *COGA* | `never`, `trigger`, `ordering`, `progress-cue` (4.2.4), `backtracking` (4.5.2), `persistence` (`<history>`, 4.5.9), `prerequisites` (4.6.4), `time-budget` (4.6.4), `abandon-rule` (4.5.9, 4.8.1, 4.8.7 opt-in), `required` (4.6.2), `when`, `choices`, `exits`, `mindset` | Replaces CTT's 8 formal operators and XML expressions with 3 plain `ordering` modes plus `when`/`choices` |
| OpenAPI *Arazzo* v1.1.0, *Schema.org* `HowTo`/`Action`, *GOV.UK*, *Mermaid*, *PostHog Funnels* | `actor` (`agent`), `goal` (`yield`), `scope`, `ordering`, `prerequisites` (`supply`), `time-budget` (`performTime`), `stage` (`section`), `user-action`, `choices` (`-> target`), `exits`, `feeling` | Uses word states in `feeling` instead of Mermaid's 1–5 integer limit; omits API `operationId`s, SEO markup, and analytics conversion windows |

*(Also checked and not adopted: SINTEF CJML / `HORM-DT` — `cjml.no` timed out and `HORM-DT` targets SME cyber-risk diagrams; `easy-user-journey-map` — inactive, screen-task lists only; `XState` — runtime statechart execution.)*
