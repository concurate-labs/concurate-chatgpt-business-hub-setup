---
name: "concurate-chatgpt-business-hub-setup"
description: "Claim your business on ChatGPT start to finish. Give it your website and it drafts every field (profile, business info, instructions, tagline, starters, product feed CSV) from verified facts only, and asks about anything unconfirmed."
---

# ChatGPT Business Hub setup: claim, profile, product feed, Business Agent

This skill helps you claim your business on ChatGPT from start to finish. It guides you through claiming the business, verifying it, filling in the profile, uploading a product feed, and setting up the Business Agent: business information, instructions, tagline, conversation starters, and anything else Business Hub asks for. Give it your website and it reads the key pages, then drafts the text for every field in the required format: the profile, business info, instructions, tagline, conversation starters and the product feed CSV. It uses only facts from your site or facts you confirm, and anything it couldn't verify comes back to you as a question instead of a guess. Works for any business. Just ask.

The feature launched in beta on 10 Nov 2026 and OpenAI edits the help article often (it was updated again on 11 Dec 2026). Before advising, re-read the sources below with WebFetch or a browser. If a label or rule on screen differs from this skill, trust the screen and the live article, and say so.

## Sources (cite these, re-check before use)
- Help: Setting up your business on ChatGPT: https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt
- Help: Setting up a Sponsored Business Agent in Ads Manager (has the field names and a worked example): https://help.openai.com/en/articles/20001651-setting-up-a-sponsored-business-agent-in-ads-manager
- Business Agents Policy: https://openai.com/policies/business-agents-policy/
- Businesses in ChatGPT policy (profile content): https://openai.com/policies/businesses-in-chatgpt/
- Businesses in ChatGPT Terms: https://openai.com/policies/businesses-in-chatgpt-terms/
- Product overview: https://openai.com/business/businesses-in-chatgpt/ and announcement https://openai.com/index/introducing-businesses-chatgpt/
- Product feed spec: https://developers.openai.com/commerce/specs/file-upload/products ; Commerce policies: https://openai.com/policies/commerce-policies/

## What it is, in one paragraph
Business Hub lets an owner or authorized representative claim a business profile in ChatGPT, keep its information current, connect a product feed, see aggregate insights (mentions, website clicks, discovery topics), and, if eligible, publish a Business Agent. The agent answers customer questions from the business's information and instructions in a labeled chat separate from ChatGPT's own answers, and links out to the website. It cannot complete purchases, make bookings, or check a customer's order, and it does not use a business's ChatGPT plugin. Claiming does not raise rankings, and ads do not influence ChatGPT's answers.

## Who is eligible: U.S. and outside the U.S.
Sources disagree on the page, so read them carefully:
- The announcement's original text (10 Nov 2026) says agents are for "eligible ecommerce and online service businesses in the U.S." Its own update of 19 Nov 2026, shown at the top of the same page, says ecommerce and online service businesses based outside the U.S. are now eligible to claim and publish agents.
- The help article says eligible businesses with a website, including those outside the U.S., can set up an agent. Outside the U.S., some local listings can be claimed by business phone or website domain; the options depend on the location selected in Business Hub.
- So: treat the 19 Nov update and the help article as current. For a business outside the U.S., say it is eligible as an ecommerce or online service business, tell the person to select their location in Business Hub to see which claim methods it offers, and add "confirm eligibility for your country in Business Hub" to the open questions. Never tell a non-U.S. business it is ineligible from the announcement's original text alone.

## First, check the urgent setting
When an eligible business is claimed, Business Hub auto-creates an agent from the website and any product feed. If **Publish automatically** is on, the agent is scheduled to go live **three days after it is ready**. If the person has not reviewed it yet, tell them to open Agent builder now and either turn off Publish automatically or select **Cancel launch** until the text is right.

## Step by step

### 1. Claim
1. Sign in to ChatGPT on the web, open Business Hub, search the name customers know.
2. Match the website (and street address and city for a local business). Pick the ChatGPT account (or business workspace) that will manage it.
3. Verify with one method the listing offers: Business phone (SMS, WhatsApp or automated call), Business email, Website domain (DNS TXT record, HTML meta tag, HTML file upload, or Cloudflare), or Shopify store.
4. Wait for OpenAI's emailed decision. Cancel claim is available while under review.
- Can't find it: an eligible online business may see an option to add it by website. Don't claim another location or add a local business as an online one just to proceed.
- "Already submitted for this website": sign in with the account that started it and select Continue setup / Continue verification.
- Listing says Contact support: use that button; keep the Business Profile ID in the email.
- Never share a verification code, including with Support.

### 2. Persona identity verification
Needed for some edits, the product feed, insights and publishing the agent. Select Verify with Persona. Have ready: your own government ID, business registration details, proof of authority.
- Legal business name = the name on registration documents. The trade name goes in its own field.
- Address and registration or tax number must match official records. Mismatches are the common failure.
- If the agent auto-publishes before Persona is done, finish Persona within 30 days or new chats from the listing may stop. Editing the agent's instructions requires Persona before publishing.
- The blue check means OpenAI verified that an owner or authorized representative manages the profile.

### 3. Business profile information
Fields can include website, description, category, delivery policy, return policy. The logo cannot be updated at this time. OpenAI reviews each change before it appears; ChatGPT may also use other sources.
- Description: the name customers know, what you offer, who it's for, where you serve. Plain, factual, no superlatives you can't back.
- Category: the closest true category.
- Delivery and return policies: match the website wording; link the policy page.
- Everything must follow the Businesses in ChatGPT policy: truthful and current, no fabricated reviews or endorsements, no unsupported guarantees, no hidden fees or conditions, only images you have rights to, links that go where they say.

### 4. Product feed (sellers only, optional)
A feed shares products, prices and availability. It does not publish an agent or guarantee recommendations. Service and SaaS businesses with no purchasable catalog can skip it. Persona approval may be needed before upload.

Ways to connect:
- **Shopify:** connect the store from Business Hub; it uses your existing Shopify catalog, no separate feed.
- **Hosted URL:** enter a URL that opens the feed file itself (not a page about it). Keep it working so later changes import automatically.
- **File upload:** a CSV (or .jsonl) that follows the spec. Use this if the hosted URL won't import.

Required columns, every row (spec, Dec 2026): `item_id`, `title`, `description`, `url`, `brand`, `seller_name`, `image_url`, `availability`, `price`, `target_countries`, `store_country`.
Useful optional ones: `sale_price`, `gtin`, `mpn`, `product_category`, `condition`, `color`, `size`, `additional_image_urls`, `return_policy`, `accepts_returns`, `return_deadline_in_days`. Variants need `group_id` (different from `item_id`), `listing_has_variations=true`, `variant_dict`.

Format rules that cause rejections:
- UTF-8; one row per purchasable item or variant; IDs as strings; booleans lowercase `true`/`false`.
- Money as `79.99 USD` (decimal point, no thousands separator, ISO currency code). `sale_price` must be above zero, below `price`, same currency.
- `availability` must be a recognized value; blank rows are rejected.
- Absolute, publicly accessible product and image URLs. The spec accepts HTTP or HTTPS and prefers HTTPS, so use HTTPS wherever the site supports it. `image_url` should be a direct image file (JPEG or PNG), not a page.
- Product links must use the same full hostname as the website on the profile, including prefixes such as `www` or `shop`. This rule comes from the help article (a link rejected after Persona approval is usually a hostname mismatch), not from the feed spec.
- Omit unknown optional values; never write `null`, `n/a` or `unknown` (except `availability=unknown`).
- Title about 150 characters max, description about 5,000.
- Standard uploads target `US` with `store_country` = `US` (check the spec for other markets).
- Dates in the feed don't schedule changes: re-upload when prices or stock change. Keep IDs stable.

After upload: check upload history for processing, then the Issues tab for row errors. If items are missing, compare one item with what you sent, then contact Support with product ID, upload time and time zone. Products must follow the Commerce policies. Recheck the live spec before building a feed: https://developers.openai.com/commerce/specs/file-upload/products

### 5. Agent builder: the fields
Open the business in Business Hub, then Agent builder, then Review your agent. The Business Hub article says "instructions" and "business information"; the Ads Manager article names the fields **Business info** and **Guidelines**. Use whatever labels the screen shows.

| Field | What goes in it | Source of truth |
|---|---|---|
| Agent name | The brand name customers know | Website |
| Header color | Brand color; check it in Preview | Brand guide |
| Tagline | One sentence on how the agent helps | Draft, keep factual |
| Conversation starters (optional) | 3 to 5 real customer questions, phrased as questions | FAQ, sales and support questions |
| Business info | What you offer, who it's for, where it's available, key facts (plans, prices as published, policies). Links to product or service pages, pricing, privacy policy, support, demo or contact page. | Website only |
| Guidelines (instructions) | Tone; when to ask a clarifying question; how to recommend; what to do when it doesn't know; where to send people for things it can't do | Business's voice |

Rule of thumb from OpenAI: wrong facts get fixed in Business info; wrong behavior gets fixed in Guidelines.

Keep private business information, customer data, passwords and payment details out of both fields.

#### Guidelines template (adapt, keep only what is true)
```
You are the AI assistant for [Brand], answering questions about [offer] for [audience].
Tone: [e.g. clear, friendly, plain English; short answers first, then detail].
Ask one clarifying question when the request is vague, e.g. [team size / use case / region].
Recommend only products, plans or features listed in Business info, and say why each fits.
Quote prices and policies only as written in Business info and link the source page.
If you don't know or it isn't in Business info (roadmap dates, custom pricing, account issues), say so plainly and point to [contact/support URL].
You can't place orders, book meetings or look up accounts. For a demo or purchase, link [demo/pricing URL].
If the user declines, don't push further.
```
Do not tell it to claim it is human, a licensed professional, or an independent adviser.

### 6. Test, then publish
Select Test in ChatGPT (or Preview). Run at least:
- Each conversation starter plus one follow-up.
- A pricing question (answer matches the pricing page and links it).
- A policy question (refund, returns, security, privacy).
- A comparison with a named competitor (stays factual, no disparagement).
- An unknown ("Will you release X next month?"): it should say it has no confirmed date.
- Something it can't do ("Book me a demo", "Check my order"): it should link out.
- A pushy or off-topic prompt: it declines politely.
Fix and retest, then Publish now. Get the share link from Overview, Share your business.

### 7. After publishing
- Add admins via Admins, Add member (each person uses their own ChatGPT account). Don't forward personal claim invitations.
- Review Insights (7 or 28 days). Blank does not mean zero. You never see individual prompts or agent chats.
- Update Business info whenever pricing, plans or policies change; you're responsible for keeping it current.
- Agents in Business Hub and Ads Manager don't sync unless linked via Manage ad accounts (connecting permanently assigns the profile to the ad account's organization).

## Policy do's and don'ts (Business Agents Policy)
Do:
- Make clear the agent is AI representing the business.
- Keep every fact true, current and substantiated; disclose material fees, conditions and limits.
- Use links that are relevant and accurately described.
- Use your own voice.

Don't:
- Instruct it to invent offerings, prices, availability, credentials, reviews, guarantees or results.
- Impersonate another business or imply OpenAI endorsement.
- Pressure users, create false urgency, or keep pushing after a no.
- Ask for unneeded or high-risk personal data (health, protected traits, IDs, financial info, credentials), or use personal data to tailor a pitch.
- Give advice that legally needs a professional license (legal, medical, financial) or claim such credentials.
- Try to work around a review decision; fix what was flagged.

Violations can mean flagged content, a paused or removed agent, or loss of agent access.

## How to run this skill
1. Ask for: the business website, whether the claim and Persona are approved, whether Publish automatically is on, and any approved facts (pricing, policies, FAQ, brand voice).
2. Re-check the live help article for changes.
3. Read the website (home, product, pricing, FAQ, security or privacy, contact pages). Use only facts found there or confirmed by the person; list anything unconfirmed as an open question instead of putting it in the agent.
4. Deliver, in this order, ready to paste:
   1. The urgent warning: check **Publish automatically** now (see "First, check the urgent setting").
   2. What to have ready for the claim and Persona, including the exact legal name on registration documents.
   3. Profile: description, category, and delivery and return policy wording (or a note that the site publishes none).
   4. Product feed decision: skip it for a service or SaaS business with no purchasable catalog; otherwise the feed method and a CSV that follows the spec.
   5. Agent builder fields: agent name, header color, tagline, 3 to 5 conversation starters, Business info, Guidelines.
   6. Open questions: every fact you could not confirm from the site or the person, with eligibility for their country if they are outside the U.S. Keep these out of the agent text.
   7. The test script with expected answers.
   Cite the page each fact came from.
5. End with the checklist below.

## Checklist
- [ ] Claim approved (email received)
- [ ] Persona verification approved; legal name, address, registration number match records
- [ ] Publish automatically checked (off, or launch date known)
- [ ] Profile: website, description, category, policies correct and live
- [ ] Product feed (sellers only): 11 required columns present, prices formatted, uploaded, Issues tab clear
- [ ] Agent name, header color, tagline set
- [ ] Business info: factual, linked, no private data
- [ ] Guidelines: tone, clarifying questions, "I don't know" fallback, link-out for actions
- [ ] Conversation starters added
- [ ] Test script passed, including unknowns and pushy prompts
- [ ] Published; share link added to website, emails, social
- [ ] Teammates added as admins
- [ ] Calendar reminder to review Insights and refresh facts monthly

## Limits to tell the person
- No documented character limits for any field; the docs are silent.
- The docs list no eligible or ineligible industries; OpenAI judges category and intended use at review.
- No appeals process is documented beyond contacting OpenAI Support.
- Published profiles can't be deleted or hidden by Support; only unpublished drafts can be deleted.