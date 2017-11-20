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
      * `TaskDropdown`
  * `SplashBody`
    * `SplashBodyItem`
  * `Footer`
    * `FooterNav`
## LoginPage
* `LoginPage`
  * `LoginForm`
    * `Logo`
## SignupPage
* `SignupPage`
  * `SignupForm`
    * `Logo`
## Dashboard
* `Dashboard`
  * `TaskSearch`
    * `TaskDropdown`
  * `TasksIndex`
    * `TaskItem`
  * `Footer`
    * `FooterNav`
## TaskForm
* `TaskForm`
  * `TaskLocationForm`
  * `TaskDescriptionForm`
## PickTaskerForm
* `PickTaskerForm`
  * `DateAndTimeForm`
    * `DateSelect`
    * `TimeSearch`
    * `TimesDropdown`
  * `TaskersIndex`
    * `TaskerItem`
## ConfirmationForm
* `ConfirmationForm`
  * `ConfirmationItem`

