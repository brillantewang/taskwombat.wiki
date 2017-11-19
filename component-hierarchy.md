# React Component Hierarchy
## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
## NavBar
* `NavBar`
  * Components
    * `Logo`
    * `SessionButtonsContainer` and `SessionButtons`
      * State: `session`

**Note**: All other components are rendered inside of `MainPage`
## SplashPage
* `SplashPage`
  * `SplashHead`
    * `SplashHeadButton`
    * `TaskSearch`
  * `SplashBody`
    * `SplashBodyItem`
  * `Footer`
    * `FooterNav`