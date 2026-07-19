# Ultimate Korg — Privacy Policy

**Effective date:** 10 July 2026

Ultimate Korg is designed around one principle: your data belongs to you.

## What the extension collects

Nothing is collected by the developer. Ultimate Korg has no servers, no
analytics, no telemetry, and no tracking of any kind.

## What is stored, and where

All data is stored locally in your browser via `chrome.storage.local`:

- Your API key and settings
- Pinned memories you create
- Your conversation history with Korg
- A usage counter (request and token counts)

None of this ever leaves your machine, with one exception, below.

## What is sent, and to whom

When you send Korg a message, the following is sent **only** to the AI provider
you configured yourself (Anthropic, OpenAI, or a custom OpenAI-compatible
endpoint):

- Your message and recent conversation history
- Tweets currently visible on your X page, when used as context
- Your pinned memories and persona settings

That transmission is governed by the privacy policy of the provider you chose.
The developer of Ultimate Korg never receives, sees, or stores any of it.

## Data control

- **Export:** the options page exports all stored data as JSON in one click
  (your API key is excluded from exports).
- **Delete:** the options page erases all stored data in one click.
  Uninstalling the extension also removes all stored data.

## Permissions explained

- `storage` — save your settings, memories, and conversations locally
- Host access to `api.anthropic.com` / `api.openai.com` — call the AI provider
  you configured, and nothing else
- Content script on `x.com` / `twitter.com` — read tweets already rendered in
  your browser and display the Korg sidebar

## Changes

Any change to this policy will be published with a new extension version and
an updated effective date.

## Contact

Publish your contact email here before submitting to the Chrome Web Store.
