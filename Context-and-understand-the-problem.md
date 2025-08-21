 Based on requirements the identified entities are:
  * User
  * Invitations
  * Events

## Actors interaction
 1. An user (Can be a developer) says: 
    Create an event called "_Github copilot: 1st steps_"
 2. User says: Let us generate invitations:
    - Invitations can be sent individually or for a group.
       - Select a list of users by email

 "For me, the invitation must be created individually because the dev/user can reject|Accept or Pending" => One invitation per user.
 3. User receives invitation by Email 
    User rejects or accepts 
        If the invitation is accepted, then an email is received with all the information related to the Event.


## System autonomous interaction
 1. The system reviews the invitations and check out 
     Which invitation has been accepted 
       -Then, send an email with the event details to the users that accepts the invitation. 



