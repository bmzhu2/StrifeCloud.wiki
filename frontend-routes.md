# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `MusicPlayer`

The following routes, defined in `App`, will render components between `NavBar` and `MusicPlayer`.


* `/`
  * `Splash`
    * `HeroImage`
    * `TrendingList`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:id`
  * `ProfileComponent`
  * `SongIndex`
    * `SongIndexItem`
* `/songs/:id`
  * `SongProfileComponent`
  * `CommentIndex`
    * `CommentIndexItem`
* `/songs/new`
  * `SongForm`
* `/songs/edit`
  * `SongForm`
* `/songs/:song_id/comments/new`
  * `CommentForm`
* `/songs/:song_id/comments/edit`
  * `CommentForm`