====Get Google-Fit Counters
* Request: GET /google-fit/counters/user/{userId}
* Produces: application/json
* Requires Authorization: Yes
* Response:
	  {
	    "status": 200,
	    "distance": {
	      "yesterday": "687.4663248062134",
	      "today": "",
	      "last-month": "99681.34694005176",
	      "last-week": "15852.399790853262"
	    },
	    "calories": {
	      "yesterday": "1235.7101938128471",
	      "today": "",
	      "last-month": "46906.68466388149",
	      "last-week": "9442.693891773"
	    },
	    "steps": {
	      "yesterday": "1156",
	      "today": "",
	      "last-month": "195590",
	      "last-week": "29813"
	    }
	  }
