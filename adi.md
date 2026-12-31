# AI Agents (adi)

[`pollora/adi`](https://github.com/Pollora/adi) runs AI agents declared in code: they act through [abilities](abilities.md) only, under a dedicated user, within a budget, and ask a person before a destructive call.

> **In development.** adi is not released yet, and no real model provider has been tried. This page describes its main branch, and can change.

## Requirements

PHP 8.3 and WordPress 7.0 or later, for the AI Client and the Abilities API, with a provider configured in WordPress.

## Declaring an agent

```php
use Pollora\Adi\Adi;
use Pollora\Adi\Domain\Agent\Trigger;

Adi::agent('seo-writer')
    ->instructions('Write a meta description for the post you are given.')
    ->uses('my-site/read-post', 'my-site/write-meta') // abilities your site registers
    ->budget(perRun: 0.10, perMonth: 15)
    ->requiresApproval()
    ->on(Trigger::command('run'), Trigger::schedule('daily'));
```

The same agent can be a class with `#[Agent]`, `#[Uses]`, `#[Budget]`, `#[RequiresApproval]`, `#[OnAction]`, `#[OnSchedule]` and `#[OnCommand]`, found by discovery. An agent without a budget has no cap of its own.

Each agent acts as its own user, `adi-{agent}`, which can only read until you grant more:

```bash
wp user add-cap adi-seo-writer edit_posts
```

## Wiring it

adi has no service container of its own: your code connects its parts, once, when it boots.

```php
use Pollora\Adi\Adi;
use Pollora\Adi\Application\{ExecuteRun, ObservedRunJournal, PurgeRuns, RedactedRunJournal, SettleRun, StartRun, SweepRuns};
use Pollora\Adi\Domain\Run\Retention;
use Pollora\Adi\Infrastructure\Pricing\ConfiguredPricingSource;
use Pollora\Adi\Infrastructure\Routing\ConfiguredModelRouter;
use Pollora\Adi\Infrastructure\WordPress\{AbilityToolGateway, AgentAccount, AiClientModelGateway, Capabilities, HookObserver, LedgerSchema, RunCommand, RunScheduler, RunSchema, Triggers, WordPressDispatcher, WpdbApprovalStore, WpdbBudgetLedger, WpdbConversationStore, WpdbKillSwitch, WpdbRunContent, WpdbRunJournal, WpdbRunStore};

global $wpdb;

(new RunSchema($wpdb))->install();    // at boot: an update does not fire activation
(new LedgerSchema($wpdb))->install();
(new AgentAccount)->register();       // closes sign-in and rights on agents to agent users
(new Capabilities)->install();        // without it, nobody may approve

$agents = Adi::agents();
$retention = new Retention(days: 30);
$runs = new WpdbRunStore($wpdb);
$journal = new RedactedRunJournal(new ObservedRunJournal(new WpdbRunJournal($wpdb), new HookObserver), $retention);
$approvals = new WpdbApprovalStore($wpdb);
$killSwitch = new WpdbKillSwitch($wpdb);
$dispatcher = new WordPressDispatcher;

$execute = fn () => new ExecuteRun(
    $agents,
    $runs,
    $journal,
    new WpdbConversationStore($wpdb),
    new ConfiguredModelRouter(['standard' => ['anthropic/your-model']]),
    new AiClientModelGateway,
    new AbilityToolGateway($agents),
    new WpdbBudgetLedger($wpdb),
    new ConfiguredPricingSource(['anthropic/your-model' => ['input' => 3, 'output' => 15]]), // per million tokens
    $killSwitch,
    $approvals,
);
$sweep = fn () => new SweepRuns($agents, $runs, $journal, $dispatcher, new SettleRun($runs, $journal, $approvals, $dispatcher));
$purge = fn () => new PurgeRuns(new WpdbRunContent($wpdb), $retention);
$start = fn () => new StartRun($agents, $runs, $dispatcher, $killSwitch);

(new RunScheduler($execute, $sweep, $purge))->register();
(new Triggers($agents, $start))->register();
(new RunCommand($agents, $start))->register();
```

`anthropic/your-model` and its price are placeholders: a model without a price is refused.

Runs are carried by Action Scheduler when it is there, by WP-Cron otherwise. On a quiet site, or with `DISABLE_WP_CRON`, call `wp-cron.php` from a system cron.

## Starting a run

| Trigger | Declared with | Starts |
| --- | --- | --- |
| Action | `#[OnAction('save_post')]`, `Trigger::action('save_post')` | when the action fires |
| Schedule | `#[OnSchedule('daily')]` | at each WP-Cron recurrence |
| Command | `#[OnCommand]` | with `wp adi run <agent> [--input=<json>] [--dry-run]` |
| Your code | nothing | `$start()->start('seo-writer', Trigger::manual(), ['post' => 42])` |

A trigger only queues the run: no model is called in the request that triggers.

**What an action tells the agent:** the name of the hook and, for each argument, a number, a boolean or the type and id of a WordPress object. A string is kept only when it names a post status, a post type or a taxonomy, or is the value of `when`, so that a password or a key never reaches the model. The agent reads what it needs through an ability, which checks its rights.

```php
#[OnAction('transition_post_status', when: 'publish')]
```

`when` compares with the first argument, so this also matches every later update of a published post. Nothing an agent does while it runs starts an agent. Revisions, autosaves, auto-drafts and credential hooks such as `password_reset` are ignored.

> **A public action can be fired by anyone.** An agent bound to a new comment can be started by any visitor, and acts with its own rights. Give it a monthly budget, and only abilities this can safely reach.

## Budget caps

`#[Budget]`'s `onExceed` says what happens when a cap is reached:

| `OnExceed` | What the run does |
|---|---|
| `Stop` (default) | It ends, over budget |
| `Downgrade` | It carries on with a model of a lower tier the data may still go to, and ends when none fits |
| `Alert` | It goes past the caps of the agent and of the run, and the monthly cap warns; those of the site and of outside assistants still stop it. With no monthly cap, that of the run stops it |
| `Ask` | Not available yet: it stops |

The first debit of a month that takes the site, an agent or the work of outside assistants to the alert threshold (80 % by default) fires `adi/budget/alert` once, with the scope (`site`, `agent` or `delegated`), the agent id or `null`, what is spent and the cap. AdiTrainer e-mails the site administrator.

## Security

A write is refused when saving it would also strip HTML from a field the call leaves alone, which happens when the agent user, or who asked for the run, may not save unfiltered HTML.

An ability that returns what third parties wrote (comments, orders, form entries) declares `'untrusted' => true` in its `meta`. Its results reach the model named as data, and once a run has read such content, every write it asks for waits for a person. In a mission, the steps that come after one that read such content are held the same way.

What a model writes, answer or arguments, loses the external links it was not given, which become `#link-removed`. A link stays when it goes to the site, to a domain allowed in the settings, or when the run read that whole address, character for character: a part of it was not given. Addresses are read as a browser reads them (HTML attributes, Markdown destinations, style sheets, tabs and line breaks, missing slashes, the escapes of a JSON answer).

Model calls are also capped per minute, 30 for an agent and 60 for the site with `WpdbCallRate` (table: `RateSchema`), given to `ExecuteRun` as `rate`. A run waits for the next minute, and ends if that would pass its time limit.

## Approvals

A destructive call, a call whose effect is not declared, a write that cannot be undone (see [Changesets](#changesets)), a call that publishes and, with `requiresApproval()`, any write, wait for a person.

A call publishes when what its ability says it would change gives an object a `post_status` or a `status` other than draft, pending, auto-draft, inherit or trash: publication, scheduling, a private post, a custom status, a menu item. Uploaded media do not wait, although their file has a public URL, and neither do terms or empty menus.

```php
use Pollora\Adi\Application\DecideApproval;

$decide = new DecideApproval($runs, $journal, $approvals, new AgentAccount, new SettleRun($runs, $journal, $approvals, $dispatcher));

$approvals->pending(20);                                  // ability and exact arguments
$decide->approve($approvalId, get_current_user_id());
$decide->refuse($approvalId, get_current_user_id(), 'Keep that page.');
```

Pass the id of the user who is asking, never one they sent. A user who does not exist, runs an agent or lacks `adi_approve` is refused.

With `new DecideApproval(…, fourEyes: true)`, whoever asked for a run cannot approve its calls, but can still refuse them. This only covers runs someone asked for: one started by an action, a schedule or `wp adi run` without `--user` has no such person, so whoever published the post that started it can approve it.

## Rights

`(new Capabilities)->install()` gives each role its rights once. A right you then take back from a role stays taken back; `uninstall()` removes them all.

| Capability | Allows | Given to |
| --- | --- | --- |
| `adi_view` | Read the dashboard and the journal | Administrator, editor |
| `adi_run_tasks` | Give a task to an existing agent | Administrator, editor |
| `adi_approve` | Approve or refuse what an agent asks | Administrator, editor |
| `adi_manage_agents` | Create and change agents and missions | Administrator |
| `adi_manage_budgets` | Set budgets and prices | Administrator |
| `adi_kill_switch` | Stop agents and let them work again | Administrator |

Only `adi_approve` is enforced by adi today. Code that lets someone start a run or stop an agent checks `(new AgentAccount)->may($userId, Capability::RunTasks)` or `Capability::KillSwitch` first. An approved call acts with the rights of the agent and of who asked for the run, not of who approved it.

## Changesets

A write is recorded with what it changed when the class of its ability can tell: a subclass of `WP_Ability`, registered with `ability_class`, that has these methods.

```php
public function preview(mixed $input): array|WP_Error; // writes nothing
// [['type' => 'post', 'id' => '42', 'before' => [...], 'after' => [...], 'reversible' => true], ...]

public function state(string $type, string $id, array $fields): ?array; // the same fields, as they are now

public function createdId(mixed $result): ?string; // what a creation made
public function restore(string $type, string $id, ?array $before): true|WP_Error; // needed to undo
```

**A write ability without them cannot be undone, and always waits for a person.** So does one without `restore`, or whose `restorable()` says no: its changes are recorded as final. The write abilities of `pollora/content-abilities` 0.2 have all four; removing a term, a file or a menu item, and deleting a post for good, stay final. Those of WordPress itself have none. With `pollora/abilities` 1.3, a `Preview` given to `Ability::create()` provides these methods. Its changeset only says that it was called, and with what. A finished run can be [undone](#undoing-a-run).

## Dry runs

A dry run reads as usual and writes nothing: each write is kept as a pending change, with what the object holds and what it would hold, and nobody is asked to approve. An agent declared with `#[DryRun]` or `dryRun()` only ever simulates; any other can be asked to, per task:

```php
$start()->start('seo-writer', Trigger::manual(), ['post' => 42], dryRun: true);
```

```bash
wp adi run seo-writer --dry-run
```

A call is refused, and nothing is kept, when it could not be undone, or when it touches what an earlier call of the same run already proposes to change, a change of status included: each one is read against the site as it is. Two calls can still depend on each other in ways only the second write shows; applying then stops there, and says so. A creation gives no id, so nothing later in the run can use what it would have made.

A pending change can be applied for 7 days (`new Retention(pendingDays: 7)`), then it is erased. It is kept that long on a redacted site too.

### Applying what was proposed

```php
use Pollora\Adi\Application\ApplyChangeset;

$changesets = new WpdbChangesetStore($wpdb);
$apply = new ApplyChangeset($agents, $runs, $journal, $changesets, new AbilityToolGateway($agents, changesets: $changesets), new AgentAccount, $killSwitch, $retention);

$application = $apply->apply($runId, get_current_user_id()); // applied, calls, error
```

Applying is approving: it needs a person with `adi_approve`, publications included, and takes `fourEyes: true` as `DecideApproval` does. The run must have completed. The calls are made again through their abilities, with the rights of the agent and of who started the run, never by writing the values read earlier.

Every call is checked before the first one is made: each must still change the same objects, from the same values to the same values. One that would not, because someone edited the object since, refuses the whole changeset and nothing is written. Only the fields a call touches are compared. Some of them follow others: WordPress moves the date of a draft each time it is saved, so publishing a draft edited since the simulation is refused.

A call that fails while applying stops the ones after it. What was already written stays, and the result says how many calls were made. Each pending change is made once, whatever the number of requests.

## Undoing a run

```php
use Pollora\Adi\Application\UndoRun;
use Pollora\Adi\Infrastructure\WordPress\WpChangeReversal;

$undo = new UndoRun($runs, $journal, $changesets, new WpChangeReversal, new AgentAccount);

$reversal = $undo->undo($runId, get_current_user_id()); // restored, unrestored, conflicts
```

It needs a person with `adi_approve` and a run that is over. Changes are put back newest first, through their abilities, as the user of the agent. The HTML filters are off while it writes, so what goes back is what the site held. The kill switch and the removal of an agent do not stop an undo.

Nothing is written over someone else's work. Each object is read first: when a field the run touched no longer holds what the run left there, the whole undo is refused and `conflicts` lists every such change. Only those fields are compared.

What cannot be put back is listed in `unrestored`, with the reason, and the rest is restored: a permanent deletion, a write whose ability could not tell what it changed, an object removed since, values erased by the retention, or a restore the ability refuses, such as removing a term or a menu that is used elsewhere by now. A post the run created goes to the bin.

An undo that stops part way, on a refusal or a dead process, is asked again and carries on. Undoing also discards what the run proposed and nobody applied. WordPress hooks fire on restore as on any write, so what they did the first time, such as sending a message, is not taken back.

### Changing the arguments

A person who approves may put other arguments in place of those asked: `$decide->approve($approvalId, $userId, arguments: [...])`, or `arguments` on the approve route. They are checked against the ability, against the agent's rights and against the person's own permission, and count as that person's approval. What the agent asked is kept unchanged beside them, the call runs with the new ones, and the model is told what ran. `POST /approvals/{id}/preview` shows what they would change.

## Missions

A mission carries several agents' tasks in an order you declare. Each step is an ordinary run: same rights as whoever started the mission, same budgets, approvals and journal.

```php
use Pollora\Adi\Adi;

Adi::mission('weekly-news')
    ->label('Weekly news')
    ->step('research', 'researcher')
    ->step('write', 'writer', after: ['research'], task: fn (array $results) => ['notes' => $results['research']])
    ->checkpoint('review', 'Publish this draft?', after: ['write'])
    ->step('publish', 'publisher', after: ['review']);
```

Or as a class, found by `MissionDiscovery`. The method names give the step ids, and the order of the methods is the order of the steps:

```php
use Pollora\Adi\Attributes\Checkpoint;
use Pollora\Adi\Attributes\Mission;
use Pollora\Adi\Attributes\Step;

#[Mission('weekly-news', label: 'Weekly news')]
final class WeeklyNews
{
    #[Step('researcher')]
    public function research(): array
    {
        return ['topic' => 'news'];
    }

    #[Step('writer', after: ['research'])]
    public function write(array $results): array
    {
        return ['notes' => $results['research']];
    }

    #[Checkpoint('Publish this draft?', after: ['write'])]
    public function review(): void {}
}
```

- A step waits for the steps in `after`, declared before it. Steps that do not wait for each other run side by side.
- A step's method is given what all the steps before it answered, by id. Without a method, a step is given the answers of the agents it waits for, looking past checkpoints.
- Throw `InvalidStepResultException` to stop the mission. Its message is shown: put no content in it.
- An answer over 20,000 bytes is not handed on: the mission fails.
- A checkpoint waits for a person who may approve. With four eyes, whoever started the mission cannot approve it.
- A failed run, a refused checkpoint or a stopped agent ends the mission, and its open runs are cancelled.
- A mission declared wrong is left out, and `Adi::missions()->problems()` says why.
- In a dry run, checkpoints pass by themselves, since nothing is written.
- Undoing a mission undoes its runs from the one that ended last, and stops at the first that cannot be undone whole.

A waiting mission holds no PHP process. The pauses are kept by the workflow engine of [Neuron](https://github.com/neuron-core/neuron-ai) in the database, signed with a key of the site.

### Wiring missions

```php
(new MissionSchema($wpdb))->install();

$waker = new WordPressMissionWaker;
(new MissionScheduler($workflow, $advance, $store, $waker, $retention))->register();
(new RestMissions(Adi::missions(), $store(), $runs, $start, $decide, $undo, redacted: $redacted))->register();
```

`$workflow`, `$advance`, `$store`, `$start`, `$decide` and `$undo` are closures returning `MissionWorkflow`, `AdvanceMission`, `MissionStore`, `StartMission`, `DecideMission` and `UndoMission`. A mission moves as soon as a run ends when the journal is wrapped in `ObservedRunJournal` with a `HookObserver`; otherwise at each sweep. AdiTrainer does all of this.

Budgets apply per site and per agent. There is no budget per mission or per step yet.

| Route | Right |
|---|---|
| `GET /adi/v1/missions`, `GET /adi/v1/missions/{id}/diagram` (Mermaid) | `adi_view` |
| `POST /adi/v1/missions/{id}/start` (`dry_run`) | `adi_run_tasks` |
| `GET /adi/v1/mission-runs`, `GET /adi/v1/mission-runs/{uuid}` | `adi_view`; answers, reasons and why an action failed need `adi_approve`. Each step lists the `failures` of its run, and the list counts the `failed_actions` of each mission |
| `POST /adi/v1/mission-runs/{uuid}/checkpoints/{step}/approve` and `/refuse`, `/cancel`, `/undo` | `adi_approve`, a signed-in person |

## Admin settings

An agent declared with `adminEditable(...)`, or `#[AdminEditable]`, lets the admin switch it off (`Enabled`), replace its schedules (`Schedule`), its caps (`Budget`) or how much it asks for approval (`Approval`). Everything else stays as the code says, and so does a field the code locks again. Destructive, unknown, publishing and irreversible calls, and those named for approval, wait for a person whatever the setting.

Give the registry a store before agents are read:

```php
use Pollora\Adi\Infrastructure\WordPress\WpdbSettingsStore;

Adi::agents()->useSettings(new WpdbSettingsStore($wpdb));
```

A switched off agent is not triggered, and neither starts, resumes nor applies anything. Settings that cannot be read stop the agent. A site that stops wiring the store goes back to what the code says, a switched off agent included.

## Agents created in the admin

A developer offers abilities to them in their meta, with the rights the user of an agent needs:

```php
wp_register_ability('my-site/summarise', [
    // label, description, category, callbacks…
    'meta' => [
        'available_to_admin' => true,
        'agent_capabilities' => ['edit_posts'],
        'annotations' => ['readonly' => false],
    ],
]);
```

Install `AgentSchema`, give the registry the store with `useAuthored(new WpdbAuthoredAgentStore($wpdb))`, and register `RestAuthoring` (`adi/v1/authoring`). It takes `adi_manage_agents`; caps are set only by who also holds `adi_manage_budgets`, and writes are refused to application passwords.

- Every write such an agent proposes waits for a person.
- It never holds a right the person saving it lacks. The rights given are taken back when the ability is removed or the agent deleted.
- An ability that stops being offered stops being usable at once.
- The code wins: an agent it declares under the same id replaces the one of the admin.
- `ExportAgent::php()` writes one as the PHP that declares it.

Creating and editing are locked on a production site (`wp_get_environment_type()`, which is `production` when nothing sets it). `define('ADI_ADMIN_AUTHORING', true);` or `false` decides otherwise. Existing agents keep running, and can still be switched off, exported and deleted.

## Budgets set from the admin

`EffectiveBudgets` gives the cap of the site, the alert threshold (80% by default) and the price of each model: what the code sets comes first and cannot be changed from the admin; for the rest, what was saved applies. Saved settings that cannot be read spend nothing. A run keeps the cap it started with. Reaching the threshold fires `adi/budget/alert` once a month for each envelope.

## Models and retention set from the admin

`EffectiveSettings` gives the models of each tier, the providers each kind of data may reach and the retention: what the code sets comes first; for the rest, what was saved applies. Saved settings that cannot be read use no model, keep no content, and `retentionToPurge()` returns null: purge nothing then.

```php
$store = new WpdbSiteSettingsStore($wpdb);
$settings = new EffectiveSettings($store, codeTiers: [], codeProviders: [], codeRetention: null);
$router = new SettingsModelRouter($settings); // instead of ConfiguredModelRouter

(new RestSiteSettings(
    $agents,
    fn () => $settings,
    fn () => new ChangeSiteSettings($settings, $store),
    fn () => (new AiClientModelGateway)->providers(), // calls the providers: keep the answer a while
))->register();

(new RestKillSwitch($agents, fn () => new StopAgents($agents, $runs, $journal, $killSwitch), fn () => $killSwitch))->register();
```

Give `$settings->retention()` to `RedactedRunJournal`, `RestApi` and `ApplyChangeset`.

## Figures and suggestions

`GET /adi/v1/insights` (`adi_view`) gives, for each agent and model over 90 days: runs, calls and failed calls, approvals decided and approved as asked, average cost and time at work. Dry runs are left out, and only the 2,000 newest runs of the site are read.

From 20 cases, adi suggests trying a smaller or a larger tier, or names a model that often fails. It only reads: nothing changes what an agent uses.

```php
(new RestInsights(Adi::agents(), fn () => new ModelInsights(new WpdbRunFacts($wpdb)), $settings->tiers(...)))->register();
```

## Evaluations

Declare reference cases for an agent, then compare models on them:

```php
Adi::evaluation('alt-writer')
    ->case('a photo', ['attachment' => 12], [
        Expectation::length(20, 125),
        Expectation::contains('garden'),
        Expectation::proposes('core/update-media'),
        Expectation::that('does not start with "image of"', fn (Outcome $o) => ! str_starts_with(strtolower($o->answer), 'image of')),
        Expectation::judged('Describes what a blind reader needs, without guessing names.'),
    ]);
```

```bash
wp adi eval alt-writer --models=anthropic/claude-haiku-4-5,anthropic/claude-sonnet-4-6 --max-cost=1 --min-score=80 --user=editor
```

The command gives the score, the examples passed, the cost and the time of each model. With `--min-score`, it exits with an error when a model scores under it or did not run every case, for use in CI.

- Each case is a dry run: it reads the site, writes nothing, and its proposals are discarded once checked. `proposes()` only sees abilities that can be simulated.
- Calls are real and count in the budgets. `--max-cost` (1 by default) stops further cases.
- A judged expectation is scored by the expert tier, which may only use the providers allowed for the sensitivity of the agent.
- Reports keep figures only. `GET /adi/v1/evaluations` (`adi_view`) returns the last one of each model. Human judgement is the approval rate of `/adi/v1/insights`.

Wire the command and the route:

```php
(new EvalCommand(Adi::agents(), Adi::evaluations(), $evaluation, $router))->register();
(new RestEvaluations(Adi::agents(), Adi::evaluations(), fn () => new WpdbEvaluationStore($wpdb)))->register();
```

`$evaluation` builds `EvaluateAgent` with a `StartRun` given `new NoDispatch`, and an `ExecuteRun` whose router is `ConfiguredModelRouter::only($model, $providers)` for a named model.

## Usage report

`GET /adi/v1/usage?from=2026-01&to=2026-03` gives, by month, what each agent did inside each mission or outside any: runs, completed, failed or timed out, finished, approvals decided and approved as proposed, cost, and time saved. It needs `adi_view`, and works with an application password, so that another tool can read it. `format=csv` returns the same rows as a file. One request covers up to 12 months, and this month when none is named.

Months are those of the site, and a run belongs to the month it was started in. Dry runs and evaluations are billed but are not work done: their cost is kept apart and they count nowhere else.

Time saved is your estimate of what one job takes a person, multiplied by the jobs completed. It stays empty until you declare it:

```php
Adi::agent('alt-writer')->timeSaved(5); // or #[EstimatedTimeSaved(minutes: 5)] on the class
```

AdiTrainer shows the same figures on its **Usage** screen.

## Outside assistants

An assistant connected to the site, such as Claude through MCP Connector, can hand work to agents as the person it is connected as.

| Ability | Does | Right |
|---|---|---|
| `adi/list-agents` | The agents and missions that can be given work | `adi_run_tasks` |
| `adi/run-agent` | Gives a task, returns the run id | `adi_run_tasks` |
| `adi/start-mission` | Starts a mission | `adi_run_tasks` |
| `adi/get-run` | Where a run or mission run stands, what it answered and proposes | your own, or `adi_view` |
| `adi/cancel-run` | Stops a run or mission run | your own, or `adi_approve` |

To connect one: run MCP Connector 3.2 or later, select the `adi/*` abilities in its settings, and grant `adi:run` on the consent screen. A token without that scope is refused, even one that may write. An application connected earlier must be connected again.

Nothing approves here: what waits for a person is decided in AdiTrainer. The agents work within your rights and their approval rules, and spend the budget of the site. Their work can also be held to a monthly amount of its own, on the **Budgets** screen. The journal names it.

## REST API

`adi/v1` is what AdiTrainer and integrations use. Register both halves when your code boots:

```php
$fourEyes = false; // give the same answer to both use cases below

$prices = new ConfiguredPricingSource(['anthropic/your-model' => ['input' => 3, 'output' => 15]]);
$budgetStore = new WpdbBudgetSettingsStore($wpdb);
$effective = new EffectiveBudgets($budgetStore, $prices); // a third argument sets the cap of the site in code
$budgets = new WpdbBudgetLedger($wpdb, $effective->siteCap());
$conversations = new WpdbConversationStore($wpdb);
$gateway = new AbilityToolGateway($agents, changesets: $changesets);
$router = new ConfiguredModelRouter(['standard' => ['anthropic/your-model']]);

(new RestApi($agents, $runs, $journal, $approvals, $changesets, budgets: $budgets, killSwitch: $killSwitch, fourEyes: $fourEyes, conversations: $conversations, preview: $gateway, alertPercent: fn () => $effective->alertPercent()))->register();

(new RestActions(
    $agents,
    $runs,
    $approvals,
    start: fn () => new StartRun($agents, $runs, new WordPressDispatcher, $killSwitch),
    decide: fn () => new DecideApproval($runs, $journal, $approvals, new AgentAccount, $settle, fourEyes: $fourEyes, review: $gateway),
    apply: fn () => new ApplyChangeset($agents, $runs, $journal, $changesets, $gateway, new AgentAccount, $killSwitch, $retention, fourEyes: $fourEyes),
    undo: fn () => new UndoRun($runs, $journal, $changesets, new WpChangeReversal, new AgentAccount),
    cancel: fn () => new CancelRun($runs, $journal, new AgentAccount),
    estimate: fn () => new EstimateTask($agents, $router, $effective, $gateway, $runs),
    settings: fn () => new ChangeSettings($agents, new WpdbSettingsStore($wpdb)),
    preview: fn () => new PreviewEdit($approvals, $runs, $gateway, $gateway),
))->register();

(new RestBudgets(
    $agents,
    fn () => $effective,
    fn () => $budgets,
    fn () => new ChangeBudgets($effective, $budgetStore),
    fn () => $router->models(),
))->register();
```

Give `$effective`, not `$prices`, to whatever takes a pricing source, `ExecuteRun` included, so that the prices saved by the admin are the ones charged.

| Route | Right |
|---|---|
| `GET /agents`, `GET /agents/{id}` | `adi_view` |
| `GET /status` (`since`): runs by status, pending approvals, spending of the month, stop | `adi_view` |
| `GET /runs` (`agent`, `status`, `from`, `to`, `object_type`, `object_id`, `page`, `per_page`), `GET /runs/{id}` | `adi_view`; `object_type` and `object_id` need `adi_approve` |
| `GET /runs/{id}/changes`, `GET /approvals` | `adi_approve` |
| `GET /runs?awaiting_apply=1`: dry runs whose changes wait | `adi_approve` |
| `POST /tasks` (`agent`, `inputs`, `dry_run`, `key`) | `adi_run_tasks` |
| `GET /tasks/agents`, `POST /tasks/estimate` (`agent`, `inputs`) | `adi_run_tasks` |
| `POST /approvals/{id}/approve` (`comment`, `arguments`), `POST /approvals/{id}/refuse` (`comment`) | `adi_approve` |
| `POST /approvals/{id}/preview` (`arguments`) | `adi_approve` |
| `POST /runs/{id}/apply`, `POST /runs/{id}/undo`, `POST /runs/{id}/cancel` | `adi_approve` |
| `POST /kill-switch` (`action` stop or resume, `agent`) | `adi_kill_switch` |
| `GET /settings`, `POST /settings` (`tiers`, `providers`, `retention`, `start_over`) | `adi_manage_agents` |
| `GET /budgets`, `POST /budgets` (`site_monthly_micros`, `alert_percent`, `prices`) | `adi_manage_budgets` |
| `POST /agents/{id}/settings` (`enabled`, `schedule`, `budget`, `approval`) | `adi_manage_agents`, plus `adi_manage_budgets` for `budget` |

A waiting request comes with who asked, whether the reader may approve it, what the model wrote and the changes the call would make, read without writing.

The users of agents are refused everywhere, whatever their role. Without `adi_approve`, a run shows no inputs and no reason, and its events no arguments, results or reasons.

A task is given in the name of the signed in person, whose rights bound the run. The same task sent twice with the same `key` starts once.

Approving, refusing, applying, undoing, cancelling and changing settings are for a person signed in to the site: a request authenticated by an application password, which an assistant may hold, is refused. `applicationPasswordsMayDecide: true` allows it. By default, access tokens of `pollora/oauth-server` do not reach these routes: it holds them to the routes they were issued for (use 0.2.1 or later).

## Watching runs

With `HookObserver`, each fact of a run is an action that receives a `RunEvent`: `pollora/adi/status_changed`, `model_called`, `tool_started`, `tool_called`, `approval_requested`, `approval_decided`, `changeset_applied`, `changeset_undone`.

## Retention and personal data

The content of an ended run (inputs, conversation, arguments, results, reason, comments) is erased after 30 days. Changesets, the arguments and values they hold included, are kept 90 days (`new Retention(changesetDays: 90)`), pending changes of [dry runs](#dry-runs) 7 days. Runs, costs, tokens and decisions stay. With `new Retention(redacted: true)`, neither the journal nor the hooks are given content, and the rest is erased at the first purge after the run ended. The content is still sent to the model: which providers may receive personal data is what the router decides.

## Stopping agents

A person with `adi_kill_switch` stops all agents or one through `POST adi/v1/kill-switch`, or on the command line with `wp adi stop [<agent>]` and `wp adi resume [<agent>]`:

```php
(new KillSwitchCommand(fn () => new StopAgents($agents, $runs, $journal, $killSwitch), fn () => $killSwitch))->register();
```

```php
use Pollora\Adi\Application\StopAgents;

$stop = new StopAgents($agents, $runs, $journal, $killSwitch);
$stop->stop('seo-writer'); // or $stop->stop() for every agent
$stop->resume('seo-writer');
```

## Bundling it in a plugin

A plugin that ships `pollora/adi` requires its `bootstrap.php`, so that the newest copy of the site serves every class, and reads no class of `Pollora\Adi` before `plugins_loaded`:

```php
require_once __DIR__.'/vendor/autoload.php';
require_once __DIR__.'/vendor/pollora/adi/bootstrap.php';
```

## Testing

`Adi::fake()` runs an agent on responses written in advance, without WordPress, model or database. See the [README of adi](https://github.com/Pollora/adi#testing-agents).
