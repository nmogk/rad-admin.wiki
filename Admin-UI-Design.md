(Note, this file may become seed for user's guide)
Use same basic look and feel as RAD user interface for admin page, with the following differences:


Admin page will include a toolbar across the top with the following options as buttons:
* References
* Sources
* Campaigns
* Website
* Users (For superuser only)
* Profile menu(Shows username)
Selecting an option will cause the displayed page below to switch to the relevant administration page.
All administration pages will have the page title: [name] | RAD Admin 
The toolbar will have RAD Admin displayed on the left, administration pages in the middle, profile menu on the right. The administration page name will serve as title on individual pages
Endpoints will be [administration root]/[name] where [administration root] will be /admin or :[port]/
Additional endpoint for /login.
(Need to consider how much/where to put adminstrator help text.)


A banner across the top underneath the toolbar saying
"You currently are using the administration interface. For security, log out and use the public interface for regular searches, when you are finished."


# Administration pages

## References

![References Page](https://github.com/user-attachments/assets/ad65cffd-19fb-4890-aa52-1fd7ae03883f)

The References administration page will share the most commonality with the RAD user interface, since references are the main focus of both.
The Download Results button will be replaced by "Add current references to campaign."

The operations menu, rather than the user facing options, will consist of:
* Edit
* Add to campaign
* View source for editing (opens Sources page in new tab)
* Delete reference(For relevant permission only)

The search input area will contain all of the user-facing tools to ensure compatibility between user searches and administrative services.
Additional administrative search tools will also appear in the search input area. E.g. search for blank entries, or search for unusual characters.
Dropdown selector for admin search tool will appear next to user search options.
Add new reference button will appear next to search button.
Results pane content will look and behave the same except for the operations menu as listed above.

## Sources

The sources administration page will have an input/results split like the references search interface. A search bar, pagination controls, search button, and administrative search tools (i.e. Find unreferenced sources, find undefined sources) will appear in the input area.
Add new search button will appear next to search button.
The results area will display an accordian of search results With Name and website in table view and Address, email, phone, fax in detail view.

An operations menu on each result will consist of:
* Edit
* Delete (For relevant permission only)

## Campaigns

A Campaign is a list of references which need a common set of edits. The campaign defines what needs to be done, and references that are returned in queries can be added to campaigns. Items in a campaign can be listed and removed as they are edited. "Labels" or "tags" could be considered equivalent constructs.

E.g. Campaign: normalize date formats, unify duplicate author names

This page will have a split like inputs/results. 
The input section will have a scrollable list of campaigns defined by their name. A control at top will allow for viewing completed campaigns, but default will be to view current campaigns. A button will allow for the definition of a new campaign. Each campaign will have an operations menu with the following options:
* Edit campaign
* Mark campaign as complete (or incomplete)
* Add all references
* Delete campaign

Campaigns are defined by a name and a description.
Selecting a campaign will cause the references in the campaign to be displayed in the results section.
		
The results section will be almost exactly like the references administration page, since it will display a list of references to edit. Some sort of gloss (bar at left of panel head?) will indicate status (incomplete, complete, not applicable). It will display the references in the properly selected campaign (via a "display" button).
The "download results" button will be replaced by a "view controls" menu, which will have the following toggleable options, which will filter displayed results appropriately:
* Incomplete (checked by default)
* Complete
* Not Applicable

The operations menu will consist of:
* Edit
* Remove from campaign
* View source for editing (opens Sources page in new tab)
* Mark as complete (or incomplete if currently complete or N/A)
* Mark as not applicable (or complete if currently not applicable)
* Delete reference (For relevant permission only)

## Website
The Website administration page will feature a set of miscellaneous tools, rather than a search interface. These include:
* Edit website text (backstory, help dialogs)
* Perform database backup
* Edit data schema

## Users

![Users Page](https://github.com/user-attachments/assets/9136feef-7d1f-475b-8905-09936c082bf7)

	
## Modals
### Profile

![Profile Page](https://github.com/user-attachments/assets/665afd9c-01bb-49d0-8abf-b358f0dcff8a)

Profile menu will have a log out button, which will redirect back to user interface after log out, and a modal page for editing your user information such as editing password, email, name etc.
		
### Edit/Create Reference

![Add Reference Modal](https://github.com/user-attachments/assets/e2ed9e75-0e97-41da-923a-866263acb3dc)

Modal dialogue with all available entry fields, blank for create, populated with current content for edit.
	Uses date picker to force ISO 8601 formatting in database, calculates year automatically.

(Need to prevent closing and losing information on clicking outside modal - only "save changes" or "discard changes" should close)

(Need helps for inputting source name (typeahead or somehting like that) and detecting odd characters)

(Need server success/failure feedback on submit)

### Edit/Create Source
### Edit/Create Campaign
