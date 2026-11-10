![Getting started: Walk through the four setup steps, from first try to daily use.](images/header-getting-started-preen-thunderbird-jerry-reinitz.jpg)

# Getting started

Preen shows four steps at the top of its settings page. This page walks through them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/JR91387/Preen-AI-email-sorting/blob/main/docs/screenshots/preen-thunderbird-ai-email-sorting-settings-setup-dark-jerry-reinitz-software-engineer.png?raw=true">
  <img alt="Preen for Thunderbird by Jerry Reinitz, Software Engineer and Developer: the Getting started card in Settings, AI email sorting with the Jev model" src="https://github.com/JR91387/Preen-AI-email-sorting/blob/main/docs/screenshots/preen-thunderbird-ai-email-sorting-settings-setup-light-jerry-reinitz-software-engineer.png?raw=true">
</picture>

Each step gets a check mark when it is done. When all four are done, the card shrinks to one line: **Setup complete**. Click it to see the steps again.

## How Preen sorts one message

```mermaid
flowchart LR
  A["1. Message<br/>Thunderbird gives Preen the message"] --> B["2. Local checks<br/>on your computer"]
  B --> C["3. Ask Jev<br/>the only step that leaves your computer"]
  C --> D["4. Decide<br/>your settings turn scores into tags"]
  D --> E["5. Apply or preview<br/>tag it, or just log it"]
  classDef sent fill:#fde8c8,stroke:#c77700,color:#1a1a1a
  class C sent
```

Only step 3 sends anything out. It goes to the provider you chose. See [Privacy and data](Privacy-and-Data).

## The four steps

### Step 1. Read what Preen sends, and agree

Open **Provider & cost**. Read the short note about what is sent. To see every item and why Preen sends it, open **Everything that is sent, and why**. Choose how much of each message to send. **Surface** sends no message text. **Deep** also sends about 2,000 characters of it. Click **I agree, allow sending** if you are happy with it. Until you do, Preen sends no mail.

### Step 2. Add your key and test it

1. Get an API key from OpenRouter or TypeSafe. [Getting an API key](Getting-an-API-Key) shows how.
2. Paste it in the **API key** box.
3. Click **Test connection**. It sends no mail.

If your provider reports a cost for the test, Preen fills in the price and shows what sorting 100 or 1,000 emails would cost, as an estimate. See [Costs and limits](Costs-and-Limits).

We suggest a key made just for Preen, with a credit limit at your provider. Then a leaked key can only spend that much.

### Step 3. Preview a few messages

Right-click a message in Thunderbird. Choose **Preview with Preen (no changes)**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/JR91387/Preen-AI-email-sorting/blob/main/docs/screenshots/preen-thunderbird-ai-email-sorting-right-click-menu-dark-jerry-reinitz-software-engineer.png?raw=true">
  <img alt="Preen for Thunderbird by Jerry Reinitz, Software Engineer and Developer: the Thunderbird right-click menu with the Preen choices, AI email sorting with the Jev model" src="https://github.com/JR91387/Preen-AI-email-sorting/blob/main/docs/screenshots/preen-thunderbird-ai-email-sorting-right-click-menu-light-jerry-reinitz-software-engineer.png?raw=true">
</picture>

Preen tells you what it would do. It changes nothing. Open the activity log to see the results. Each row says "Would do" and shows the tags, the scores and the reasons. A row also shows how sure Jev was, as a percent, such as "Category: Bills (82%)". That is the best category, even when Preen did not use it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/JR91387/Preen-AI-email-sorting/blob/main/docs/screenshots/preen-thunderbird-ai-email-sorting-preview-results-dark-jerry-reinitz-software-engineer.png?raw=true">
  <img alt="Preen for Thunderbird by Jerry Reinitz, Software Engineer and Developer: the activity log with preview rows showing tags, scores and reasons, AI email sorting with the Jev model" src="https://github.com/JR91387/Preen-AI-email-sorting/blob/main/docs/screenshots/preen-thunderbird-ai-email-sorting-preview-results-light-jerry-reinitz-software-engineer.png?raw=true">
</picture>

You can also select messages and use **Preview selected** in the toolbar pop-up.

**Want a bigger test?** Click **Try it on the last 7 days** in Getting started or in the pop-up. It uses the mailboxes you ticked in step 4. Preen first says how many messages it will send and what that may cost. Click **Preview** to go on, or **Not now**. It changes nothing.

### Review a preview and apply it

When a preview is done, its rows have a **Review this run** link in the activity log. The review lists each message with what Preen would do. Click **Apply** for a message you like. Click **Skip** for one you do not. Or click **Apply all**. Applying uses the answers Preen already has. It sends nothing new. You can undo what you applied.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/JR91387/Preen-AI-email-sorting/blob/main/docs/screenshots/preen-thunderbird-ai-email-sorting-popup-dark-jerry-reinitz-software-engineer.png?raw=true">
  <img alt="Preen for Thunderbird by Jerry Reinitz, Software Engineer and Developer: the toolbar pop-up with status, today's use and the Run now button, AI email sorting with the Jev model" src="https://github.com/JR91387/Preen-AI-email-sorting/blob/main/docs/screenshots/preen-thunderbird-ai-email-sorting-popup-light-jerry-reinitz-software-engineer.png?raw=true">
</picture>

### Step 4. Pick mailboxes for automatic sorting

Open **Automatic processing**. Tick the mailboxes you want Preen to watch. If you tick none, automatic sorting stays off. A summary at the top shows if it is Off, Paused or On, which mailboxes it watches, and the settings it uses. Settings that do nothing while it is off are dimmed. Right-click still works in any folder.

Right-click sorting works with or without this step. Use **Classify with Preen** to sort messages by hand. It changes your messages by adding tags, flags and unread marks, as your settings say.

You can undo what Preen did. Use **Undo** on a row in the activity log, or **Undo last run**. That button is in the toolbar pop-up and in Settings under Statistics.

If you change a Preen tag on a message yourself, Preen leaves that message alone from then on. Automatic runs and **Classify with Preen** skip it, and Preen tells you how many it skipped. Choose **Classify anyway** if you want Preen to look at them again. Preview still works on them.

## The path from trying to using

```mermaid
flowchart LR
  A["Preview<br/>nothing changes"] --> B["Results in the<br/>activity log"]
  B -->|"results look good"| C["Classify with Preen<br/>or automatic sorting"]
  C --> D["Tags are added"]
  D -->|"not happy?"| E["Undo"]
  B -->|"results look wrong"| F["Change settings<br/>and preview again"]
  F --> A
```

## What to do next

- Look at every setting in [Settings](Settings).
- Learn how tags work in [Tags and categories](Tags-and-Categories).
- Check [Costs and limits](Costs-and-Limits) so there are no surprises.
- Need a key? Read [Getting an API key](Getting-an-API-Key).
