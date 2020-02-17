### Does our proposed "mushup" seem feasible?

Yes, the proposed mushup can be implemented using the Environment Canada Weather Service and the Google Maps API.
The Google Maps API needs an API key which can be obtained by creating a project on Google Cloud Console. A call to Environment Canada API returns the weather data that can be superimposed on the map and can be activated on Location click.

***

### Briefly describe the key pieces of functionality that we'd need in the final product

The following functionalities will be needed for the product:

1. Google Maps API Key.

1. API service to get the Weather Data (Environment Canada or any other)

1. GeoCoding API service to get the city coordinates from city name.

1. List of Cities

1. Assuming the Weather Data Service is Environment Canada, city codes are also required according to which Environment Canada identifies the cities.

1. For the purpose of this mushup, the city codes are obtained from Environment Canada website but an API service would be required to get this information.

***

### Briefly describe the tools, technologies and platforms that you plan on using for your proof of concept.

* The Proof of Concept can be implemented using HTML and JavaScript. Some supporting libraries like Axios and Bootstrap would be required to make the API calls and page styling respectively.

* HTML - Needed to design a basic webpage.

* JavaScript - Needed to assign the functionality on that webpage like click events and API calls.

***

### Would the tools, technologies and platforms that you would use for your proof of concept be appropriate to use in production? What limitations might they have?

* Only plain HTML and JavaScript will not be enough to implement the Proof of Concept in production.

* The JavaScript will be dependent on the front-end framework used in production. Also, instead of Axios, some other libraries might be already present for API calls.

* Also, a server would be needed to provide dynamic functionality. The server would store the list of locations to be displayed on the map and all the other location related details.

* A feature would also be required where user can add/remove a location from the map.

* **Limitations**: Vanilla JavaScript might be inconsistent in its integration with other front end framework. So it is better to implement the feature according to the framework in production. 

***

### Briefly describe how you would evaluate each "key piece of functionality" above.

* Google Maps API Key: This is the most basic piece of functionality required to start the development.

* GeoCoding API: Since the map coordinates of every city cannot be known at the beginning or stored in a database, an external API would be required to get this information. So this API is an important component.

* List of Cities: This is one of the most important components. Without this list, nothing can be displayed on the map.

* City Codes: If Environment Canada API service is used, the city codes would be needed because the API call to Environment Canada requires city codes as one of the parameters. The advantage of using this service is that it returns an _iFrame_ content which can be directly used on the UI. However, if getting the city codes is not feasible then another API service would be required to get the weather data based on the latitude and longitude of the city and then the display content needs to be created.

***

### Estimate how far you think you could get in your proof of concept in the allotted time.

An extremely basic version of the POC can be implemented with a fixed cities to demonstrate the working of the feature. 