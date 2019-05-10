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
* `/users/:id`
  * `ProfileComponent`
  * `SongIndex`
    * `SongIndexItem`
* `/songs/:id`
  * `SongProfileComponent`
  * `CommentIndex`
    * `CommentIndexItem`
* `/songs/upload`
  * `UploadForm`