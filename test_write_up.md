
# Kards Exploratory Test Plan

22/10/25
Chibu + Kathy
Kards App in-browser (Chrome)

## OBJECTIVE
 
Test functionality of existing features of Kards App. 
Focus is on assessing quality of features, not on development. 
We'll be looking at UX and commenting on UI. 
(creating boards, creating cards, dragging and dropping etc.)

## SCOPE

`DONE` functions. 
* UI/UX quality of functions.
* Do they function as expected/specified?
* Record bugs

## OUT OF SCOPE

* Features not yet released.
* No fixing/implementing or updating code.
* No looking at backend.

## TEST APPROACH

We'll run a pair exploratory testing session. Up to 60mins.
5 min summary. 40 mins explore. 10 mins wrap-up - decide what bug to report.

## KEY FOCUS QUESTIONS

* what works well, what doesn't
* what's intuitive
* does it match expectations 
* are there any errors/bugs? Inconsistencies?



# TEST NOTES

## First impressions: 

Clear interface, consistent basic design.
First Board ALREADY CREATED upon entering workspace

## ACTION: Edit Board Name

**BUG:** Existing title of board can be highlighted, but not replaced/edited. This is the case for both the board name at top of main user workspace, and for the board name that appears on the list when the menu bar is expanded on the left-hand side panel.

[Screenshot: Board Title In Workspace](one.png)
[Screenshot: Board Title In Side Bar](two.png)


## ACTION: Add and Edit Card

Intuitive add sign with instructions to add card
Easy and intuitive to edit and save cards

'ADD' ACTION UX: looks intuitive in same way to click plus, and labelled - However...
Chibs tired to follow the same procedure of adding it with default title and
editing after, but wants us to name it during creation. User assumed 
consistency of process based on previous functionality/process.

* `Error message` was clear and described the issue so Chibs was able to perform
function effectively. Pops up consistently.

[Screenshot: Error Message](three.png)

However - Positioning could get lost (I had tab overlapping what I thought was
blank space - focus was on work area of board (assumption). Error message could be missed. 
Suggestion to have it near area of issue/work area/unmissable pop up. 
Fades very quickly for no reason. Suggestion to keep message box up until action is performed.

* Clunky UX of typing then adding to essentially 'commit' the task. Not clear.
Once understood the function is quick and simple.
Pressing Enter works to add it (which feels more intuitive if we're going with
that order of entering a title and then 'adding', rather than pressing button.


## ACTION: Card Scrolling

Scroll is smooth with mousepad and with mouse drag on interface. Scrolls works
as expected.

ADD ANOTHER CARD: intuitive and as expected. Consistent UI.
NB horizontal scroll appears which was unexpected. This could be a nice 
once there's loads of cards to be able to gauge where you're at in the stack.

When did horizontal scroll appear (and why??)

[Screenshot: Scroll in card](four.png)


## ACTION: Edit Item

No save/update button. First assumption to click enter as we've
done that to create item. Doesn't work. Next assumption to click out of box.
Worked. Tried clicking pen again and it saved which was unexpected.


## ACTION: Delete Item

Easy to click bin icon - intuitive - does what you want. Stays
in order. (Tested with top, bottom and middle items).
Clear 'are you sure' message. Click confirm as expected.
NB pressing enter to confirm action does not work here. 
Inconsistency with keyboard and mouse functionality.

Chibs experimented with tabbing across to select pill button to then be able to 
confirm with enter - it tabbed across background/inactive main page rather than 
just the active work environment overlay. (Accessibility issue potentiality)


## ACTION: Rearrange Items

Assuming click and drag from spec. 
Unclear destination.
On hover with item dragged, destination item goes grey, but not sure if the 
dragged item will be dropped above or below.
I do like that the item follows in entirety with the mouse so can remember what
you're working with.

[Screenshot: Rearranging Item UI](five.png)

When you click the item name it strikes out which is a nice feature and easy
but unexpected so user could miss that functionality. 

CAN YOU DRAG FROM ONE CARD TO ANOTHER? Yes, but if you're not clearly
hovering over another item (greyed out) for order, ie if you are slightly on the background, the item drops to bottom of the list. Not clear.


## ACTION: Rearrange Cards

**BUG:** CAN'T DRAG AND DROP CARDS. On hover it goes grey (which tells us from
experience of this app that it should be clickable)

[Screenshot: Card Actions Manual Menu](six.png)

Clicking menu again does not go back. Have to click outside - inconsistent.


## ACTION: Saving

Autosave is on. Clear option to turn off and manual save.
Good to have clear success message but colour is red like error (and previous
UX/UI concerns) 

[Screenshot: Success Message](seven.png)


## ACTION: Create New Board
As expected, clear, however recurring issue of not being able to rename.

Able to retrieve first board.
Edited and refreshed to test autosave successful.


# SUMMARY

Overall works as intended and is largely intuitive, albeit with some (expected at development stage) UX/UI inefficiencies and inconsistencies - these are mainly around mouse and keyboard controls, clickable actions/journey inconsistencies. 
User errors are handled ok, but UI could be improved here for clarity.

Major Bugs: Can't drag and drop cards, Can't rename boards.

# FURTHER SUGGESTED TESTS:

Item menu functionality
Autosave parameters
UX with selecting and navigating (mouse and keyboard)
UI of error messages
Drag and drop UX/UI