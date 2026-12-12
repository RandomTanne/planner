# Recurring Reports
The recurring reports are the main page of the application. They allow users to get an overview over specific data they want to see at a specific time of the day.
They are similar to a homescreen with widgets, where the user can add any amount of so called `modules`, that act as a datasource of some kind. Such a `module` could be anything, for example a todo list, todays calendar events or an RSS-Feed.
These reports are called recurring reports, because they have a specific timerange of day attached to them, which specifies when they show up. For example you could configure a morning and an evening report, both of them being individually customizable recurring reports, where one shows up from 04:00am till 03:00pm and the other one shows up from 03:01pm till 03:59am.

### Data Model
- id (PK)
- title (text, NOT NULL)
- start_at (datetime, NOT NULL)
- finish_at (datetime, NOT NULL)
- module_classes (string[])
