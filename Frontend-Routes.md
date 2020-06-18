### Components

* `Root`
  * `App`
      * `NavBar`
      * `Main Component`
***
### Routes

* `/`
   * `Splash`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/mainFeed`
   * `VideoIndex`
      * `VideoIndexItem`
* `/users/:userId`
   * `ProfileComponent`
   * `VideoIndex`
       * `VideoIndexItem`
* `/videos/:videoId`
   * `VideoShow`
       * `CommentIndex`
          * `CommentIndexItem`
