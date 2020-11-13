* ~~Ian starts a slack workspace to share~~
* 3 routes:  / for initialization  /home for HomeComponent  /search for SearchComponent /status  StatusComponent.  
    * ~~Hai to set up skeleton.~~
    * Ian - HomeComponent
    * Ankita - StatusComponent
* ~~if going to '**' should go to home component.~~ 
    * ~~At app component, if the user has the address and password parameter, store values, test by retrieving status.~~ 
        * ~~Redirect to /status if successful~~
        * ~~Redirect to /home to prompt for info~~
    * At home, 
        * if not initialized show fields enter username and password.  
            * When they submit, validate.  If successful, go to /status or stay at home?
        * If initialized, show QR code
    * ~~Hai - initialization and routes~~
* Hai to look into indexing and searching with flexsearch.js
   * https://github.com/nextapps-de/flexsearch