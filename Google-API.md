**Google API tool** is an implementation of Google API in .NET.

### Currently supported APIs:
  - [Google Maps Web Service](https://developers.google.com/maps/documentation/#web-service-apis):
    - [Distance Matrix](https://developers.google.com/maps/documentation/distance-matrix/start) - Travel time and distance for multiple destinations.
    - [Geocoding](https://developers.google.com/maps/documentation/geocoding/start) - Convert between addresses and geographic coordinates.

---

### Examples

Getting the **travel time** and **distance (in meters)** for driving from Paris to Berlin, avoiding highways:

```C#
using GM.Tools.Google.API;
using GM.Tools.Google.API.Maps.DistanceMatrix;

var googleApiClient = new GoogleAPIClient("MyGoogleApiKey");

var result = googleApiClient.Maps.DistanceMatrix.Get(
    "Paris, France", // from Paris ...
    "Berlin, Germany", // ... to Berlin
    TransitMode.driving, // transit mode: driving
    Restriction.highways); // avoid: highways (this parameter is optional)

// check the result
if(result.Status != DistanceMatrixStatusCode.OK) {
    throw new Exception($"Status code: {result.Status.ToString()}, Message: {result.ErrorMessage}");
}

int distance = result.Distance; // distance in meters
TimeSpan duration = result.Duration; // travel duration
```