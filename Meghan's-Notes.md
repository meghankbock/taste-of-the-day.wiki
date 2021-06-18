## Navigation Bar
* Home
* Shopping List

## Main Page
* Search Recipe Container
* Weekly Planner Container (displayed on all pages)
  * Current Week (default)
    * Individual Day Container
      * List of recipes per day (DOM manipulation)
  * Next Week
    * Individual Day Container
      * List of recipes per day (DOM manipulation)

## Secondary Page
* Individual Recipe Container
  * Modal element for adding recipe to Weekly Planner
* Weekly Planner Container (displayed on all pages)
  * Current Week (default)
    * Individual Day Container
      * List of recipes per day (DOM manipulation)
  * Next Week
    * Individual Day Container
      * List of recipes per day (DOM manipulation)

## Shopping List Page
* Shopping List Container
  * Current Week Shopping List
  * Next Week Shopping List
* Weekly Planner Container (displayed on all pages)
  * Current Week (default)
    * Day of the Week container
      * List of recipes per day (DOM manipulation)
  * Next Week
    * Day of the Week container
      * List of recipes per day (DOM manipulation)

## Notes
* When individual recipe added to a day, DOM manipulation is used to render it on the page. Each recipe will include link to add to Google Calendar
* Use button to toggle between Current Week Planner and Next Week Planner

## JS Issues
* Homepage
  * Initialize API #1 + setup parameters
  * Render API results using DOM manipulation
  * Initialize API #2 + setup parameters
  * Append API #2 to Parent Recipes
  * Weekly Calendar
* Individual Recipe Page
  * Render modal for adding recipe using DOM manipulation


