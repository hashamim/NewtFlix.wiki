Root Renders App 
* **App** 
  * **Browse:** "/browse"
    * **NavBar**
    * **(main content here)**
  * **login:** "/login"
  * **signup:** "/signup"
    * **planform:** "signup/planform"
      * **registration:** "signup/planform/registration"
        * **regform:** "signup/planform/registration/regform"

### Main Content routes
* "/browse"
  * splash page, shows various genres rows as well as a half screen trailer
* "/watch/:show_id"
  * fullscreen video player for show with id: :show_id
* "/browse/genre/:genreId"
  * lists all shows pertaining to genre with :genreId
* "/browse/my-list"
  * lists all shows in user list
* "/search?q=[query_string]
  * shows all shows matching query in query_string

*** Note: the added signup routes are purely an attempt to replicate the actual routes of the Netflix website and are bonus for the project *** 