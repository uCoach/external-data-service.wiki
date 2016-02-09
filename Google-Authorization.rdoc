====Get Google Authorization URL
Returns the Google authorization URL to redirect the user to
*Request: GET /google-fit/authorization/user/{userId}
*Produces: application/json
*Requires Authorization: Yes
*Response:
    {
      "status": 200,
      "location": "http://google-authorization-url"
    }


====Google Authorization callback
The callback URL where Google will redirect the user to after authorization.
It perform exchanges of tokens with Google and stores them in the internal database.
After that it redirect the user to success/failure page
*Request: GET /google-fit/authorization
*Produces: text/html
*Requires Authorization: Yes
