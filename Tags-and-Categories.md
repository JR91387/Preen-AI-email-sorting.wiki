![Tags and categories: What Preen's tags mean, how it picks them, and how to undo them.](images/header-tags-and-categories-preen-thunderbird-jerry-reinitz.jpg)

# Tags and categories

Preen adds tags to your mail in Thunderbird. Preen's tags start with `Preen/`. For example: **Preen/Needs reply**. The one other tag is **Preen: processed**. Preen adds no other tags.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/JR91387/Preen-AI-email-sorting/blob/main/docs/screenshots/preen-thunderbird-ai-email-sorting-inbox-tagged-dark-jerry-reinitz-software-engineer.png?raw=true">
  <img alt="Preen for Thunderbird by Jerry Reinitz, Software Engineer and Developer: the Thunderbird inbox with Preen tags on messages, AI email sorting with the Jev model" src="https://github.com/JR91387/Preen-AI-email-sorting/blob/main/docs/screenshots/preen-thunderbird-ai-email-sorting-inbox-tagged-light-jerry-reinitz-software-engineer.png?raw=true">
</picture>

## The built-in tags

| Tag | What it means | Settings |
|---|---|---|
| Real person | One person wrote to other people. Not a newsletter, a notification or a mail merge. | [People, replies & to-dos](Settings#7-people-replies--to-dos) |
| Needs reply | Someone is waiting for your reply. | same |
| Junk | Spam, scams or phishing. Preen also sets Thunderbird's own Junk mark. | [Junk & sensitive info](Settings#8-junk--sensitive-info) |
| Preen: processed | Preen has handled the message. Other computers skip it. | [Privacy & data](Settings#10-privacy--data) |

Three things Preen checks do not become tags:

- **To-do.** If a message asks you to do something other than reply, Preen notes it in the activity log. It flags the message if you turned on **Also flag them**.
- **Review.** If Preen is not sure which category fits, the message gets no category. The activity page shows it as Review.
- **Sensitive.** If a message shows a number such as a payment card, bank account, US Social Security, passport or driver's licence number, or a date of birth, Preen notes it in the activity log.

Preen only tags a "yes". There is no "not a real person" tag.

**If you change a Preen tag yourself**, Preen leaves that message alone from then on. Automatic runs and **Classify with Preen** skip it, and the activity log says "You corrected this message". Choose **Classify anyway** in the activity log or the toolbar pop-up if you want Preen to look again. **Preview** still works on it. Your corrections stay on your computer.

Junk mail gets no Needs reply tag and is never flagged as a to-do.

## Categories

A category is a tag you can shape. Categories pick one label for each message. The questions about real person, needs reply and junk add yes/no tags on top of it. Preen starts with 4. Jev picks the one whose description fits best. Each category has:

- A **name**. It is also the tag, such as **Preen/Bills**.
- An **Is** line. This says what belongs here.
- An optional **Is not** line. This says what looks alike but belongs somewhere else.
- A **certainty required**.
- Optional actions: **Flag**, **Mark as unread** and **Never a To-do**.

The descriptions matter more than the names. Write them like you would explain the category to a helper.

### The 4 built-in categories

| Category | Is | Is not |
|---|---|---|
| Personal | Personal mail from friends or family: plans, news, favours and shared costs | Events from organisations, bills from companies, or mail sent to many people |
| Work | Mail with colleagues, clients or partners about your work: projects, meetings, documents and decisions | Newsletters, or automated notifications from work apps and tools |
| Bills | Bills, account statements and payment-due notices | Receipts for purchases already made, or splitting costs with friends |
| Codes | Temporary one-time, verification or two-factor codes and sign-in links | Alerts about account activity |

"Never a To-do" is on for Codes.

You can add your own categories. See [Settings](Settings#9-categories).

### Turning categories off

The **Categories** section has an on/off switch in its header. When it is off:

- Preen asks Jev no category question and gives no category label. Each request is smaller.
- The yes/no checks you turned on, meaning real person, needs reply, to-do and junk, still run. Real person, Needs reply and Junk add their tags. A to-do is noted in the activity log.
- Your category list is kept. Turn the switch back on and it is as you left it.
- **Save** needs at least one yes/no question turned on.

This lets you use Preen only to catch junk or spam: turn Categories off and turn **Junk** on. See [Settings](Settings#9-categories).

### Rules for category names

- Up to 40 characters. A counter beside the box shows how many you have used.
- No `/` and no `"`.
- At least one letter or digit.
- Not one of these reserved names: other, person, real person, service, needs reply, to-do, to do, todo, review, processed, sensitive, junk.
- No two categories with the same name, or names that are too alike.
- You can have up to 20 categories, and at least one.

## How certainty turns a score into a result

Jev does not decide. Jev gives a score from 0 to 1 for each question. Preen then compares each score with your **certainty required**. This step is plain code on your computer. The same scores always give the same result.

```mermaid
flowchart TD
  S["Jev gives a score from 0 to 1"] --> Q{"Is the score at or above<br/>the certainty you set?"}
  Q -->|"yes"| T["Add the tag"]
  Q -->|"no"| N["No tag"]
  S --> C{"Category: is the score at or above<br/>that category's certainty?"}
  C -->|"yes"| CT["Add the category tag"]
  C -->|"no"| R["No category (shown as Review)"]
```

Some examples:

- Real person is set to 0.7. Jev scores a message 0.82. The message gets **Preen/Real person**.
- Real person is set to 0.7. Jev scores a message 0.55. No tag.
- A category is set to 0.75. Jev's best category scores 0.6. The message gets no category tag. The activity page shows it as Review.

The activity log shows the scores and the reasons. Each row shows how sure Jev was as a percent, such as "Category: Bills, 82%", and the main reason. A score within 0.15 of your line is marked "unsure".

A row from a preview or dry run says "Would do". Use **Review this run** to apply the ones you like.

When Preen is unsure, it does less, never more.

### Two more rules

- **Sender rules win.** If you set "Always a real person" for a sender, that sender gets the tag. See [Settings](Settings#7-people-replies--to-dos).
- **Preen only uses tags it knows.** If Jev answers with a category you do not have, Preen does not act on it. The message gets no category and shows as Review.

### Reasons you might see in the activity log

| Reason | What it means |
|---|---|
| Unsure of category, such as Bills at 0.6 | The best category scored under its certainty. The message gets no category shown as Review. |
| No category fits | Jev said none of your categories fit. |
| No category answer | Jev gave no category. The message gets no category shown as Review. |
| Unexpected category from the model | Jev named a category you do not have. The message gets no category shown as Review. |
| Unsure if a real person, such as 0.68 | The score was close to your line. |
| Answer for Needs reply not understood | Preen could not read Jev's answer to that question. |
| No To-do for Codes | The To-do score passed, but your setting for that category is Never a To-do. |

## Undo

Preen only reverses what it changed. Your own tags stay. A flag or unread mark is put back only if it is still the way Preen left it. Use **Undo** on a row in the activity log, or **Undo last run** in the toolbar pop-up or under Statistics in Settings. Applying a preview with **Review this run** makes normal changes, so Undo works on them too.
