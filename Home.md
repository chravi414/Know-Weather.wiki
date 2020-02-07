Welcome to the Know-Weather wiki!

The user can know the weather information by providing the location name.

Once the user provides the location name, we will fetch the coordinates of the location using MapBox API and provide the coordinates to the Dark Sky API, which provides the Weather Information.

Below are the sample API's we used.

MapBox API : To get the coordinates of the location name.

https://api.mapbox.com/geocoding/v5/mapbox.places/Los%20Angeles.json?access_token=access_token"

Darksky API : To get the weather information based on the latitude and longitude.

https://api.darksky.net/forecast/<access_key>/37.8267,-122.4233

![Weather-app](https://user-images.githubusercontent.com/47814502/74064285-f8309e00-49b7-11ea-86d1-332dc84dff6c.png)
