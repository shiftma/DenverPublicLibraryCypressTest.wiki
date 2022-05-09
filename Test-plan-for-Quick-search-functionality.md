### Prerequisites: 
Navigate to a Denver public library [url](https://catalog.denverlibrary.org/)

## Requirements:

As a user I want to be able to search for a certain information via a quick search.

**Scenario**: User can search for a book that exist in DB
* **Given**: User navigate to the main page
* **When**: User type in a search a book named 'Dandelion wine'
* **Then**: List of results are returned back
* **And**: The title will match searched name

**Scenario**: User search for a book with a very long name
* **Given**: User navigate to the main page
* **When**: User type in a search a book named 'Lorem ipsilum..'
* **Then**: No results are found
* **And**:  A message displayed on a screen with a reason why no results are found

**Scenario**: User is trying to execute Xss attack to capture cookie
* **Given**: User navigate to the main page
* **When**: User type in a search a book named '<script>xss attack script<script>'
* **Then**: Script is not executed
* **And**:  A message displayed on a screen with a reason why no results are found


### Supported browsers are:
 | Chrome | Edge | Firefox | Safari |

**Monitoring logs** can be found [here](splunk.com)

**Automation tests** can be found [here](../blob/main/cypress/integration/src/QuickSearchTests.ts)
