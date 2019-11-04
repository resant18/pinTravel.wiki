Our components are organized as follows:

`Root`
* `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

**When not logged in:**

* **`/`**
    * `FormContainer`
        * `Splash`
        * `SessionForm (sign_up)`
* **`/login`**
    * `FormContainer`
        * `Splash`
        * `SessionForm (log_in)`

* **`/signup`**
    * `FormContainer`
        * `Splash`
        * `SessionForm (sign_up)`


**When logged in:**
 * `UserProfileContainer`
        * `UserProfileHeaderWrapper`
            * `Toolbar`
            * `UserProfileBio`

**When logged in and not logged in:**
* **`/`**
    * `IdeasFeed`
        * `IdeaIndex`
            * `IdeaIndexItem`

* **`/users/user_id`**
    * `UserProfileContainer`
        * `UserProfileHeaderWrapper`
            * `Toolbar`
            * `UserProfileBio`
            * `TabList`
            * `BoardIndex`
                * `BoardIndexItem`

* **`users/user_id/pins`**
    * `UserProfileContainer`
        * `UserProfileHeaderWrapper`
            * `Toolbar`
            * `UserProfileBio`
            * `TabList`
            * `PinIndex`
                * `PinIndexItem`

* **`/users/user_id/board_name`**
    * `UserProfileContainer`
        * `UserProfileHeaderWrapper`
            * `Toolbar`
            * `UserProfileBio`
            * `TabList`
            * `BoardContainer`
                * `BoardHeader`
                    * `PinIndex`
                        * `PinIndexItem`
        * `MapContainer`
            * `Map`

* **`/pin/:id`**
    * `PinFormContainer`
        * `PinFormDetail`
            * `PinFormHeader`
            * `PinForm`
    * `MapContainer`
        * `Map`
    * `RelatedPinsContainer`
        * `RelatedPinsIndex`
            * `RelatedPinsItem`

