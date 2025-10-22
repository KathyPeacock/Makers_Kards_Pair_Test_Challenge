

# Function Error: Reorder / Drag + Drop Cards Failing Consistently 

## Environment

Mac OS: Chrome Browser (as part of exploratory 'done functions' test)

## Description
When testing the core function of the user being able to re-order existing cards, I found I could not.
This core function of the application is not able to be successfully excecuted.

When hovering over the cards, they do become darker grey, as we expect from the user experience of the 
UI of this app to mean the element is interactive/clickable. However, clicking and dragging has NO RESULT.
Re-order and drag and drop functionality is successful (with UX/UI improvements to be logged - see further report), however the functionality is not working for reordering cards.

This is a `high priority` and `high severity` issue, as it is a **basic function of the product** which is **not meeting specification**: `All items support drag and drop between cards as well as within the same card to reorder.`

Impact on user trust and confidence. Limits functionality and effectivness/value of product and user journey. 


## Steps to Reproduce

* Within any existing board in the app, make sure there are >= 2 cards created.
* Hover mouse over card you wish to reorder. (It will turn dark grey)
* Attempt to click and drag the card to another position.
-- Expected outcome: The card is moved from original position to the target position following the drag path.


## Further Notes

Testing recommended for behaviour of cards when keyboard commands are attempted.
However, as specification states `drag and drop` reordering as a basic functionality, mouse drag and drop
behaviour fixing should be priority.

UX/UI Suggestion: when drag and drop is successfully implemented, suggested clear 'destination marker' in UI (see report on reordering items UX/UI feedback)