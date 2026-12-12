---
title: "What are we even building anymore?"
description: "Thoughts on personal AI assistants, invisible security, why complex UIs still matter, and the vague future of being a developer."
pubDate: "2026-12-12"
tags: ["AI & TECH", "DEVLOG"]
toc: "show"
titleHighlight: "building anymore"
hotTakes:
  - "I don't want to talk to ten different company agents. I want one personal assistant that knows my taste."
  - "Guardrails shouldn't be a pain in the ass—security should be invisible to normal users."
---

Someone asked me recently what the biggest challenge is in maintaining a long-term software project. Honestly? In the AI era, that doesn't even feel like the real question anymore. Sure, maintenance isn't dead—security patches and fixes still need to go out. But the bigger question is much simpler: what are we actually developing, and who are we developing it for?

Because the line between a product and an AI agent is getting blurry.

Right now, if I want breakfast, I open a food app, scroll through menus, pick something, and place an order. That works. But what I actually want is to just tell an agent, "order my usual breakfast by this time," and have it handle the rest. Less friction, less screen time. Same thing with shopping. If I already know the exact pair of noise-canceling headphones I want, I should be able to tell my agent to go buy it from Amazon. If I'm in an exploratory mood and just want to browse, sure, I'll surf the app. But when I know what I want, why am I clicking through ten screens?

## Why I don't want ten different agents

I know companies like Amazon are blocking third-party shopping agents right now because they want you inside their UI, scrolling past ads and upsells. And maybe in the short term they can force that.

But long term? I don't want to talk to ten different company agents. I don't want an Amazon agent and a Zomato agent and a banking agent. I want *one* personal assistant. A single point of contact that knows my taste, keeps my calendar, reminders, shopping lists, favorite movies, birthdays—all of it. That assistant can talk to whatever APIs, gateways, or other agents it needs behind the scenes. I don't care how it gets it done. I just give it a budget—spend up to this much for these kinds of requests, and if it goes over, come back and ask me to approve more.

## Verbal isn't always enough

Now, I'm not saying every UI disappears tomorrow. First of all, we're in a transition era—plenty of people still prefer traditional apps, so right now we need both.

More importantly, talking isn't always the best way to communicate. If I ask an agent to set the thermostat to 25°C, I don't just want a voice reply saying it's done—I want to *see* that setting change on a dial or card right in front of me. Where does that state and visual control come from? From the product itself, through a clean interface or API.

And for visually intensive products and scenarios, human-designed UI still matters a lot. Take Google Maps. It's a masterpiece—and navigation is a perfect example of why voice alone doesn't cut it. When you need to know which road or exit to take, just hearing directions can be ambiguous. Seeing it on a map makes it immediately clear. Every button placement, every color choice came out of real user research and watching how humans actually interact with screens. You can't validate that without real people using a real interface.

## Invisible security vs. five logins a day

Whenever this comes up, someone brings up the worst-case scenario: what if that single personal assistant gets compromised, or hallucinates with your wallet attached?

It's a fair question, and the damage radius *would* be big. That's why budgets and guardrails matter. But I don't think we should let a rare hypothetical block the massive daily convenience of it. And the guardrails shouldn't be a pain in the ass.

Think about a typical banking app—you step away or go idle for a couple of minutes, and it immediately locks you out, forcing you to log back in with a password and an OTP or authenticator code. Sure, it's secure, but it kills your flow. Compare that to Google. Their security is calibrated so it stays invisible to a normal user, while anyone trying to attack the system hits a brick wall head-on. That's what ambient guardrails look like.

And honestly, trust isn't some distant blocker anymore—it's already at the doorstep. Models used to guess and hallucinate when they were confused; now they ask back, and reliability is jumping fast. I can already trust an agent with my AWS credentials to clean up unused S3 buckets or optimize instances. That's only going to get more normal.

## Where does that leave developers?

If AI already writes software faster and cleaner than a senior engineer—to the point where even a senior engineer can't really keep up code-reviewing it—then what is a developer's job in five years?

We're still going to build the systems that let agents run autonomously, the self-refining loops, and the APIs that feed them. And because building the actual code is getting simpler, people can finally spend less time burning out on syntax and more time figuring out what value they're actually serving.

If that still sounds a little vague, I don't love it either—but that's just the reality right now. Nobody really knows exactly what the developer role looks like five years from now. Reflecting a vague situation vaguely is probably the most honest thing I can say about it.
