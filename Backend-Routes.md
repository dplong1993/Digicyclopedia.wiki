## Backend Routes

### **_API Endpoints_**

* _POST /login_
  * Checks the supplied username and password to authenticate the user.
* _POST /logout_
  * Logs the user's profile out of the account.

#### users

* _GET api/users/_
  * Returns all users of the application.
* _POST api/users/_
  * Creates a new user.
* _GET api/users/:id_
  * Returns a single user with the id that is provided as a parameter.
* _POST api/users/:id_
  * Updates the email or username of the user with the id that is provided as a parameter.
* *GET api/users/:id/fav_digimon*
  * Returns all the favorited digimon of the user with the id that is provided as a parameter.
* *POST api/users/:id/fav_digimon*
  * Adds a new digimon to the list of favorite digimon of the user with the id that is provided as a parameter.
* *DELETE api/users/:id/fav_digimon*
  * Removes a digimon from the list of favorite digimon of the user with the id that is provided as a parameter.
* *GET api/users/:id/fav_media*
  * Returns all the favorited media of the user with the id that is provided as a parameter.
* *POST api/users/:id/fav_media*
  * Adds a new media to the list of favorite media of the user with the id that is provided as a parameter.
* *DELETE api/users/:id/fav_media*
  * Removes a media from the list of favorite media of the user with the id that is provided as a parameter.

#### digimon

* _GET api/digimon/_
  * Returns all digimon of the application.
* _GET api/digimon/baby_
  * Returns all digimon of the application with a level of baby.
* _GET api/digimon/in-training_
  * Returns all digimon of the application with a level of in-training.
* _GET api/digimon/rookie_
  * Returns all digimon of the application with a level of rookie.
* _GET api/digimon/champion_
  * Returns all digimon of the application with a level of champion.
* _GET api/digimon/ultimate_
  * Returns all digimon of the application with a level of ultimate.
* _GET api/digimon/mega_
  * Returns all digimon of the application with a level of mega.
* _GET api/digimon/:name_
  * Returns the digimon with the name that is provided as a parameter.

#### media

* _GET api/media_
  * Returns all media of the application.
* _GET api/media/tv-show_
  * Returns all media of the application with the type tv-show.
* _GET api/media/movie_
  * Returns all media of the application with the type movie.
* _GET api/media/game_
  * Returns all media of the application with the type game.
* _GET api/media/ccg_
  * Returns all media of the application with the type ccg.
* _GET api/media/:name_
  * Returns the media with the name that is provided as a parameter.