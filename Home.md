The External Data Service is a wrapper for external data sources APIs.

The only external source implemented so far is Google-Fit API. In order to integrate that we need to make the user authorize uCoach application to access its data offline. To do so we need to use OAuth2 (Google authorization API).

Once the user has authorized the application we store its google access and refresh tokens in our database (through direct SOAP calls to the external-data-service). After that we can call Google-Fit API (using the user access token) to get data about the user: steps, distance, calories.

Follows a list of endpoints provided by this service