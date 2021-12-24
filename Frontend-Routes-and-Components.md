## Organization for Frontend Components:
* Root
     * App
          * `NavSidebar`
               * `NavLinks`
               * `CurrentUserDesc`
          * [Main Component]
          * `Rightbar`

## If not logged in:
* `/`
     * `SplashContent`
* `/login`
     * `LoginForm`

## Either:
* `/discover`
     * `SongsIndex`
          * `SongIndexItem`
* `/users/:userId`
     * `ProfileBanner`
     * `UserInfo`
     * `Profile Tabs`
          * `SongsIndex`
               * `SongsIndexItem`
* `/comments/:commentId`
     * `CommentsIndex`
          * `CommentIndexItem`

## If logged in:
* `/`(exact)
     * Redirects to `/home`
* `/home`
     * `SongForm`
     * `SongsIndex`
          * `SongIndexItem`

## Modals
* Sign Up


     
