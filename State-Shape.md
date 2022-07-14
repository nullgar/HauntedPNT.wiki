# Working State Shape

```store = {
    session: {},
    location: {
        locationId: {
            locationData,
            images: {ImageData}
        },
        optionalOrderedList: []
    },
    Reviews: {
        reviewsId: {
            reviewsData,
            user: {userData of user that wrote review}.
            location: {locationData for the reviews}
        },
        optionalOrderedList: []
    }
}

*This is a work in progress