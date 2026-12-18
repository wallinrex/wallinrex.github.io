---
title: "Design"
description: ""
summary: ""
date: 2026-12-08T21:16:30-06:00
lastmod: 2026-12-08T21:16:30-06:00
draft: false
weight: 5
params:
  seo:
    title: "" # custom title (optional)
    description: "" # custom description (recommended)
    canonical: "" # custom canonical URL (optional)
    robots: "" # custom robot tags (optional)
---

## User interface design

Since I built the admin tools page, I naturally designed its UI. Since this page is not meant to be user-facing, I didn't focus on making the layout attractive. Instead, my goals were simply to make it simple and easy to use.

![A screenshot of the admin tools page](admin-page.png)

While the UI is far from fancy, I would like to think that it's very easy to tell what the different components of the page do/are. One thing I made sure to take into account was the contrast between elements and their backgrounds. When I first added the file upload box, it had no outline and blended right in to the white background behind it, so I made sure to add a dark border to clearly delineate the bounds of the box.

Additionally, I made sure that appropriate components would give feedback when interacted with. For example, consider where it says "No files selected yet." below the upload box. This makes it clear that you have not yet interacted with this component. Once you select a file, it should display "Uploading..." while it uploads, making it clear that your interaction actually did something. Finally, once the upload is complete, it will display the name and size of the file, making it clear that the upload is complete and reminding you which files you have already uploaded.

Instead of the upload box, I did consider an interface that asks the user whether they wanted to add an item or a location, then prompted them to enter the data for the appropriate fields. However, I felt that this would be a needlessly complicated approach, and the user could obtain essentially the same experience by entering all the data in a spreadsheet which they then upload. Additionally, I felt that it was preferable to allow the user to input as much data as they want in one action, rather than one table row at a time. This design does rely on the user to format their data correctly, but I decided that that was a worthwhile tradeoff for the gains in simplicity and speed and ease of use.
