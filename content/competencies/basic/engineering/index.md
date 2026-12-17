---
title: "Engineering"
description: ""
summary: ""
date: 2026-12-08T21:15:39-06:00
lastmod: 2026-12-08T21:15:39-06:00
draft: false
weight: 3
params:
  seo:
    title: "" # custom title (optional)
    description: "" # custom description (recommended)
    canonical: "" # custom canonical URL (optional)
    robots: "" # custom robot tags (optional)
---

## Infrastructure

I used a pretty straight-forward setup while working on this project. I wrote code in VSCode, mostly using its built-in remote feature to write the code directly on the machine running the server. I have some standard Python extensions to help with virtual environments, LSP, debugging, etc. We of course used Github in order to coordinate writing code between three people. In terms of automating the biuld/deployment process, we have a Github workflow that automatically runs our test suite and tries to build the site every time someone submits a pull request or pushes to main in order to ensure that main always has a working version of the site.

One specific problem I had was while working on the file upload capability, MariaDB kept rejecting the server's login attempts. MariaDB was supremely unhelpful with this problem, simply repeating "Access deined for user 'editor'@'localhost'" a seemingly endless number of times. One tool that did help is that I installed Starship to customize my terminal, and all the color coding made reading the stack traces a lot more bearable. Unfortunately, reading the stack trace can only do so much when the error messages aren't enough to solve the problem. I of course understand that MariaDB isn't going to tell me what password the server entered versus what the real password is, but it was quite frustrating. The tool that eventually solved the problem was Stack Exchange, where I learned that some special characters have to be escaped for the database to record them correctly.
