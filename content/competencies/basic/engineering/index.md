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

## Self Learning

I worked on the SQL tutorial, which is directly relevant to our project since we use a SQL database. SQL databases are a type of relational database, which are designed for data that fits logically into tables where one row is one entry and each column is one characteristic of that entry. Our data fits this model very well, so it was easy to establish tables where each row is an item or a location and the columns give us information like name, whether an item is recyclable, or the address of a location.

I chose MariaDB for our database, and it worked quite well. I certainly ran into some issues, but these had a lot more to do with login or user permissions than actually storing or retrieving data. I chose a SQL database over a NoSQL database precisely because of its relational nature. As noted above, our data fit very neatly into well-defined tables, and a SQL database helps enforce the form of the data in the table. A NoSQL database is generally more flexible and can store more different types of data, but that would not have been useful for this project.

The trickiest sticking point was near the beginning of the semester when we first began to build our site. We had a few small miscommunications over exactly how our data should be shaped, and we ended up building models that didn't quite match. Since I had already created the database, I had to modify the existing tables and data to match the schema expected by the backend. If we had instead planned more throroughly, the tables could have been instantiated already in the correct format, saving significant time and effort. In other words, if you're going to use a SQL database for a project, make sure you know exactly how it is going to be used before setting it up.

## Process

We used several different methods to assign and coordinate work across the project. We used a Github project to organize issues, each of which was assigned to one or more group members. We were reasonably successful in using this, although I think we simply didn't file enough issues in Github, so a lot of work was done without necessarily being related to our Github project. We also made sure that when we were actively working on the project, we worked on branches other than main, then submitted PRs to merge the changes into main. We were quite successful with this, having had a working site in main for a large portion of the semester. The only way we could have done this better is starting to do it even earlier in the semester, as we didn't so this until we had a working prototype. We also had our weekly group meetings and short standup meetings in class. These were both helpful, although the longer sit-down meetings moreso. Each group member's work was generally quite independent from the others, so we used the meetings more for coordination and planning than actually writing code. This also meant that for the standups, we generally didn't have any updates worth sharing with the group.

## Collaboration

One simple example of collaboration on this project comes from [issue 43](https://github.com/grinnell-csc324-fall-2026/recycling/issues/43) on our repo. While working on backend functionality, I noticed that we had a `config.py` file that was not gitignored, but it contained the password used by our server to connect to the database. I let Keely know, and the issue was swiftly resolved.

Another more complex example of collaboration on this project relates to [issue 19](https://github.com/grinnell-csc324-fall-2026/recycling/issues/19) on our repo. As mentioned above, when creating a first prototype, we realized that the data schema the server was using and the data schema the database was using didn't quite match. I had created the tables based on a group discussion we had about exactly what data we wanted to store. Keely created Pydantic classes based on the form of data the frontend expected. While very similar, they didn't quite match. For example, the frontend expected an emoji for each item, but the database didn't have a column for an emoji. It took Keely and I several rounds of back and forth to match the schemas to each other, but now they match and the communication between the server and the database is seamless.

In terms of performing code review, I reviewed and approved [PR number 33](https://github.com/grinnell-csc324-fall-2026/recycling/pull/33) that Keely submitted. Since the PR was to add more documentation and testing to the backend, I of course read through the documentation to make sure it made sense, as well as checking both that the code passed the tests and that the tests themselves made sense. Unfortunately for this competency, Keely did a very good job and there was nothing that needed to be changed, so I approved the PR and merged it into main.

In terms of submitting PRs, I had the wonderful experience of submitting [PR number 59](https://github.com/grinnell-csc324-fall-2026/recycling/pull/59). It looks funny because I submitted, but messed up, the previous PR. The first problem with this PR was about 3 dozen merge conflicts. I went through these one by one, picking one change or the other, or sometimes both, until they were all resolved. Then I could merge main into my branch, but some of the changes I made in order to resolve the merge conflicts had broken various components of the site, like the width of the homepage and the editor password, so I had to go through and fix these errors. Unfortunately, that still wasn't the end of the story because my branch still wasn't passing all of our tests. This was a little trickier, and I had to ask Keely and Fui exactly how some of the tests work, but I was able to solve these issues as well. Now I finally had a branch that had no merge conflicts and passed all of our tests, so I finally got to merge it into main, a little less than two hours after submitting the initial PR.
