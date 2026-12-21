# Spinosis for Claude Code

Run onboarding and paywall experiments for your mobile subscription app from Claude Code. Read results, create experiments, approve the Spinosis agent's challengers and ask what to test next, all measured in subscription revenue.

[Spinosis](https://spinosis.com) assigns each user a sticky variant, attributes RevenueCat purchases to it, shifts new-user traffic toward the leader and holds back any challenger that earns clearly less than the control.

## Install

1. In Spinosis, open **Settings → Agent access** and create an agent key. It is a secret: keep it out of your app and your repository. It is not the SDK key.
2. Add the marketplace and install the plugin:

   ```bash
   claude plugin marketplace add ekofi/spinosis-plugin
   claude plugin install spinosis@spinosis
   ```

3. Enter your agent key when Claude Code asks for it. It is stored in Claude Code's credential store.

Check the connection with `/mcp` in Claude Code: `spinosis` should show as connected.

## What it adds

- **MCP server** `https://spinosis.com/api/mcp` with tools to list experiments, read per-variant results, create experiments and variants, start/pause/complete them, set agent autonomy, draft/approve/dismiss challengers, read the agent journal and get next-test suggestions.
- **Skill** `run-experiments`, which teaches Claude how to wire the Spinosis SDK into a React Native or iOS app and how to run experiments safely.

Every action taken through the plugin appears in the experiment's agent journal, labeled as coming from MCP.

## Try

- "How is the welcome_page experiment doing?"
- "What should we test next on onboarding?"
- "Set up an experiment that tests our annual-first paywall offering against the current one."

## Requirements

A Spinosis account with an active subscription. See [pricing](https://spinosis.com/pricing) and the [docs](https://spinosis.com/docs).

## Support

Help: https://support.ekofi.com/spinosis · Privacy: https://spinosis.com/privacy · Terms: https://spinosis.com/terms
