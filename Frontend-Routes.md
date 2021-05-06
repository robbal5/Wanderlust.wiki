## Organization for Frontend Components
* Root
   * App
       * `NavHeader`
           * `Search`
           * `UserPanel`
       * [Main Component]
       * `Footer`

Note: Navigation paths for logged in vs non logged in users do not differ for the pages being replicated in this clone (home page, search page, property detail page). The main differences are in button availability (i.e. create review) or accessible content (i.e. values for the user dropdown in the header). Right now, I plan on having the routes be the same for both. The access, content, and modals will differ based on logged in status. Please let me know if this is an incorrect interpretation or if you would like to discuss further.

## Either:

* `/`
    * `IntroPane`
    * `HomeResources`
         * `ExploreNearbyIndex`
             * `ExploreNearbyItem`
         * `LiveAnywhereSection`
         * `DiscoverExperiences`

* `/search`
   * `PropertiesPane`
       * `PropertiesPaneHeader`
       * `PropertiesIndex`
           * `PropertiesIndexItem`
                * `PropertiesImage`
                * `PropertiesIntro`
  * `Map` Note: I'm not sure how to delineate the components required for a Google Maps API. This is an area I will continue to need to flush 
               out.

* `/property/:property_id`
     * `PropertyHeader`
     * `PropertyPhotos`
     * `PropertyDetails`
          * `PropertyMains` Note: Includes details like bedroom #'s, guest #'s, Entire home, etc.
          * `PropertyAmenitiesIndex`
              * `PropertyAmenitiesIndexItem`
          * `PropertyReviewsIndex`
              * `PropertyReviewsIndexItem`
          * `Location` Note: Similar to above comment on components related to Google Maps API
     * `PropertyReservation`

* `/trips` Note: Displays current user's existing reservations
    * `TripsIndex`
         * `TripsIndexItem`









## Modals
* Sign up
* Log in
* Create Review
* Photos (Bonus)