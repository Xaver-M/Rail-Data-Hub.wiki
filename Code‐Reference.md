<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Code Reference</h1>
<p>Overview of all methods across the codebase.</p>
<hr>
<h2>config/routes.py</h2>

Name | Type | Description
-- | -- | --
Station | Dataclass | Represents a train station with all operator-specific IDs
Route | Dataclass | Represents a route between two stations with operators and route_id
get_routes_for_operator(operator) | Function | Returns all routes served by a given operator (e.g. "flixtrain", "ouigo")
get_routes_with_competition() | Function | Returns all routes with at least 2 competing operators
ROUTES | Constant | List of all 16 defined competition routes
BOOKING_HORIZONS | Constant | List of 15 booking horizons in days: [1,2,3,4,5,6,7,10,14,21,30,45,60,90]

</body></html><!--EndFragment-->
</body>
</html>