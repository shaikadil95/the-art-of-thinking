# The Art of Thinking

An agent skill for decisions where the **next question** matters. Give it a decision, the evidence you have, and what you’re trying to achieve. It picks from ten reasoning frameworks and adds another only when it could change the recommendation, a safeguard, or a test.

> **You** · We started rewarding faster ticket closures. Closures doubled, but customers keep reopening tickets. Should we raise the bonus?
>
> **Example response** · Hold the bonus steady. A quick closure can earn a reward even if the customer still needs help. Check whether reopened tickets return to the queue and increase pressure to close the next batch faster. Pilot a reward for issues that stay resolved for seven days, and track customer-confirmed fixes alongside backlog age.

[Install](#install) · [Try it](#try-it) · [Examples](#examples) · [All ten frameworks](#all-ten-frameworks) · [Read the skill](skills/the-art-of-thinking/SKILL.md)

## Install

Choose one method. The skill contains Markdown instructions and optional Codex UI metadata. It has no runtime dependencies.

### In Codex

Paste this into a Codex conversation.

```text
$skill-installer Install the skill from https://github.com/shaikadil95/the-art-of-thinking/tree/main/skills/the-art-of-thinking
```

On your next turn, type `$the-art-of-thinking` to select it. If the skill doesn’t appear, restart Codex. See the [Codex skills guide](https://developers.openai.com/codex/skills/) for discovery and configuration.

### With the skills CLI

If you use Node.js and npm, run this from your project directory. Follow the prompts to choose your agent and installation scope.

```sh
npx skills add shaikadil95/the-art-of-thinking --skill the-art-of-thinking
```

See the [skills CLI documentation](https://github.com/vercel-labs/skills) for supported agents and flags. The examples below use Codex syntax. In another client, use its skill selector or invocation syntax.

### Manual installation for one Codex project

[Download the ZIP](https://github.com/shaikadil95/the-art-of-thinking/archive/refs/heads/main.zip) and extract it. Copy the inner [`skills/the-art-of-thinking`](skills/the-art-of-thinking) folder into `.agents/skills/` at your project root. Keep the folder name and both files together.

```text
.agents/skills/the-art-of-thinking/
├── SKILL.md
└── agents/
    └── openai.yaml
```

To update a manual installation, replace that folder with a fresh copy after saving any local edits. To uninstall, remove only that folder.

## Try it

Paste this prompt into Codex to check that the skill is available.

```text
$the-art-of-thinking We spent six months building a scheduler.
Our only contract requires delivery by 8 a.m. Do we need real-time processing?
Give me a recommendation, one assumption to verify, and one cheap test.
```

A useful answer separates the deadline from the proposed design. It checks whether anyone needs results earlier and suggests running a batch at peak volume with time for a retry. The six months already spent should have no bearing on whether to spend another month.

You can let Codex select the skill automatically for relevant tasks. Use the explicit name when you want to be sure it runs. To see which framework it chose, ask it to name the framework and explain why it fits.

## Examples

### Stress-test a release

```text
$the-art-of-thinking Use inversion. We want to drop manual review because
all automated tests passed this month. Imagine the release failed.
What did we miss, and what would make a limited rollout safe?
```

**Example response** · A reviewer may have caught production configuration mistakes that the test environment never sees. Check previous review findings and replay those failures against the suite. Keep review in place until the important cases are covered, then trial the change on low-risk releases with a rollback trigger.

### Update a probability without counting evidence twice

```text
$the-art-of-thinking One percent of parts are defective. A test flags 90% of
defective parts and 5% of good ones. An email and a dashboard both show the
same positive test. Is the part probably defective? Show the arithmetic.
```

**Example response** · About **15.4%** of flagged parts are defective. In 10,000 parts, expect 90 true positives and 495 false positives. That gives 90 ÷ 585. The email and dashboard report one observation, so count it once.

### Challenge an interpretation

```text
$the-art-of-thinking A teammate missed two planning meetings. I think
they’re blocking the launch. What can I conclude? Draft a neutral follow-up.
```

**Example response** · The absences establish that they missed two meetings. Their intent is unknown. Try “I noticed you couldn’t make the last two planning meetings. Does that time still work, or would it be easier to review the plan asynchronously?”

## All ten frameworks

| When you’re asking… | Framework | What to expect |
| --- | --- | --- |
| Which constraints are real? | First principles | An option built from verified requirements |
| How could this fail? | Inversion | A premortem with safeguards |
| What will people do in response? | Second-order thinking | Delayed effects and shifts in incentives |
| Which explanation fits? | Occam’s and Hanlon’s razors | Competing explanations and a way to distinguish them |
| How much should this evidence change my mind? | Bayesian updating | A revised estimate, with numbers when justified |
| Am I defending a favorite answer? | Cognitive bias auditing | The strongest opposing case and a fair comparison |
| What did I assume along the way? | Ladder of inference | The first unsupported leap from observation to action |
| Does this rule always hold? | Thought experiments | A boundary case or counterexample |
| Why does this problem keep coming back? | Systems thinking | A causal map and a place to intervene |
| Does our metric reflect the real outcome? | Epistemic humility | A direct check and a reason to revise the model |

## Source

The framework selection draws on [The Art of Thinking, shared by @sadkatwt](https://x.com/sadkatwt/status/2137129655140524355). The [agent instructions](skills/the-art-of-thinking/SKILL.md) translate those ideas into practical checks for choosing, applying, and combining frameworks.
