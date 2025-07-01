
# Users
* Authenticated user
* Super user
* Attacker
* Website user
* REST user

# Use Cases
## Super User

* Add authenticated user
* Remove authenticated user

## Authenticated user

* Add reference
* Edit reference
* Remove reference (perhaps require elevated permissions?)
* Update password
* Search for references
  * Use RAD search interface
  * Use additional search tools
    * Find references with blank fields
    * Find references with unusual characters
* Sources
  * Add/Edit/Remove Source
  * Find undefined/unreferenced sources
  * Copy source with new name
* Campaigns
  * View open campaigns
  * View completed campaigns
  * Define campaign
  * Delete campaign
  * Mark campaign as complete
  * Add all references to campaign
  * Add single reference to campaign
  * Add search results to campaign
  * Remove reference from campaign
  * Mark reference complete in campaign
  * Mark reference as incomplete in campaign
  * Mark reference as not applicable in campaign
  * View incomplete/completed/not applicable references in a campaign
* Get application help
* Edit backstory
* Generate database back-up
* Add fields to schema?

## Website user

* Aggregate references to print
* Get website/search help
* Read backstory
* Search for references
* Get found references as export
* Identify source of reference
* Modify existing query
* See reference details
* Report website problems
* Subscribe to new references with applicable search terms

## REST User

* Get documentation on API
* Search for references via API

## Attacker

- Post/update/delete via website
- Post/update/delete via API
- Post/update/delete via secured site
- Gain access to user management system
- DOS attack on query server
		
# Password requirements

* Password validation
  * Minimum length
  * Diversity of characters
  * No dictionary words
* Email validation (maybe not needed if users are defined by their emails)
* Password reset
* Email update
* Password expiration?
* Temporary set-up password
* Password suggestions
