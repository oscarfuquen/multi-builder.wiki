# ROUND MULTI

## Data Sourcing
Assumption is we know the meeting id by searching for meeting name starts with (NRL Round).If multiple meetings are found (which is possible in production), then ascending sort by meeting id and take the first one, which will be round in progress or to commence

### To get the meeting ID: 
https://api.ubet.com/sales/vmax/web/data/sports/
 
### To get the main events and head to head sub events:
https://api.ubet.com/sales/vmax/web/data/sports/meeting/{meetingID}
From the above call, for each main event, get the following details
1.	Main Event

    a.	use Main Event Name to display in the component 

    b.	Main Event Time (to display and check if event time is in past) 
	 
2.	Team

    a.	Team image URLs to display in the component

    b.	Team name to display in the component

    c.	is Home team flag to determine the team display order (Home vs Away)
 
3.	USE OPTION 4(1 call per subevent required) or 5 (Preferred, single call but heavy) to get the events and offers

4.	Get the subevent ID for Head to Head, Line and Total Score bet

    a.	For each subevent, get the offer details using https://api.ubet.com/sales/vmax/web/data/sports/meeting/mainevent/subevent/{subeventID}

    b.	Get the offer price and offer name (map offer name to team name)

    c.	Get the offer status
 
5.	Make a main event call, to get all the subevents and offers for each sub event. https://api.ubet.com/sales/vmax/web/data/sports/mainevent/690340 

## Component Display and behaviour

1.	Main events for a selected meeting is displayed in chronological order
2.	Default to Head to Head subevent for all main events
3.	Within a main event, have a left arrow to flip to Line Bet, have a right arrow to flip to Total Score bet (OR PUT IT ON ROTATION PREFERRED)
4.	When Line is displayed, 

    a.	left arrow is greyed out

    b.	click on right arrow displays Head to Head

5.	When Head to Head is displayed

    a.	Right arrow is greyed out

    b.	Click on left arrow displays Head to Head

6.	Only one offer button can be selected for a match
7.	Only one bet type can be selected for a match, i.e. user cannot select a head to head, flip to line or Total Score bet and select a line bet
8.	For Quick Bet button to be enabled, at least 2 matches should have offer selected
9.	Default the bet amount to $1 per match selected
10.	Bet amount field can be edited to enter amount up to 99,999
11.	To place a bet, either
    a.	Build the functionality in (Preferred)

        i.	When quick bet button is clicked, 
            1.	Bring login pop up if not logged in (hmm, dependency on ubet . com )

            2.	do a costing call and check for errors

            3.	if no errors, change the button text to Confirm

            4.	if errors, display error for user to correct

        ii.	When the Confirm button is clicked

            1.	Sell and display success message

            2.	Display error message if any and revert Confirm button to Quick Bet

    b.	Or, redirect url, similar to espn 

        i.	ubet.com/sports/bet-offer?WinPrice=2&Offers[0].SubEventId=2254966&Offers[0].OfferId=239849&Offers[1].SubEventId=2148158&Offers[1].OfferId=492527&...&Offers[N].SubEventId=999999&Offers[N].OfferId=99999


## Display Component Footer

1.	Display Login if not logged in, other wise display “Quick bet ready” icon
2.	Number of legs selects, default to 0 Legs and increment/decrement as and when selections/unselections are made
3.	Bet Amount field, default to $0, increment/decrement as and when selections/unselections are made
4.	Stake Amount, default to $0.00, calculate as and when selections/unselections are made


## Do Not Display:
1.	Main event, if the start time is in the past
2.	Sub event, if all offers are closed
3.	Offer, if the offer status is refunded
4.	Component itself (or display a placeholder message), when there are <=1 main events in a meeting

## Polling:
1.	Component should poll for meeting data, similar to on load and update 

    a.	Status

    b.	Odds

2.	During auto refresh

    a.	Previous selections should be preserved