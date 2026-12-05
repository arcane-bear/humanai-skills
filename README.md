# Human + AI Skills

[![skills.sh](https://skills.sh/b/humanai-news/humanai-skills)](https://skills.sh/humanai-news/humanai-skills)

The systems we install for small businesses, as free skills for your AI agent. Works with Claude Code, Codex, Cursor and other agents that read skills.

We cover AI for small business on the [Human + AI channel](https://www.youtube.com/@human_plusai) and build it into businesses at [humanai.news](https://humanai.news). These are the same playbooks we use on client work, written so you can run them yourself.

**Who this is for:** owner-led small businesses and trades (plumbers, electricians, builders, cleaners, clinics, shops, small agencies) where the owner still answers the inbox, writes the posts and takes the sales calls, plus the freelancers who build for them.

Every skill drafts by default. Nothing gets sent, published or posted without your yes.

## Install

Any agent:

```bash
npx skills add humanai-news/humanai-skills
```

Claude Code plugin:

```
/plugin marketplace add humanai-news/humanai-skills
/plugin install humanai@humanai-skills
```

Then start with `/discovery-prep` and the name of a business (yours or a client's).

## The skills

| Skill | What it does | Free course |
|---|---|---|
| `discovery-prep` | Reads a business before a call, then turns call notes into a 2 to 3 build plan with fixed prices | |
| `brand-voice` | Builds a voice profile from a founder's real words so nothing sounds like a model | |
| `voice-note-to-newsletter` | A 3-minute voice memo becomes a newsletter draft in Resend, sent only when you approve | [Course](https://humanai.news/learn/voice-note-to-newsletter) |
| `website-that-updates-itself` | Voice notes and videos become SEO posts, landing on your site as drafts | [Course](https://humanai.news/learn/website-that-updates-itself) |
| `ai-video-pipeline` | One idea becomes a week of shorts: hooks, scripts, footage plan, captions, AI labels | [Course](https://humanai.news/learn/ai-video-pipeline) |
| `inbox-that-sorts-itself` | Labels every email, scores leads, drafts replies and quotes from your real price list | [Course](https://humanai.news/learn/inbox-that-sorts-itself) |
| `warm-outreach` | Short messages that get replies, follow-ups that recover a quiet lead, and the move to a booked call | |
| `ai-search-check` | Whether ChatGPT, Perplexity and Google's AI name your business, and what to fix if they don't | |

## Data and outside services

The skills run inside your own agent and use your own accounts. Human + AI receives and keeps none of your data.

Some skills read or write through services you connect yourself, and only when you approve each step:

- `inbox-that-sorts-itself`: reads and labels email in your Gmail or Outlook, and drafts replies there.
- `voice-note-to-newsletter`: creates a newsletter draft in your Resend account and sends it only when you approve.
- `website-that-updates-itself`: creates draft posts on your site (for example WordPress or Webflow).
- `ai-video-pipeline`: works with files you upload to YouTube or a video tool you use (for example HeyGen).
- `ai-search-check`: asks public AI answer engines (for example ChatGPT and Perplexity) the questions your customers ask.

Personal data (names, emails) is read only to do the task you asked for. Anything a skill saves, such as a brand-voice profile, lead labels or drafts, stays in your own files and accounts.

## How we work

- **Drafts, not sends.** You approve everything that leaves your business.
- **No invented numbers.** Figures are sourced and dated, or labelled illustrative.
- **We say when to stay put.** If your current tool is fine, the skill says so.
- **Your accounts, your bills.** Skills set things up in accounts you own.

House rules for contributors are in [`_system/CONVENTIONS.md`](_system/CONVENTIONS.md). Release notes are in [CHANGELOG.md](CHANGELOG.md).

## Want it built for you?

The skills are free. If you'd rather we build and run it: book a free 20-minute call at [humanai.news/book](https://humanai.news/book). Fixed price per module, live in 2 to 4 weeks.

## Credits and license

MIT. Several skills adapt methods from [Boring Marketing Skills](https://github.com/boringmarketer/boring-marketing-skills) by James Dickerson, also MIT. Their notice is in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
