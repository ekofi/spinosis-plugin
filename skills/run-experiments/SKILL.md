---
name: run-experiments
description: Use when the user wants to test, A/B test or experiment on a mobile app's onboarding, welcome screen, paywall, RevenueCat offering or onboarding screen order, asks how an experiment or variant is doing, or asks what to test next. Covers reading the Spinosis assignment in a React Native or iOS app and running experiments through the spinosis tools.
---

# Running experiments with Spinosis

Spinosis runs onboarding and paywall experiments for mobile subscription apps and scores them on revenue per exposed user (from RevenueCat). Its own agent shifts new-user traffic toward the leader every hour, holds back challengers that earn clearly less than the control, drafts new challengers and suggests the next test. The `spinosis` tools let you do the same work from here.

## Before changing anything

1. Call `list_experiments`, then `get_experiment_results` for the experiment in question.
2. Quote numbers exactly as the tools return them. Do not recompute rates, lifts or significance yourself.
3. If `enough_data` is false, say the experiment is still collecting data. Do not call a winner.

## Reading the assignment in the app

The app decides what each variant looks like by reading the assignment payload. A variant can only change what the app reads:

| Payload key | What the app does with it |
| --- | --- |
| `headline`, `subtitle` | Welcome screen copy |
| `offering` | RevenueCat offering identifier to show on the paywall |
| `screens` | Onboarding screen ids, in order; skip unknown ids |

If the app does not use the Spinosis SDK yet, stop and tell the user to add it by following the setup steps in their Spinosis dashboard. Do not add it yourself.

Once the SDK is in the app:

- Ask Spinosis for the assignment of the experiment key, with `control` as the fallback and a timeout of about one and a half seconds. In React Native, pass the assignment to `Spinosis.readPayload` to get the payload keys. In iOS, the assignment exposes them as properties.
- Always keep the app's built-in value when a key is missing, and never block onboarding on Spinosis.
- Track `welcome_viewed`, `welcome_cta`, `onboarding_completed` (and `trial_started` if the app has a trial) with `Spinosis.track`.
- The Spinosis user id must equal the RevenueCat App User ID, or revenue cannot be attributed.
- Show the user the code changes before making them.

Wire the code first, then create the experiment with `create_experiment` using the same `experiment_key`. The first variant is the control.

## Changing a running experiment

- Prefer `draft_challenger`, show the draft to the user, and call `approve_proposal` only after they agree. Use `add_variant` when the user gives the exact content.
- `set_autonomy` controls how far the Spinosis agent goes on its own: `suggest` (drafts only on request), `approve` (drafts hourly and waits), `autopilot` (adds challengers within fixed limits). Recommend `approve` until the user trusts the drafts.
- `set_experiment_status` with `completed` ends the experiment. Confirm with the user first.
- Never try to remove or weaken the control. It is the permanent holdout every decision is measured against.

## Explaining what happened

- `get_journal` lists traffic shifts, drafts, applies, dismissals and guardrail holds with their reasons. Use it to answer "why did traffic move" or "why is this variant at 10%".
- A variant marked by the revenue guardrail earned at least 20% less per user than the control with p < 0.05. It keeps the minimum share; a team member can release it in the dashboard.

## Choosing the next test

Call `suggest_next_tests` (set `refresh` to true to draft new ideas; this replaces the waiting ones). Each idea names the funnel step it targets and the lever to use. Check that the app already reads that lever before proposing it, and wire it if not.

## Errors

- "Missing agent key" or "Invalid agent key": the user needs to create a key in the Spinosis dashboard (Settings, then Agent access) and enter it in the plugin's settings.
- "Subscription required": the project's Spinosis subscription is inactive.
