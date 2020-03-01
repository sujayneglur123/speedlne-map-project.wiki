### What architecture and design changes would you make for the project to move from prototype to production?

* The prototype needs to be enhanced to be moved to production. There are plenty of third-party services that will be used within the functionality. 

* Since we are relying on third-party API for geocoding, weather and map embedding, it is important to consider the fallback option in case of failure of any of the mentioned APIs. It is important to analyze the use of a free or a paid API service. This would depend on how critical the functionality is to the business. If the use of this module is extremely critical, it would worth considering a paid API service that provides high availability.

* Assuming that the user will define the locations that would be displayed on the map, it would be beneficial to store the location along with other location data in the database. The latitude and longitude of a city do not change so these can be stored in the database after the geocoding api returns the result. For subsequent uses, the location coordinates can be obtained from the database instead of connecting to the geocoding service. This would reduce the external dependency of the application to some extent. 

* Also, if a live update of weather is required, then the api service which provides a WebSocket connection can also be considered. Two options can be explored - Creating a WebSocket connection with the backend which will poll the weather api or if a weather api directly provides a WebSocket it can also be used.



