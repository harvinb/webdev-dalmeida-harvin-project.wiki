# Testing

[Project Webpage](https://webdev-dalmeida-harvin-project.herokuapp.com/)

[HomePage](https://webdev-dalmeida-harvin-project.herokuapp.com/home)

## Testing Steps

### User Accesses other Users League and Team domains
* Login as ALICE/ALICE
* Click on Leagues
* You will see owned, joined and available Leagues
* Bob has created some leagues
* Click on the League 1
* It will show all the available teams
* Click on Bob's Team to see his team and his score

### User Accesses his own League and Team domains
* Login as ALICE/ALICE
* Click on Leagues
* You will see owned, joined and available Leagues
* Bob has created some leagues
* Click on the League 1
* It will show all the available teams
* Click on Alice Team 1 to see his team and his score
* You can remove players by click remove
* On clicking remove, and add player link appears
* Each team can have a max of 5 players
* Click on a player to add it
* The points are recalculated

### User Accesses his Team domain
* Login as ALICE/ALICE
* Click on Leagues
* You will see owned, joined and available Leagues
* Bob has created some leagues
* Click on the League 1
* It will show all the available teams
* Click on Alice Team 1 to see his team and his score
* You can remove players by click remove
* On clicking remove, and add player link appears
* Each team can have a max of 5 players
* Click on a player to add it
* The points are recalculated

### User Accesses his League and Player Pool domain
* Login as BOB/BOB
* Click on Leagues
* You will see owned, joined and available Leagues
* Bob has created some leagues
* You can edit Team Name, Remove users or Delete the League by clicking the cog icon
* On the League page, click on Edit Player Pool for League 1
* Here search for a player, such as "general" and add it to the player pool, Players are searched from the web API and then its account Id get added to the player pool
* You can remove players from the pool by clicking remove Player
* Clicking on the player name grants access to the Player API and the players recent matches

### User can view other users
* Select a User from either a League or Teams page (of a League)
* From there you can see A user page as well as the teams owned by the user
* By selecting User Alice -> Alice Team 1, You can see the comments made by other users on her team

NOTE: ngx-quill editor is not working so you cant enter/edit comments, however the comments backend works!

### ADMIN Page Access
* Login as ADMIN/ADMIN
* Below the Logout button, there is a League Management Link
* You will see owned, joined and available Leagues
* From here you can delete a League

### ADMIN User Administration
* Login as ADMIN/ADMIN
* Below the Logout button, there is a User Management Link
* You will see the list of all users
* From here you can delete/create Users by clicking on the delete button

### Admin User Edit
* Login as ADMIN/ADMIN
* Below the Logout button, there is a User Management Link
* You will see the list of all users
* Select a user by clicking on it
* You can update the user in the page by making changes and clicking update
