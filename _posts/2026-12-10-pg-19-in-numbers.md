---
layout: post
title: "Postgres 19 broke every trend the project tracks [VIDEO]"
date: 2026-12-10 08:00:00 +0000
tags: [postgresql, PAVLOG, personal, video]
description: "I redrew the numbers from primary data (hackorum.dev and git) and went through what people inside the project have written about it."
---

3,787 commits, 34% more than 18. Nearly twice the backports. 1.13 million lines changed. 44 security fixes in 2026, against a handful a year before. And seven features reverted in three weeks, months after feature freeze.

I redrew the numbers from primary data (hackorum.dev and git) and went through what people inside the project have written about it. They offer three explanations:

1. The bugs were always there, and AI tools finally found them.
2. Security work drained the review the beta needed.
3. The intake has outgrown the 31 people who commit.

My take: these are one problem. Finding a bug got cheap. Reviewing the fix did not.

It reached my own work too. Property graphs, online data checksums and FOR PORTION OF, which I covered in earlier episodes, were reverted and are not in 19.0.

The question for Postgres 20 isn't whether AI will find bugs. It will. The question is whether the project grows its review capacity or slows its releases.

Built on posts by Zsolt Parragi, Robert Haas, Jonathan Katz, Tomas Vondra, Peter Eisentraut, Shaun Thomas, Christophe Pettus and Josh Andrews. All links are in the video description.

<iframe width="560" height="315" src="https://www.youtube.com/embed/mQkBSyeOiss" frameborder="0" allowfullscreen></iframe>
