## Draft API

**NOTE: This page is out of date. For the latest information on the API, see ticket #4 and [the code](source:trunk/opentripplanner-api-webapp). This page will be updated shortly.**



*Questions*

 * Should this be a GET or a POST? Semantically it's a GET but it's more convenient to be able to POST a JSON dictionary.

 * What should constitute a `location_identifier`?

 * Should there be an option to return multiple routes? If so, should all information (e.g., the narrative, geometry, etc) be returned at once for all routes? If not, how should this be handled?

 * How to handle multiple languages (English, Spanish, etc)?

 * How to handle calls from mobile clients which may only want text-based instructions

### get_trip

*Input:* (`origin`, `destination`, `TravelOptions`, `ReturnOptions`)



 * `origin`/`destination`:

    (lat,lng) -or- `location_identifier`

 * `location_identifier`:

    (`location_namespace`, `external_id`)



    *Example: (trimet_stops, 2231)*



 * `TravelOptions` is a dict containing a number of options. For example:

 * transfer penalty

 * walking speed

 * walking reluctance

 * hill climbing reluctance

 * departure/arrival time

 * maximum walking distance



 * `ReturnOptions` is a dict containing a number of options:

 * geometry encoding style

 * return geometry?

 * return elevation profile?

 * return narrative?



*Output:* `(narrative, geometry, elevation_profile, totals, performance)`



 * `narrative`:

    list of `narrative_items`

 * `narrative_item`:

    (what, when, where)



   *Example: ("Board the #11", "12:35pm", ("Santana and 15th", (-122.35, 47.23)))*

 * `geometry`:

    list of (`geometry_segment`)

 * `geometry_segment`:

    (`segment_id`, `segment_mode`, `encoding, geometry`)



    *Example: (1, "bus", "glineencode", json_of_encoded_object)*



    When encoded, geometry could be anything that the client that specified the encoding wants. "glineencode" returns two strings; one with encoded geometry and another specifying the precision of each point at different zoom levels. A client requesting "plain" encoding could simply receive a JSON list of (lat,lng) points.

 * `elevation_profile`: list of (`elevation_profile_segment`)

 * elevation_profile_segment: (`geometry_seg_id`, `encoding, profile`)

    *Example: (1, "plain", "[[0,10]([0,10), [10,10](10,10), [20,5](20,5)]")*

 * `totals`:

    (`total_trip_time_elapsed`, `total_trip_distance`), etc

 * `performance`:

    (`route_query_time`, `geometry_get_time`), etc.