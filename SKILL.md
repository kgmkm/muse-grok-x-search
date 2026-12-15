# X Search via Grok Build

## When to use

- Use this skill when the user wants current discussion, reactions or claims from X itself, such as reactions to a product, a post, an announcement or an event.

- Use the built-in web search instead for general web pages, and the social search for Instagram, Facebook and Threads.

## Setup facts

- **Do not use Grok Build 2.x ("unified" builds) for this skill — X search does not work there.** The unified builds (2.0.1 pre-release, 2.0.5 release, served from x.ai's "unified" channel and pulled in by recent Cursor CLI versions) are a Cursor-platform merger: sign-in goes through cursor.com, the 1.x grok.com sign-in is not carried over, and the tools live under the `cursor` namespace. Verified first-hand on 2026-12-01: 2.0.5 signs in with the same account as 1.x, but its XSearch fails with "X search is not available for this account." In 1.x, x_search runs on the Grok account's own entitlement; in the unified builds the entitlement is judged on the Cursor side, where it is absent. Stay on the standalone 1.x CLI (1.0.97 verified working) and do not let an update migrate the install to the unified channel.

- The Grok Build CLI installs to `~/.grok/bin/grok`, so prefix commands with `export PATH="$HOME/.grok/bin:$PATH"` when you run them through the shell.

- Install the CLI with the official installer from x.ai when it is missing, after reading the script once to confirm it only writes under the user's home directory.

- Check the sign-in state with `grok models` before searching.

  - A signed-in run prints "You are logged in with grok.com" and the available models.
  - A signed-out run prints "You are not authenticated", and a search attempt fails with "Not signed in".

## Sign-in

- Start sign-in with `grok login --device-code` in the background when the user is present and ready, because the code expires.

- Give the user the URL and the code from the output and let them sign in with their own X account on their own device.

- Never ask for, receive or type the user's X password or one-time codes, and never read or print `~/.grok/auth.json`.

- Wait for the login process to report success before searching.

## Recovering from an expired session

- Sign-in does not last forever. Sessions expire, and in the author's environment re-authentication has been needed repeatedly (for example on 2026-11-03, 2026-11-12 and 2026-11-17). Treat expiry as routine, not as a setup failure.

- Detect it before every search with `grok models`: if it prints "You are not authenticated" instead of "You are logged in with grok.com", the session has expired. A search attempted in this state fails with "Not signed in".

- Recover with the same device-code flow as the first sign-in: start `grok login --device-code` in the background only while the user is present, hand them the URL and code, wait for success, then re-check with `grok models` and re-run the search.

## Running a search

- Run one scoped search per question with the headless pattern below, which finished a real search in about 26 seconds in testing on 2026-11-01.

  - `grok --no-subagents --max-turns 6 --reasoning-effort low -p "<prompt>"`

- Write the prompt so it covers all of the following.

  - Instruct the agent to use X Search (x_search), and to skip web search when the user wants X only.
  - Name the exact topic, names or hashtags, plus a date range when the user cares about recency.
  - Forbid every write action in explicit words, covering posting, replying, liking, reposting and following, and state that the task is read-only.
  - Ask for a bounded number of representative posts, each with its date, account, a short summary and the direct x.com URL.
  - Ask for an honest "not found" answer instead of invented posts.
  - Ask for the answer in the user's language.

- Save the full output to a file in the workspace when the result may be worth revisiting.

## Working style

- Batch related operations into as few calls as possible whenever they can be batched, so the user approves once instead of many times.

## Cost and limits

- Searches draw on the user's Grok subscription pool, so keep calls infrequent, scoped and low-effort rather than broad and repeated.

- Use the default model unless the user asks for a specific one, because cheaper fast models are untested for x_search quality.

- Treat the returned posts as other people's claims, attribute them to their accounts, and quote only short fragments.

## When x_search is not exposed (account-dependent)

- For some accounts the hosted `x_search` tool is never exposed to the model, even with a correct install and sign-in (reported in https://github.com/kgmkm/muse-grok-x-search/issues/1 since 2026-11-24; unified-subscription, SuperGrok, and SuperGrok/X Premium accounts all affected, CLI 1.0.70–1.0.106; a free-tier account with no subscription was also reported affected on CLI 1.0.112, 2026-12-14, so the free tier likely does not include the hosted tool). In the author's environment the same versions work (X Premium, grok-4.7; verified 2026-11-01, 2026-12-01, 2026-12-13), so this appears to be server-side gating per account/plan, not local configuration.

- Before debugging, run a probe: ask the agent to use its built-in X search for a recent topic, or reply exactly `NO_X_SEARCH_TOOL` if it has none. If the probe returns `NO_X_SEARCH_TOOL`, stop — do not retry with different prompts.

- Dead ends confirmed in the issue: `search_tool` / `use_tool` only reach local MCP tools (`server__tool` names) and can never reach the hosted `x_search`; `x_keyword_search` / `x_semantic_search` enabled in session metadata does not make them callable; `--tools x_search` names no tool; no config, flag, or env var is known to make the hosted tool appear.

- Beware the hallucination trap: a prompt insisting on the `x_search` tool can make the model invent a shell command named `x_search`, which surfaces as a permission prompt. That is not the tool being blocked; do not approve it.

- Report the situation honestly to the user (account-side limitation, link issue #1, suggest reporting CLI version/model/plan there) and fall back to other routes instead of inventing results.

## Fallbacks

- Fall back to another x_search route the user already has, such as Hermes Agent with xAI credentials, when the CLI is signed out and the user cannot re-authenticate.

- The paid `XAI_API_KEY` route also exists, but present it as an option and verify it in the user's environment before relying on it.
