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
Route: `/#/`
* `SplashPage`
  * `SplashHead`
    * `SplashHeadButton`
    * `TaskSearch`
      * `TaskDropdownContainer` and `TaskDropdown` (state: tasks)
  * `SplashBody`
    * `SplashBodyItem`
  * `Footer`
    * `FooterNav`
## LoginPage
Route: `/#/login`
* `LoginPage`
  * `LoginFormContainer` and `LoginForm` (state: errors.login)
    * `Logo`
## SignupPage
Route: `/#/signup`
* `SignupPage`
  * `SignupForm`
    * `Logo`
## Dashboard
Route: `/#/dashboard`
* `Dashboard`
  * `TaskSearch`
    * `TaskDropdownContainer` and `TasksDropdown` (state: tasks)
  * `TasksIndexContainer` and `TasksIndex` (state: tasks)
    * `TaskItem`
  * `Footer`
    * `FooterNav`
## TaskForm
Route: `/#/task_details`
* `TaskForm`
  * `TaskLocationForm`
  * `TaskDescriptionForm`
## PickTaskerForm
Route: `/#/pick_tasker`
* `PickTaskerForm`
  * `DateAndTimeForm`
    * `DateSelect`
    * `TimeSearch`
    * `TimesDropdown`
  * `TaskersIndexContainer` and `TaskersIndex` (state: taskers)
    * `TaskerItem`
## ConfirmationForm
Route: `/#/confirm`
* `ConfirmationForm`
  * `ConfirmationItem`