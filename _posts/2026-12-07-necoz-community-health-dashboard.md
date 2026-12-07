---
layout: post
title: "A Health Dashboard for a Small Open-Source Community: Building Necoz on OSSvitals"
date: 2026-12-07 10:00:00 +0500
categories: [open-source, ossvitals]
tags: [ossvitals, necoz, github-actions, typescript, community, dashboard, cloudflare]
description: "OSSvitals was built for 170 Open edX repositories. Its first community beyond Open edX has four. What changed when the question moved from 'which repos are at risk?' to 'how is our community doing?'"
image:
  path: /assets/img/posts/necoz-share.png
  alt: The Necoz link-preview card from necoz.ossvitals.org
---

OSSvitals started as a health dashboard for the Open edX organization: around 170 repositories, a Maintenance Working Group, and a daily question of which repositories are falling behind. This month it added its first open-source community beyond Open edX, [Necoz](https://github.com/necoz-oss), and the dashboard is now public at **[necoz.ossvitals.org](https://necoz.ossvitals.org)**.

Necoz is a small open-source collective run by [nyaomaru](https://dev.to/nyaomaru), with its community on [DEV](https://dev.to/necoz). It builds developer tools: [is-kit](https://github.com/necoz-oss/is-kit) (composable TypeScript type guards), [changelog-bot](https://github.com/necoz-oss/changelog-bot), [type-tune](https://github.com/necoz-oss/type-tune) and [safe-paste](https://github.com/necoz-oss/safe-paste). Four active repositories, one maintainer carrying most of them, and a motto that fits: *Small. Simple. Useful.*

## Same engine, different question

For Open edX, the useful question is "which of 170 repositories needs attention?" Grades, at-risk lists and upgrade waves answer that.

For a community of four repositories, nyaomaru already knows every repo by heart. The questions are different:

- Are contributions coming in, and are they getting merged?
- When a newcomer opens a pull request, how long until a maintainer replies?
- Is there an easy place for someone new to start?

So the Necoz dashboard opens on **Activity** instead of grades: pull requests opened and merged, active contributors, and first-reply times, across the whole organization. Next to that is a single list of every **good first issue** in necoz-oss, showing which ones are still free. The repository grades are still there, one click away, with each check explaining what would improve the score.

## Built as reusable tools, not one-off features

Every feature built for Necoz went into OSSvitals as something any tenant can switch on:

- **Activity** is an org-wide collector that publishes aggregates only: counts, medians and trends, never per-person rankings or logins.
- **Good first issues** is its own collector, on for Necoz and one line of config for any other tenant.
- **README badges** give each repository a copy-ready badge with its grade, linking back to its page.
- **Link-preview cards**: each tenant with a card is deployed from its own build, so sharing the link on DEV, Slack or X shows that community's card rather than a generic one. Open edX and Moneta now have theirs too.
- **Themes and voice**: Necoz's colours, pixel cat, UFO artwork and slogans come from config, with nyaomaru's permission. The empty states say "Nothing needs attention. Good cats." and a missing page "got beamed up".

## A preview first

nyaomaru's one condition was to see it before anything went public. So the dashboard went through a private preview on its own unlisted host, built from the same pipeline as production, and went live once nyaomaru had reviewed it. Follow [nyaomaru on DEV](https://dev.to/nyaomaru) for the Necoz side of the story.

## How it runs

Like every OSSvitals tenant: GitHub Actions collect public GitHub data daily and publish it to a data branch, and Cloudflare serves a static site with no runtime API calls and no tokens in the browser. It all runs on free tiers.

## Want one?

If you maintain a group of open-source repositories, you can [request a dashboard](https://github.com/UsamaSadiq/OSSvitals/issues/new?template=new-dashboard.yml). And if you're looking for a first contribution, [the Necoz good first issues](https://necoz.ossvitals.org) are a friendly place to start. Be a Good Cat. 😺
