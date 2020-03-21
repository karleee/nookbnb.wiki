## Frontend Routes
The components are organized as follows:
* Root
  * App
    * NavBar
    * Main Component

The following routes, defined in App, will render components after the `NavBar`.

| Routes        | Rendered Component           |
| :------------- | :------------- |
| `/` | `Greeting`, `SpotIndex`      |
| `/spots/:spotId` | `SpotDetail`, `ReviewIndex`, `BookingForm`      |
| `/bookings` | `BookingsIndex`    |
| `/search/results` | `SearchResultsIndex`, `SearchResultsIndexItem`, `Map`      |
