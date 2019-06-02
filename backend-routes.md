# Backend Routes
## HTML
* GET / StaticPagesController#root

## API Endpoints
### Users

* POST /api/users - sign up
### Session
* POST /api/session - log in
* DELETE /api/session - log out
### shows
* GET /api/shows - fetch whole library of shows (will be deprecated once genres controller is finished) plus relevant genres and actors
* GET /api/shows/:id - fetch video data for relevant show
### genres
 * GET /api/genres - fetch all relevant genres and the shows in that genre as well as the actors in those shows
### query
 * GET /api/query - fetch all relevant shows that match search query (partial match on show, genre, or actor)

### List
 * GET /api/list - fetch all shows on list for certain user
 * POST /api/list/:showid - add show to user list
 * DELETE /api/list/:showid - remove show from user list