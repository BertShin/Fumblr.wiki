# React/Redux Component Hierarchy

* Root
  * App
    * Mainpage
      * SessionFormContainer
        * SessionForm
      * PostFormContainer
        * PostForm
      * FeedIndexContainer
        * FeedIndex
        * FeedIndexItem
      * UserProfileContainer
        * UserProfile
      * RealTimeScoreContainer
      * NavBarContainter
        * NavBar
          * SearchContainer
            * RecommendedUsers
            * PostSearch/UserSearch(dynamic search)
        * Various Links // LinkedIn/GitHub

***
# SessionFormContainer

* SessionFormContainer
  * SessionForm
    * State: errors
    * Route: path="/#/signup"
    * Route: path="/#/login"

***

# PostFormContainer

* PostFormContainer
  * PostForm
    * State: post / errors
    * Route: path="/#/dashboard/user/:user_id/post"

***

# FeedIndexContainer

* FeedIndexContainer
  * FeedIndex
  * FeedIndexItem
    * State: posts
    * Route: path="/#/dashboard"

***

# UserProfileContainer

* UserProfileContainer
  * UserProfile
    * State: User Information / Their Posts
    * Route: path="/#/dashboard/user/:user_id"

***

# RealTimeScoresContainer

* RealTimeScoresContainer
  * RealTimeScores
    * State: Basketball/Baseball/FootBall/Soccer/Tennis/Golf Scores for the day.
    * Route: path="/#/dashboard"
    * Making my own data first. Once live, taking advantage of a 90 day free trial of sports score API

***

# NavBar

* NavBarContainer
  * NavBar
    * SearchContainer
      * UserSearch/PostSearch
      * RecommendedUsers
        * State: users, posts
  * Various Links (including Git/LinkedIn)
    * Route: path="/#/dashboard"







