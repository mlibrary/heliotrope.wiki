# No Deadlines
_The next release is at most 2 weeks away!_  
   
We track major press events on the Fulcrum Event calendar which influences feature priorities. We have a two week sprint cycle which ends with the sprint demo. If there is no push back from stake holders at the demo presentation the code becomes eligible for release. The decision to push the finished sprint code to production is at our discretion.   
  
# Story Points
_Do you think we have enough cards for this sprint?_  
    
Given no deadlines the finite series 1, 2, 3, 5, 8, 13, 20, 40, 100 provided by waffle.io for story points has no meaning.  To answer the question of enough cards one has to estimate how long it will take a given resource to complete a given story card.   
   
The current proposal is to a lot each resource 40 story points for the current sprint.  Each resource estimates each card with story points.  That is to say if a resource thinks a story card will take half a sprint they assign it 20 story points.  A story card that can't be completed in a sprint is assigned 100 story points.  Any card assign 100 story points is reevaluated for either clarity or is broke down in to more story cards. At the end of sprint planning each resource should be holding a hand of story cards that approximately sums up to 40 points.  These story point estimates are then recored on the waffle.io card.  
   
This scheme also handles partial resources by simply adjusting the initial number of a lotted story points. For example if a resource is only available for a quarter of the sprint it would be initially a lotted 10 story points.

When a story card is completed the resources updates the waffle.io card with the actually number of story points e.g. the portion of sprint used to complete the card, a number between 0 and 1, times 40 rounded up to the nearest Fibonacci _like_ number.