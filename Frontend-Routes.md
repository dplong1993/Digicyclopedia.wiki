## Frontend Routes

The components will be organized as such:

* Root
  * Provider
    * App
          * NavBar
          - Main
          - Footer

The following routes will render in our App between the NavBar and Footer.

* /
  * This homepage will be accessible to anyone that visits the site.
  * Shows the Digimon Logo
  * Has a blurb about the site
  * Has a two buttons that will take you to a login page and signup page respectively.

* /
  * This homepage that will be accessible to anyone that has signed into the site.
  * This page has a list of the different things you can do on the site and instructions for how to accomplish each task.

* /login
  * This page contains a form allowing the user to enter their username and password to be authenticated.
  * There are buttons to login, login as a demo user, and to signup. The signup button will take the user to the signup page.

* /signup
  * This page will allow a user to create a new account with the application.
  * This page contains a form that allows users to enter email, username, and password for their accounts.
  * This page contains a signup button and a login button that will take the user to the login page.

* /digimon
  * This page contains a gallery view of different digimon with a heart that gives users the ability to add that digimon to their favorite list.
  * Each digimon picture is clickable and will take users to a digimon info page.
  * The gallery is set up with several filter methods allowing users to view digimon that belong to certain groups.
  * The gallery also contains a search bar that will allow users to search for a particular digimon.

* /digimon/DigimonName
  * This page will contain information about the specific digimon with the name that is in the url.
  * This page also contains links for the next and previous forms of digimon that have a next or previous form.

* /media
  * This page will render a gallery view of different media with a heart that gives users the ability to add each media to their favorite list.
  * This page has similar filter and search feature as the digimon page.

* /media/MediaName
  * This page will contain information about the specific media with the name that is in the url.

* /profile
  * This page will render the user profile for the currently logged-in user.
  * There is a user photo that appears which corresponds to a default user image that is stored in the database.
  * There is a section that shows the user's username and email and allows the user to update this information for accounts other than the demo user account.
  * There is a gallery view of the user's favorited digimon and media with filter options to show only digimon or only media.
  * There is a search feature built into the gallery view allowing users to search for a particular digimon or media.
