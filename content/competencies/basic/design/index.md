---
title: "Design"
description: ""
summary: ""
date: 2026-12-08T21:15:17-06:00
lastmod: 2026-12-08T21:15:17-06:00
draft: false
weight: 1
params:
  seo:
    title: "" # custom title (optional)
    description: "" # custom description (recommended)
    canonical: "" # custom canonical URL (optional)
    robots: "" # custom robot tags (optional)
---

## Needfinding

In order to effectively determine users' needs, I used multiple techniques during the needfinding process. In a user interview, I began by asking the user to perform various relevant tasks, such as determining whether plastic bags can be recycled in Grinnell and in their hometown. When the user had some trouble with this, as expected, I asked the user specific questions about said process, such as where they looked, where they ultimately found the answer, and whether they found conflicting information. While trying to find information online, a user said, "Just tell me. It doesn't want to tell me." Finally, I explained our idea for the project and asked the user directly whether they thought it was something they would use, and if so, what were some specific features they would like to see.

![Screenshot of needfinding interview notes](needfinding-notes.png)

The most surprising thing we found during our needfinding process was the variety of opinions our interviewees had, especially given our small sample size. For example, one user wanted the site to feature information on why recycling is important and why they should recycle, while another user specifically indicated that they were not interested in this information. Another idea we liked that we got from our interviewees was information on why some products can be recycled and not others, like different numbers of plastic. Unfortunately this has not been high on our priority list, and is not likely to happen before the end of the semester.

## Ideation

During the ideation phase, we used a number of strategies to find more concrete ideas on how to meet the needs we found during needfinding. First we used Worst Possible Idea, which was both helpful and fun. We found it much easier to determine what we shouldn't do than what we should. Some of our terrible ideas included simply listing every item with no mechanism for finding the one you're looking for and showing information for all locations at once. We also used a mindmap to more effectively enumerate all the information we wanted our website to contain, and how different pieces of information are related to each other. Finally, we used a sketchstorm to begin to think about how we might lay out a UI that is intuitive and incorporates all of our desired features.

![Picture of ideation mindmap](MindMap.JPG)

From this process, we arrived at several key features for our site. The search functionality is obviously the main feaature of the site, so it is especially important. We also found that it was important to make the search feature easy to use. That is, synonyms for items/materials should work, some typos should be tolerated, we should return multiple results, etc. We also found that it was very important for all information presented to be accurate and understandable. This applies to whether an item can be recycled, where it can be recycled, and special instructions, and more. Overall, we found that the most important goal was to make our site intuitive and easy to use so that our site is indeed a better alternative to simply googling (or asking your favorite LLM) the same information.

## Prototyping

We had three primary questions we tried to answer during the prototyping phase. The first was how would users actually navigate our site? Would they click to go to the map of locations or the page about the importance recycling? Or would they only use the search bar and nothing else? We also wanted to answer a coupled pair of questions. What were people likely to search for? Dually, what kinds of search results did they find the most helpful? Are people searching "aluminum can" or "soda can?" And which one do they want the results to show up as? Or do they want results that are simply "aluminum" or "paper?"

![Image of prototype home page](WizardHomepage.JPG)

To answer the first question, we created a wireframe prototype of our site. In the user study, the user was instructed to behave as if they were visiting a real website they wanted to use, but without any specific task or direction given. This gave the user a physical artifact to interact with in order to demonstrate how they would navigate the site. For the next two questions, we created a sticky note Wizard-fo-Oz prototype of our search functionality. In one user study, the user was simply instructed to use the search bar to search for things they wanted information on, and those searches were recorded. In another user study, the user was instructed to repeatedly search for items and the Wizard gave different types of search results. The user's reactions to the various results were recorded. Additionally, both of these studies gave the users to experience the search results, another feature on which they could give feedback.

![Image of prototype search results page](PrototypeSearch.JPG)

For the first question, we found that the user was generally only interested in using the search functionality, and would likely leave the site once they had determined whether their relevant material was recyclable. However, we decided to keep the extra functionality both because of other user feedback from the needfinding phase and because the user is not obligated to click any buttons they don't want to use. For the next question, we found that users were generally more likely to search for specific items or products, such as "iPad" or "coke can." In terms of search results, we found that what search results felt useful depended on what had been searched. When searching for specific items, users wanted specific search results, but noted that a few broad results could potentially help them learn what is/isn't recylable more easily. When searching for materials or other more broad queries, the users found it helpful to have similarly broad search results.

## Evaluation

Our final user studies were mainly designed to determine users' thoughts on the UI/UX and to further learn about what items users would be likely to search for. The users were given the site with no specific instructions, and navigated the site on their own, then were asked questions about their experience. This was to ensure that we were not guiding the user toward any specific opinion or experience, but we could still get feedback on exactly what we were curious about. Without even being prompted, my user said, "This is really easy!" about our UI. This is clearly a very good positive indicator about the quality and intuitiveness of our user experience. At that point, the graphical design of the site was very bland, and the user did comment on this. As a result, we have subsequently significantly improved the visuals of the site. Another noteworthy result was that the user searched wine bottle as an example search. While this did return reults, the top result was plastic bottle, and glass bottle was after that. This made it clear that there is still room for improvement in the search functionality, both in terms of synonyms for searching and in terms of having more items in the database.
