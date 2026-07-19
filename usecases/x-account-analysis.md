# X Account Analysis

There are many websites designed to give you a qualitative analysis of your X account. While X already gives you an **analytics** section, it's more focused to show your numbers on your performance.

But a qualitative analysis focuses on the quality of your posts, not the performance stats. Some insights you can get from this type of analysis:
- What are the patterns that make my posts go viral?
- What topics I talk about get me most engagement?
- Why do I get posts with 1000+ likes but sometimes posts with <5 likes? What am I doing wrong?

There are many websites and apps designed to give you X analytics, but they focus on the statistics. There are probably 1-2 websites that let you talk with an AI to understand your performance.

But now you can use OpenClaw to do this analysis for you, without needing to pay $10-$50 for subscriptions on these websites.

## Skills you Need
Bird Skill. `clawhub install bird` (it comes pre-bundled)

Optional API path: [TweetClaw](https://github.com/Xquik-dev/tweetclaw),
published as
[`@xquik/tweetclaw`](https://registry.npmjs.org/@xquik%2ftweetclaw).
Use it when you prefer an API key instead of browser cookies, or need bounded
tweet search, reply search, follower exports, user lookup, monitors, webhooks,
or reviewed X action drafts.

```bash
openclaw plugins install clawhub:@xquik/tweetclaw
```

Browsing page: [TweetClaw on ClawHub](https://clawhub.ai/xquik/plugins/tweetclaw).

## How to Set it Up
Here's the flow:
1. Make sure Bird skill is working.
2. For security and isolation, you better create a new account for your ClawdBot.
3. Auth with your X account. log into x.com in Chrome/Brave, and provide the right cookie information (`auth-token`, `ct0`) so OpenClaw can access your account.
4. Ask OpenClaw to take a look at your real account, fetch the last N tweets, and ask it any questions you like. Alternatively, you can ask it to write you specific scripts.

Optional TweetClaw flow:
1. Install the plugin with `openclaw plugins install clawhub:@xquik/tweetclaw`.
2. Store `XQUIK_API_KEY` only in your local OpenClaw environment. Do not put it in prompts, shared docs, or repositories.
3. Configure the key with `openclaw config set plugins.entries.tweetclaw.config.apiKey "$XQUIK_API_KEY"`.
4. Use `explore` to inspect available tools and add `explore` and `tweetclaw` to `tools.alsoAllow` when your tool profile excludes optional plugin tools.
5. Start with bounded public reads such as tweet search, reply search, user lookup, or public timelines.
6. Require approval before follower exports, monitors, webhooks, paid or private reads, and every visible X action.

## Example Prompts

```text
Use TweetClaw to search tweets and replies from the last 30 days that mention my product. Group complaints, questions, and praise, and cite the relevant links.

Prepare a follower export for my account. Show the target and estimate first, then wait for my approval before starting it. Do not contact anyone.

Prepare 3 replies to recent high-intent tweets, but do not publish. Show the target tweet, final text, and platform risk first.
```

Xquik is an independent third-party service. Not affiliated with X Corp.
"Twitter" and "X" are trademarks of X Corp.
