---
title: "Development"
description: ""
summary: ""
date: 2026-12-08T21:16:04-06:00
lastmod: 2026-12-08T21:16:04-06:00
draft: false
weight: 6
params:
  seo:
    title: "" # custom title (optional)
    description: "" # custom description (recommended)
    canonical: "" # custom canonical URL (optional)
    robots: "" # custom robot tags (optional)
---

## Domain-specific architecture

The main functionality of our web app is of course intended for anyone on the internet to use. However, there is other useful functionality we would like to be able to access that we don't want to be totally open to the public. For this reason, I created an admin tools page on our site. This is a domain-specific need because while we can interact with the database directly in the terminal, it is much nicer and easier to use the wonderful API we already have set up. For reference, here is a look at the CLI for MariaDB (not very pretty), while the file upload tool simply has a file upload box.

![The output of a SELECT query in the MariaDB CLI](mariadb-cli.png)

The two specific tools I built are a file uploader and a search tracker. Without the file uploader, to add data to a table, you need to type SQL queries directly in the terminal as shown below, which is difficult and slow. MariaDB lets you type multi-line queries, but if you make one typo and the query fails, pressing the up arrow will only give you one line of the query, effectively forcing you to write the whole thing again.

```SQL
INSERT INTO items (name, recyclable, locations, redeemable, redemption_value, notes, image)
VALUES ("paper", TRUE, '[ 1 ]', FALSE, 0, NULL, 'https://www.paperpapers.com/media/catalog/product/cache/d2c35e7865b8cf278fb824fd0491c808/h/t/httpwww.paper-papers.commediaproductimagesenvelopesmohawkwhite-paper.jpg');
```

The file uploader greatly simplifies the act of adding data to the database, simply requiring you to provide a csv, which is then uploaded to the server, parsed into table rows, and added to the database. The search tracker records every search that returns no results, and the admin page lists them in order based on how many times each one has been searched. This is also a domain-specific tool in a much narrower sense, because we want to ensure that we provide useful search results for any search a user might make, and this tells us where we are lacking in that respect.
