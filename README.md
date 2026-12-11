# ChatGPT Business Hub Setup: a Claude Skill

Claim your business on ChatGPT, start to finish, with Claude doing the writing.

Give Claude your website. This skill walks you through every step of OpenAI's **Business Hub** (beta, launched 10 Nov 2026) and drafts the text for every field, ready to paste:

- Business profile description, category, delivery and return policies
- Business Agent: **Business info**, **Guidelines** (instructions), tagline and 3 to 5 conversation starters
- Product feed CSV, with the 11 required columns and the format rules that cause rejections
- A test script with expected answers, and a launch checklist

It uses only facts from your website or facts you confirm. Anything it can't verify comes back to you as a question, not a guess.

Built by **Priti** at [Concurate](https://concurate.com).

---

## Download

**[Download the skill (.zip)](download/concurate-chatgpt-business-hub-setup.zip)**: on the file page, select the download button (the arrow icon at the top right of the file view).

Or see the skill itself: [`concurate-chatgpt-business-hub-setup/SKILL.md`](concurate-chatgpt-business-hub-setup/SKILL.md)

---

## Install

### Claude.ai or the Claude desktop app

1. Download the `.zip` above. Don't unzip it.
2. In Claude, open **Settings**, then **Capabilities**, and make sure **Skills** (and code execution) are turned on.
3. Under **Skills**, select **Upload skill** and choose the `.zip`.
4. Start a new chat and type: *"Help me set up my business on ChatGPT Business Hub. My website is https://..."*

Labels in Claude's settings change from time to time. If you don't see them, look for **Skills** in Settings or Customize.

### Claude Code

One command, if you have Node.js:

```
npx skills add concurate-labs/concurate-chatgpt-business-hub-setup
```

Or by hand: unzip the download and copy the `concurate-chatgpt-business-hub-setup` folder into:

- Mac or Linux: `~/.claude/skills/`
- Windows: `C:\Users\<you>\.claude\skills\`

Restart Claude Code. The skill loads by itself when you ask about ChatGPT Business Hub.

---

## How to use it

Start with:

> Set up my business on ChatGPT Business Hub. Website: https://yourcompany.com

Claude will:

1. Ask whether your claim and Persona verification are approved, and whether **Publish automatically** is on. Check that one first: an auto-created agent goes live three days after it's ready.
2. Re-check OpenAI's live help article, because it changes often.
3. Read your website (home, product, pricing, FAQ, privacy, contact pages).
4. Hand back every field, ready to paste, plus a list of open questions for anything it couldn't confirm.
5. End with a test script and a launch checklist.

Works for any business: SaaS, services, local businesses and online stores.

---

## What's covered

| Step | What the skill helps with |
|---|---|
| 1. Claim | Finding the listing, the verification methods, common errors |
| 2. Persona verification | Which documents to prepare, and the name, address and registration mismatches that cause failures |
| 3. Business profile | Description, category and policy wording that follows OpenAI's content policy |
| 4. Product feed | Shopify, hosted URL or CSV upload; required columns; price and URL format rules |
| 5. Agent builder | Agent name, header color, tagline, starters, Business info, Guidelines template |
| 6. Test and publish | A 7-part test script (pricing, policy, competitor, unknowns, actions it can't take, pushy prompts) |
| 7. After publishing | Admins, Insights, keeping facts current, Ads Manager linking |

It also has OpenAI's Business Agents Policy do's and don'ts, and links to every official source.

---

## Good to know

- Business Hub is in beta, and OpenAI updates the help articles often. The skill tells Claude to re-read the live sources first, and to trust what's on your screen over the skill if they differ.
- The skill never asks for passwords, verification codes or payment details. Never share a verification code with anyone, including Support.
- Claude writes the text. You review it and paste it into Business Hub yourself.

### Official sources

- [Setting up your business on ChatGPT](https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt)
- [Setting up a Sponsored Business Agent in Ads Manager](https://help.openai.com/en/articles/20001651-setting-up-a-sponsored-business-agent-in-ads-manager)
- [Business Agents Policy](https://openai.com/policies/business-agents-policy/)
- [Businesses in ChatGPT policy](https://openai.com/policies/businesses-in-chatgpt/)
- [Product feed spec](https://developers.openai.com/commerce/specs/file-upload/products)

---

## License

MIT. Free to use, change and share. See [LICENSE](LICENSE).

This is an independent community skill. It isn't made or endorsed by OpenAI or Anthropic.
