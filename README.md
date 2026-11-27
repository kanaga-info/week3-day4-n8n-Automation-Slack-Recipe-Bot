# 🍳 Slack Recipe Bot – n8n Automation

An n8n workflow that runs entirely inside Slack. Type the name of a recipe in a Slack channel, and an AI replies in the same channel with the products and ingredients you need to make it.

> Assignment 8 – n8n Automation · CAIE Course Program (Social Eagle)

---

## Demo

```
User (in Slack):  Paneer Butter Masala

Recipe Bot:       🛒 To make Paneer Butter Masala you'll need:
                  • Paneer – 250 g
                  • Butter – 2 tbsp
                  • Tomatoes – 4 medium
                  • Onion – 1 large
                  • Cashews – 10–12
                  • Fresh cream – 3 tbsp
                  • Ginger-garlic paste – 1 tbsp
                  • Kashmiri chilli powder, garam masala, kasuri methi, salt
```

---

## Workflow

```
Slack Trigger
   │
Ignore Bot Messages (IF)          ← stops the bot replying to itself
   │
Capture Recipe Name (Edit Fields)
   │
Is Recipe Valid? (IF)
   ├── true ──► Basic LLM Chain ◄── OpenAI Chat Model (gpt-4o-mini)
   │                 │
   │            Format for Slack (Code)
   │                 │
   │            Send Ingredient List (Slack)
   │
   └── false ─► Ask to Rephrase (Slack)
```

| Node | Type | Purpose |
|---|---|---|
| Slack Trigger | Slack Trigger | Starts when a new message is posted in the channel |
| Ignore Bot Messages | IF | Drops messages from bots (including its own replies) to prevent loops |
| Capture Recipe Name | Edit Fields (Set) | Stores `recipe`, `channel` and `user` from the Slack message |
| Is Recipe Valid? | IF | Catches empty or junk input such as `123` or `!!` |
| Basic LLM Chain | Basic LLM Chain | Generates the ingredient list with approximate quantities |
| OpenAI Chat Model | OpenAI Chat Model | LLM used by the chain (gpt-4o-mini, temperature 0.3) |
| Format for Slack | Code | Converts Markdown to Slack formatting and handles `UNCLEAR` replies |
| Send Ingredient List | Slack | Posts the list back to the same channel |
| Ask to Rephrase | Slack | Asks the user to type a valid recipe name |

### AI prompt

```
List all the products and ingredients needed to make {{ recipe }}.
Return a clear bulleted list with approximate quantities (for about 4 servings).
Keep it short and practical: one line per item, starting each line with "- ".
Do not include cooking steps.
If the recipe name is not recognisable, reply with one line starting with
UNCLEAR: and a short sentence asking the user to rephrase.
```

### Handling unclear or empty input

| Input | Result |
|---|---|
| `Paneer Butter Masala` | Ingredient list |
| `123`, `!!`, empty | "I didn't catch a recipe name…" (IF node, no AI call) |
| `asdfgh qwerty` | AI returns `UNCLEAR:` and the bot asks the user to rephrase |

---

## Files

| File | Description |
|---|---|
| `slack-recipe-bot.json` | n8n workflow export (import into n8n) |
| `slack-app-manifest.yaml` | Slack app manifest: creates the bot with the right scopes and events |
| `README.md` | This file |

---

## Setup

### Prerequisites
- n8n reachable over public **HTTPS** (n8n Cloud or self-hosted, e.g. Hostinger VPS). Slack cannot reach `localhost`.
- A Slack workspace where you can create apps
- An OpenAI API key (or swap in Gemini, Groq, etc. in the model node)

### 1. Create the Slack app
1. Go to https://api.slack.com/apps → **Create New App** → **From a manifest**.
2. Pick your workspace, paste `slack-app-manifest.yaml` (YAML tab), and change `request_url` to your own n8n webhook URL.
3. **Install App** → **Install to Workspace** → copy the **Bot User OAuth Token** (`xoxb-…`).
4. **Basic Information** → **App Credentials** → copy the **Signing Secret**.

Bot scopes: `chat:write`, `channels:history`, `channels:read`, `groups:history`, `groups:read`, `users:read`
Bot events: `message.channels`, `message.groups`

### 2. Set up n8n
1. **Workflows** → **Import from File** → `slack-recipe-bot.json`
2. Create credentials:
   - **Slack API**: Access Token = bot token, Signature Secret = signing secret
   - **OpenAI**: your API key
3. Attach the Slack credential to **Slack Trigger**, **Send Ingredient List** and **Ask to Rephrase**. Attach the OpenAI credential to **OpenAI Chat Model**.
4. In **Slack Trigger**, set *Channel to Watch* to your **channel ID** (starts with `C…`, not `#channel-name`).
   Find it in Slack: click the channel name, and the Channel ID is at the bottom of the popup.
5. Click **Publish** (or **Active**).

### 3. Connect Slack to n8n
1. Open the Slack Trigger → **Webhook URLs** → **Production URL** and copy it.
2. In the Slack app → **Event Subscriptions** → paste it as the **Request URL** → wait for **Verified ✓** → **Save Changes**.
3. In the Slack channel, run `/invite @Recipe Bot`.
4. Type a recipe name **in the channel**.

---

## Troubleshooting

| Problem | Cause / fix |
|---|---|
| Trigger keeps "waiting for trigger event" | The channel is set as `#name` instead of the channel ID (`C…`) |
| `This webhook is not registered for GET requests` | Normal when you open the URL in a browser. Slack sends POST requests. |
| `Your URL didn't respond with the value of the challenge parameter` | Test URL: click **Listen for test event** first. Production URL: the workflow must be published. Also check that the **Signature Secret** matches the Slack app's Signing Secret. |
| `Sending messages to this app has been turned off` | You're messaging the bot's DM. Post in the channel instead. |
| Bot doesn't reply | Invite the bot to the channel and check `message.channels` is subscribed |

**Test URL vs production URL**
- `…/webhook-test/…` only works while **Listen for test event** is running (about 2 minutes).
- `…/webhook/…` works all the time while the workflow is published. Use this one for the demo.

---

## Security
- No API keys or tokens are stored in this repository. They live in **n8n credentials** only.
- The exported workflow JSON contains credential *names*, not their secrets.

---

## Tech stack
**n8n** · **Slack API** (Events API + chat.postMessage) · **OpenAI gpt-4o-mini** via the n8n LangChain Basic LLM Chain
