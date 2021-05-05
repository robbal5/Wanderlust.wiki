```js
{
    entities: {
        // Same info is available for current user as is for viewing another user's owned property
        users: {
            1: {
                id: 1,
                email: "rbalistreri5@gmail.com",
                name: "Robby Balistreri"
            },

            2: {
                id: 2,
                email: "spencer.robbins@aol.com",
                name: "Spencer Robbins"
            }
        },

        properties: {
            1: {
                id: 1,
                address_id: 12,
                name: "Colliers Reserve",
                description: "Beautiful Naples Villa",
                numberOfGuests: 6,
                numberOfBedrooms: 3,
                numberOfBeds: 4,
                numberOfBaths: 3,
                entireHome: true,
                enhancedClean: true,
                selfCheckIn: false,
                price: 200,
            },

            2: {
                id: 2,
                address_id: 14,
                name: "Rusty's Corner",
                description: "Homely Toledo apartment room",
                numberOfGuests: 2,
                numberOfBedrooms: 1,
                numberOfBeds: 1,
                numberOfBaths: 1,
                entireHome: false,
                enhancedClean: false,
                selfCheckIn: true,
                price: 48,
            }
        },
        
        amenities: {
            1: {
                id: 1,
                name: "Wifi",
                icon: "path/internet.png",
            },

            2: {
                id: 2,
                name: "Dryer"
                icon: "path/dryer.png",
            },

            3: {
                id: 3,
                name: "Kitchen",
                icon: "path/kitchen.png",
            },

            4: {
                id: 4,
                name: "TV",
                icon: "path/television.png",
            }
        },

        propertyAmenities: {
            1: {
                id: 1,
                propertyId: 1,
                amenityId: 1,
            },

            2: {
                id: 2,
                propertyId: 1,
                amenityId: 2,
            },

            3: {
                id: 3,
                propertyId: 1,
                amenityId: 4,
            },

            4: {
                id: 4,
                propertyId: 2,
                amenityId: 2,
            },

        },

        reservations: {
            1: {
                id: 1,
                propertyId: 2,
                userId: 1,
                startDate: 7/4/2021,
                endDate: 7/7/2021,
                duration: 4 //derived using the start and end dates
            }
        },

        cities: {
            1: {
                id: 1,
                name: "Chicago",
                stateId: 26
            },

            2: {
                id: 2,
                name: "New York",
                stateId: 14,
            },

            3: {
                id: 3,
                name: "San Francisco",
                stateId: 7,
            }
        },

        states: {
            7: {
                id: 7,
                name: "California",
            },

            14: {
                id: 14,
                name: "New York",
            },

            26: {
                id: 26,
                name: "Illinois"
            },
        },

        addresses: {
            1: {
                id: 1,
                cityId: 1,
                stateId: 26,
                streetAddress: "3434 W Palmer Ave.",
                zipCode: 42353,
                latitude: -232.2345235,
                longitude: 456.2343211
            },
            4: {
                id: 4,
                cityId: 2,
                stateId: 14,
                streetAddress: "808 Barrington Ct.",
                zipCode: 92300,
                latitude: -342.2354435,
                longitude: 506.3209194
            },
        },

        photos: {
            1: {
                id: 1,
                propertyId: 1,
                url: "somepath.png",
                profilePicture: true,
            },

            8: {
                id: 8,
                propertyId: 1,
                url: "someotherpath.png",
                profilePicture: false,
            },

        },

        reviews: {
            1: {
                id: 1,
                propertyId: 1,
                userId: 2,
                review: "Great place, loved the rooms!",
                rating: 5,
                review_date: 4/15/21
            },

            2: {
                id: 2,
                propertyId: 1,
                userId: 1,
                review: "Really enjoyed the restaurants nearby.",
                rating: 5,
                review_date: 2/4/21
            },

        },

    },

    ui: {
        modal: "signup", //empty string if no modal is up
        loading: false,
    },

    session: {
        currentUserId: 1,
        recentPropertyViewIds: [1,2,3],
        recentCitySearchIds: [7,13,4]


    },

    errors: {
        login: ["Entered email and/or password do not match our records, please try again."],
        reservationCreate: ["The selected dates have already been reserved for this location."],
        citySearch: ["Entered city is not valid, please try again"]

    }

}

```