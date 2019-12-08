Welcome to the virtual-np wiki!

Here is a little bit of info if you are trying to continue this project!

Our API routes and a short descriptions are given below.


<dl>
<dt><i>Authentication</i></dt>
<dd>POST        /api/auth/register
Register a new user</dd>

<dd>POST        /api/auth/login
Log into an existing account (Client or NP account)</dd>

<dd>GET         /api/auth/authorize
Send login confirmation (does not do any security checking, just sends confirmation)</dd>

<dd>GET         /api/stuff/info
Returns current user account info as json</dd>

<dt><i>Visits: Client Routes</i></dt>
<dd>GET         /api/visits
Index of all visits for current user</dd>

<dd>POST        /api/visits
Create new visit for current user</dd>

<dd>GET         /api/visits/:id
Get json for one visit with visit._id equal to :id if it exists</dd>

<dd>GET         /api/visits/:id/symptoms
Gets all the symptoms for current user's visit with visit._id equal to :id</dd>

<dd>POST        api/visits/:id/symptoms
Update the symptoms for current user's visit with visit._id equal to :id</dd>

<dd>POST        api/:userid/visits/:id/diagnosis
Update the diagnosis for current user's visit with visit._id equal to :id (should not be done by user, maybe take out this route or restrict it more)</dd>

<dd>POST        api/visits/:id/notes
Update the public notes on visit with visit._id equal to :id</dd>

<dt><i>Visits: Admin Routes</i></dt>
<dd>GET         api/visits/np/:userid
Index of all visits for user with id equal to :userid</dd>

<dd>GET         api/visits/np/:userid/:id
Show one visit for user with id equal to :userid with visit._id equal to :id</dd>

<dd>POST        api/visits/np/:userid/:id/symptoms
Update symptoms for one visit for user with id equal to :userid with visit._id equal to :id</dd>

<dd>POST        api/visits/np/:userid/:id/diagnosis
Update diagnosis for one visit for user with id equal to :userid with visit._id equal to :id</dd>

<dd>POST        api/visits/np/:userid/:id/notes
Update public notes for one visit for user with id equal to :userid with visit._id equal to :id</dd>

<dd>POST        api/visits/np/:userid/:id/priv_notes
Update private notes for one visit for user with id equal to :userid with visit._id equal to :id</dd>
</dl>````````