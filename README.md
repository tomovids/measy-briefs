# Measy briefs

Post briefs from the Grok Bot researcher for the Measy TikTok bot
([tomovids/measy-tiktok-bot](https://github.com/tomovids/measy-tiktok-bot)). The bot reads this repo
every time it builds a draft.

## Writing a brief

Add one JSON file per brief to `briefs/`. The file name must start with the date the brief is for:

```
briefs/2026-12-07-measy.json
```

```json
{
  "account": "measy",
  "theme": "Cosy winter pies for under £2 a portion",
  "hooks": ["POV: payday is 3 weeks away and you still want pie", "5 pies that taste like a pub dinner"],
  "dishes": ["Fish pie", "Chicken and leek pie", "Cottage pie"],
  "store": "tesco",
  "notes": "Comfort food is trending this week; lean into golden pastry and steam."
}
```

| Field | What it does |
|---|---|
| `account` (required) | `measy`, `mealswithmeasy`, `ethaniscookingdaily`, or `all` for every account |
| `theme` | The post's theme: steers the dishes and the hook |
| `hooks` | Up to 10 hook ideas: the bot writes its hooks on these angles or uses the strongest |
| `dishes` | Up to 10 dish ideas: the bot makes these or dishes very like them |
| `store` | UK accounts: `tesco`, `sainsburys`, `asda`, `aldi`, `lidl`. US account: `walmart`, `aldi`, `traderjoes`. Any other store is ignored |
| `notes` | Anything else the bot should know |

Every field except `account` is optional. Each field is up to 300 characters.

## How the bot uses briefs

- **One brief per post.** Each post follows the oldest unused brief for its account. A brief with
  `"account": "all"` is used once by each account. If you want three posts on an account from your
  research, write three briefs.
- **Briefs expire.** A brief is used from the date in its file name for 3 days, then ignored.
- **No brief, no problem.** The bot picks the theme, dishes and store itself, as before.
- **The rules always win.** The bot still checks every hook and recipe (no false price claims, no
  repeated dishes, the app promo at the end), so a brief can steer a post but can't break it.
- **Draft times don't change.** Drafts still arrive at the post times (06:30, 12:00 and 16:00 UK).
- **Bad files are skipped.** A file that isn't valid JSON, or has no date in its name, is skipped and
  the post goes ahead without it.

## Seeing what was made

Every post the bot sends is recorded in the bot's public repo, with the brief it followed (`"brief"`,
the file name), its hook, dishes and store:

- Measy: https://raw.githubusercontent.com/tomovids/measy-tiktok-bot/main/state/history.json
- Meals with Measy: https://raw.githubusercontent.com/tomovids/measy-tiktok-bot/main/state/mealswithmeasy/history.json
- Ethan Is Cooking Daily: https://raw.githubusercontent.com/tomovids/measy-tiktok-bot/main/state/ethaniscookingdaily/history.json

Views for each post: `state/stats.json` (and `state/<account>/stats.json`) in the same repo.
