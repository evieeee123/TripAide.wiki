```node
{
entities: {
    users: {
        4: {
            id: 4,
            name: 'Timmy',
            email: 'timmy@gmail.com'
        }
    },
    cities: {
        1: {
            id: 2,
            cityname: 'San Francisco',
            title: 'A galaxy of vibrant neighborhoods connected by cable cars',
            description: 'San Francisco has a personality as big and bold as the Golden Gate Bridge, but that personality changes neighborhood to neighborhood.',
            doDescription: 'Places to see, ways to wander, and signature experiences that define San Francisco.',
            stayDescription: 'A mix of the charming, iconic, and modern.',
            eatDescription: 'Quintessential San Francisco restaurants, bars, and beyond.'
        }
    },
    spots: {
        1: {
            id: 1,
            spotname: 'Alcatraz Island',
            time: '10am-5pm',
            description: "Park rangers conduct tours by recounting the prison's thrilling history along with intriguing anecdotes about Al Capone and other legendary figures that made a 'home' here.",
            duratuin: '2-3 hours',
            longtitude: -122,
            latitude: 35,
            cityId: 2
        },
        2: {
            id: 1,
            spotname: 'California Academy of Sciences',
            time: '10am-5pm',
            description: "The world’s only aquarium-planetarium-rainforest-living museum.",
            duratuin: 'more than 3 hours',
            longtitude: -122,
            latitude: 35,
            cityId: 2
        }
    },
    hotels: {
        2: {
            id: 2,
            hotelname: 'Argonaut Hotel',
            hotelInfoBody: 'Located in the heart of San Francisco's Fisherman's Wharf, Argonaut Hotel exudes the true essence of a boutique hotel.',
            propertyAmenities: 'valetparket Free WIFI Babysitting',
            roomFeature: 'AC Desk TV Walk-in shower',
            longtitude: -200,
            latitude: 40,
            cityId: 2
        }
    },
    restaurants: {
        6: {
            id: 6,
            restaurantname: 'Fog Harbor Fish House',
            restaurantTime: '11:00 AM - 10:00 PM',
            restaurantInfoBody: 'It has been said that "no visit to San Francisco is complete without a meal at Fog Harbor Fish House!"',
            price: '$15 - $40',
            cuisines: 'American, Seafood, Soups',
            specialDiets: 'Vegetarian Friendly, Vegan Options, Gluten Free Options',
            meals: 'Drinks, Lunch, Dinner',
            longtitude: -100,
            latitude: 10,
            cityId: 2
        }
    },
    reviews: {
        10: {
            id: 10,
            authorId: 4,
            doId: 2,
            reviewTitle: 'Always fascinating, and chilling',
            reviewBody: 'The boat ride to the island was nice. There are a variety of boats … some older and some new, and you randomly get whatever boat shows up.'
        },
        11: {
            id: 11,
            authorId: 4,
            eatId: 6,
            reviewTitle: 'Great food and friendly and professional staff',
            reviewBody: 'Had a great lunch here. Friendly and professional staff. Nice fresh oysters, and great clam pasta. Can be busy but you can book online easily.'
        }
    },
    photos: {
        2: {
            id: 2,
            eatId: 6
        }
    }
},
ui: {
    modal: true / false
},
errors: {
    session: ["Incorrect username or password."],
    user: ["Password length minimum 6 characters"]
},
session: { currUserId: 11 }
}
```