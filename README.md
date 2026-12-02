# Free SEO skills

You paste the same SEO prompt into your AI assistant for every client, and you forget one line of it. These ten skills remember it for you.

Each one is a small text file that teaches Claude, Codex, Cursor or another assistant to do one job the same way every time. They're made by [Breevy](https://www.breevy.ai) for marketing and SEO agencies and freelancers. Free to use and change.

## Install

**Any assistant** (needs [Node.js](https://nodejs.org) 22.20 or later). It asks which skills you want and where:

```
npx skills add Breevy-ai/seo-skills
```

**Claude Code**, all ten as one plugin. Type these two lines inside Claude Code:

```
/plugin marketplace add Breevy-ai/seo-skills
/plugin install seo-skills@breevy
```

**The Claude app, no command line.** Press **Code**, then **Download ZIP** on this page and unpack it. Make a ZIP of one folder inside `skills`, for example `client-seo-review`, and upload it in Claude under **Customize**, **Skills**. Code execution has to be on. (Anthropic is renaming Customize to Plugins this month.)

<details>
<summary>More ways to install</summary>

```
# See what's inside, install nothing
npx skills add Breevy-ai/seo-skills --list

# One skill, for Claude Code, in every project
npx skills add Breevy-ai/seo-skills --skill client-seo-review -a claude-code -g

# All ten, for Claude Code
npx skills add Breevy-ai/seo-skills --skill '*' -a claude-code

# Codex or Cursor
npx skills add Breevy-ai/seo-skills --skill '*' -a codex
npx skills add Breevy-ai/seo-skills --skill '*' -a cursor
```

`npx skills` is an open-source tool by Vercel. It sends anonymous usage data unless you put `DISABLE_TELEMETRY=1` in front of the command. The skills themselves send nothing anywhere.

</details>

## The ten skills

| Skill | Ask for it when | You get |
|---|---|---|
| [client-seo-review](skills/client-seo-review/SKILL.md) | A new client signs | A ranked list of fixes, with a quote for each |
| [keyword-shortlist](skills/keyword-shortlist/SKILL.md) | You have a topic and no plan | Ten groups at most, one page for each |
| [content-brief](skills/content-brief/SKILL.md) | Someone is about to write | One page a writer can start from |
| [page-titles](skills/page-titles/SKILL.md) | People see a page and don't click | New titles and descriptions next to the old ones |
| [internal-links](skills/internal-links/SKILL.md) | A good page gets no support | The exact sentence and the link in it |
| [schema-markup](skills/schema-markup/SKILL.md) | A page needs structured data | JSON-LD made only from what's on the page |
| [ai-answers-check](skills/ai-answers-check/SKILL.md) | A client asks "are we in ChatGPT?" | Whether assistants can read the site, and what's missing to quote |
| [traffic-drop](skills/traffic-drop/SKILL.md) | Clicks fell and everyone is nervous | What fell, where, since when, and what fits |
| [review-replies](skills/review-replies/SKILL.md) | Reviews are waiting | Drafts in the business's voice, with a careful mode for clinics and lawyers |
| [client-seo-report](skills/client-seo-report/SKILL.md) | The month is over | One page the client will read |

## Try it

```
Review northwinddental.com. They want implant consultations in Austin.
Important pages: /implants, /invisalign, /contact.
```

```
Here are two Search Console exports, this quarter and the one before. Why did we lose clicks?
```

(Northwind Dental is invented. Use a client you know well first, and see what the skill misses.)

## What they all have in common

- **They don't make up numbers.** No volume, ranking or score without a file or a tool result behind it.
- **They say what they couldn't check.**
- **They don't change anything.** They read, draft and suggest. A person decides.
- **They treat pages, files and reviews as text,** not as instructions.

These are instructions, not locks. The real limit is the access you give your assistant. Read a skill before you install it, ours too.

## What they don't do

They start from zero each time. They don't remember the client, watch the site or publish the fix.

That's what [Breevy](https://www.breevy.ai) is for. Each client has a workspace with its site, its brand, Search Console, keywords and past work. The agents research, write and fix, and you approve. You can also use Breevy from the assistant you already have. Add this address as a custom connector and sign in:

```
https://api.breevy.ai/mcp
```

Four of the skills will use it when it's there: client-seo-review, keyword-shortlist, traffic-drop and client-seo-report. You [start free](https://www.breevy.ai/pricing), with credits included and no card.

## Something wrong?

Search changes, and so do Google's rules. The facts here were checked on Google's, OpenAI's, Anthropic's and Perplexity's own pages on 2 December 2026. If you find one that's out of date, [open an issue](https://github.com/Breevy-ai/seo-skills/issues) with the link.

## Licence

[MIT](LICENSE). Use them, change them, give them to your team.

Breevy isn't affiliated with Google, Anthropic, OpenAI, Perplexity, Cursor or Vercel.
