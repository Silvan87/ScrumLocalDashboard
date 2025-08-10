# Local Dashboard for Agile Scrum
[![en](https://img.shields.io/badge/lang-en-blue.svg)](https://github.com/Silvan87/ScrumLocalDashboard/blob/master/README.md)
[![it](https://img.shields.io/badge/lang-it-green.svg)](https://github.com/Silvan87/ScrumLocalDashboard/blob/master/README.it.md)

As an alternative to complex platforms that require a server, I wanted a dashboard to support Agile Scrum in small, personal projects. I wanted it to be a simple html file that could be integrated into your projects, accompanied by a javascript file containing the data for all the user stories you want to create. Precisely because of the nature of these voluntary projects that progress in free time, I've implemented a variant of [Agile Scrum](https://github.com/Silvan87/TaggedText/wiki/Agile-method-adopted-IT#agile-scrum) that I've called [Slow Agile Scrum](https://github.com/Silvan87/TaggedText/wiki/Agile-method-adopted-IT#slow-agile-scrum), the difference being that there's no deadline for sprints and no need to estimate user stories. A more detailed presentation is available at the link.

## How to use the dashboard and its main features

Currently, there is only one version of this dashboard, which should be configurable in various ways in the future. The "Software Analysis.html" and "work_items.js" files should be placed together in a folder in your project and worked on directly in the browser by opening the HTML file. Here are the main features:
- The dashboard is designed to work in two languages: English and Italian.
- It features a "Vision" tab where you can describe the medium and long-term goal of your project. It serves as a compass for the direction you want to take. Currently, you need to manually open the "work_items.js" file and edit the "vision" field with the first string in Italian and the second in English.
- Three tabs are dedicated to the Done backlog, Product backlog, and Sprint backlog.
- Sorting into the various backlogs is automatic. If all subtasks show the "done" status, then the work item will appear in the Done backlog, and they will be sorted by ID (effectively corresponding to a chronological order of creation of the work items). If at least one of the subtasks shows one of these statuses: in progress, ready to review, in review, to be tested, in testing, or ready to release, then it will appear in the Sprint backlog. Therefore, to move a work item to the Sprint backlog, even if development hasn't started at that moment but will be the next step in the immediate future, set the status to "in progress." In all other cases, the work item will appear in the Product backlog (i.e. the statuses: draft, ready to develop, suspended, and blocked). In the last two backlogs, sorting is based first on priority and then on ID.
- You can create new items using an input form or click on the ID of existing items to edit or delete them.
- What you create is considered an abstract "work item" and it can be a user story, a code refactoring request, a defect to be fixed, a test to be added, an addition to the technical documentation, or an addition to the user manual.
- All work items have the same structure: ID (automatic), item type, priority, name of the item's creator, creator's role, title in Italian and English, extended description in Italian and English, creation date, start date of the development, and end date (completion of all subtasks). There's also a very important checklist, which separates and lists all the specific tasks that need to be completed to complete each work item.
- Each work item has two automatic and hidden fields: the UTC time of its creation and the last modification received. These fields are useful in the future if you want to combine multiple versions of the same board from different authors and automatically have all work items with their most recent state up-to-date.
- Each checklist item must be created with a title in Italian and English, and the assignee's name, role, and subtask status must be entered.
- Priority can be high, medium, or low.
- Creators and assignees can have the following roles: Product Owner (or client, or who receives feedback from end users and reports the instance), analyst, developer, or tester.
- Subtasks can have the following status: draft, ready to develop, in progress, ready to review, in review, to be tested, in testing, ready to release, done, suspended, blocked.
- The data remains in volatile memory, the browser's permanent cache is not used. So if you create or modify something, a warning triangle will appear next to the "Download data" item, reminding you to save the data to avoid losing it. Clicking this item will initiate a download containing all the old and new data, and you will need to save this "work_items.js" file, overwriting the old one, in the same folder as the open html file. The warning triangle will disappear, and if you refresh the page or reopen the file after closing the browser, you will find all the updated and permanent data.
- Be careful, for security reasons the browser doesn't tell the page if you canceled saving "work_items.js" and the warning triangle will disappear anyway (because it assumes you clicked 'save' and not 'cancel'). In that case, you must save again, or you will lose your progress by refreshing the page or reopening the file.

## Secondary features

- The dashboard is responsive, although it will likely only be used on large screens.
- When you create a new item, the creation date is automatically filled in with today's date.
- The start and end date fields display a 'TODAY' button on the side, which, when pressed, inserts today's date into the respective fields.
- If the creator and/or assignee are unique among all the data in the dashboard, it is automatically inserted.
- When you select the creator role, the label "As a content creator," or "As a developer," etc., will automatically be added before the title, allowing you to directly write the request or goal of the work item, skipping the typical beginning of a user story title. The label will be immediately visible, reminding you that you don't need to add this addition.
- The default language is taken from the browser language; if the browser language is not Italian, then English is set. By clicking the flag above the tabbed menu, you can set the desired language.
- When writing an extended description, you can include two line breaks, which will be interpreted as paragraph separations. The HTML code you enter will be interpreted, but it's recommended to use it sparingly, just for simple styling or a list.

## Customizing the dashboard

Currently, customization must be done manually by modifying the html page code, specifically the JavaScript scripts included within it. In the future, it may be useful to have a Python script that generates a customized, ready-made version of this dashboard according to language requirements, work item types, priorities, statuses, etc.

## Ideas for future development

- Classifying user stories into epics has been omitted because it's not very useful for small projects, but it could be added.
- The creator or assignee name, in addition to being pre-filled if unique, should be suggested from all currently existing names, with the option to write a new one, of course.
- By selecting the "suspended" or "blocked" status, you should be able to add a note explaining the reason for the impediment. Currently, you can edit the extended description and add useful information about current issues.
- A field for estimating user story points could be useful and should be made available (optional anyway).
- When writing a checklist, you can add and delete subtasks, but you can't sort them; two buttons are needed to move subtasks up and down in the checklist.
- The status of subtasks can be changed by editing the entire work item; it would be handy to be able to click on it and quickly change it.
- The extended description accepts and interprets HTML code, but should be limited to a few safe elements (since it's a local file, there's no risk, but it could mess up the work item dashboard's graphical interface). Furthermore, instead of a simple text area, some simpler and more recommended HTML style controls could be provided.
- A new Kanban tab would be useful for selecting a single assignee and viewing all their uncompleted subtasks. Depending on the status of the subtasks, they would be automatically sorted into columns along their progress path.
