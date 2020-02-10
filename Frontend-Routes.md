## Frontend Routes
The components are organized as follows:
* Root
  * App
    * NavBar
    * Main Component
    * Footer

The following routes, defined in App, will render components between `NavBar` and `Footer`.

| Routes        | Rendered Component           |
| :------------- | :------------- |
| `/` | `Greeting`, `SpotIndex`      |
| `/spots/:spotId` | `SpotDetail`, `ReviewIndex`, `BookingForm`      |
| `/bookings` | `BookingsIndex`    |
| `/search/results` | `SearchResultsIndex`, `SearchResultsIndexItem`, `Map`      |
