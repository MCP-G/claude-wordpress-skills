# WordPress skills for Claude

**Two skills for when a WordPress site is broken, or nobody can find it.** They work with WooCommerce too, and they're written for live shops, where the wrong fix costs orders.

| Skill | Say something like | What you get |
|---|---|---|
| [`wp-health-check`](plugins/wordpress-skills/skills/wp-health-check/SKILL.md) | *"My site's showing a critical error"* | The cause, with the log line or test that shows it, a fix you can undo, and proof that it worked |
| [`wp-seo-audit`](plugins/wordpress-skills/skills/wp-seo-audit/SKILL.md) | *"Why isn't my shop showing up in Google?"* | A short, ranked list of fixes, each with evidence you can check yourself |

## Install

**Claude Code**

```
/plugin marketplace add MCP-G/claude-wordpress-skills
/plugin install wordpress-skills@claude-wordpress-skills
```

**Anywhere else that takes skills:** each skill is a single `SKILL.md`. Copy its folder from [`plugins/wordpress-skills/skills`](plugins/wordpress-skills/skills).

Then describe the problem. Claude picks the skill.

## What makes them different

The usual advice for a WordPress 500 error is to turn off every plugin and see what happens. On a live shop, that switches off your payment gateway as well. These skills set some ground rules first.

**The health check**
- Reads the error before guessing. WordPress often emails the admin the name of the plugin at fault, and most people never look.
- Prefers Troubleshooting Mode, which turns plugins off for you while your customers carry on shopping.
- Says what each change does and how to undo it, then waits for a yes.
- Knows when to stop: if it looks like a hack or a server fault, it tells you who to call and what to say.

**The SEO audit**
- Gives no finding without evidence.
- Doesn't make up search volumes, difficulty scores or rankings. If it wasn't measured, it says "not measured".
- Starts with whether Google can index the site at all, because perfect titles on a hidden site achieve nothing.
- Tells you what's fine too, so nobody "fixes" it.

**Both** refuse passwords. You sign in, and Claude never needs to see them.

## What they need

The health check works from what you paste in, and does more if Claude can load web pages. The SEO audit needs web access, and gets much better with a Search Console export. To make changes in your admin area, Claude also needs a browser tool, such as Claude in Chrome, with you signed in.

## Limits

- These are instructions, not software. Claude follows them well but not perfectly, so read each step before you say yes.
- They don't replace backups. The health check asks for one before it changes anything.
- WordPress and its plugins change. The version advice and menu names were checked against official documentation in December 2026.
- There are [example scenarios](evals) with the behaviour to expect. They're for checking by hand and haven't been scored.

## Contributing

Found bad advice? Please open an issue with a link to the documentation that shows it. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE). WordPress, WooCommerce, Yoast, Rank Math and Google are trade marks of their owners. This project isn't affiliated with or endorsed by any of them, or by Anthropic.
