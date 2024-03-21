* Anu: continue working on US related to unique device ID: view events check into and view future signed up for
  - details: - add a switch to activity_browse_events.xml, which switches to another activity, allowing for viewing of checked events, with a switch to go back to viewing general events, and a button to view future signed up for events, which will have similar functionality
                 - button to go to to checked-in events activity and a switch to go to back to activity listing general events
             - adjust database so that each time you signup +/ check-in for an event, the unique ID is saved as well
             - ensure that unique id is properly stored and fetched

Karan: Working on implementation of US 01.07.01 (QR code that links to the event description and event poster) and US 01.01.01 (generate a unique QR code for attendee check-ins.). Also working on implementation of reusing existing QR code.