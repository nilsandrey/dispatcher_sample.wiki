	- API doc generated with Insomnia is included on the same API, in a nested path /doc. It's only to make this demo easier to digest, in a production system should be included on a separate internal website. The docs contain code samples to call each method with different client environments.
	- The JSON Response is JsonAPI standard compliant (except for minor details to simplify coding. e.g. In data collections, the standard dictates the attribute type should be present, but I'm simplifying the rendering passing the ActiveRecord objects. Using a reusable ERB view, this can be solved with a bit more wiring).
	- Created API Method to list drones (all no matter the state), in addition to the originally requested (as can be seen on the API-docs) to list available to load. Either list can be used to get the drone id and use the methods to change the state.
	- Created additional methods to make it easier for the state changes:
		○ ready (to change to LOADED)
		○ go (to change to DELIVERING)
	- Created an additional entity called Cargo registering the amount of each medication in a given journey of a drone, with the active state (on/off), and can be used as a task log. Every loading or loaded drone has one active cargo.
	- Serial number of a Drone is unique.
	- weight limit designed as decimal (e.g. 200.5)
	- The medication model is like a generic medicine (500gr Tylenol bottle). So, what's loaded into drones is the quantity of each medication registered.
	- The image of a medication is assumed as an URL. An implementation with a blob field or active storage to an external cloud provider can be implemented on request.
	- The API isn't protected by auth for simplification. By assigning me one extra day on the task I can include a basic token-based one. In 3 days, I can include Auth0.com based authentication/authorization.
	- Ignored the limit of 10 drones for the demo implemented.
	- Project is loaded with 2 or 3 drones.
	- Initial data of a stock of random medications are loaded.
		○ More medications can be added using instructions on the wiki.
	

## Still working in progress

	- See notes below for simulations. After 20 seconds, DELIVERING drones will pass to DELIVERED, after 20 more to RETURNING, after 20 more to IDLE. 

	- For simulating flying conditions with simplifications I assumed/provided:_
		- The time to destination is a constant per unit of weight._
		- While flying can't be asked to return or loaded. Current restriction._
		- Battery drain 5% each change of state. (Simplification)_
		- Simulated that drone automatically returns to base with no cargo. Passed in 20-sec intervals through RETURNING and IDLE states respectively.
		- Drone recharge to 100% after 20sec in IDLE.
	- In addition to the requested periodic task to check battery levels and logs I make a periodic task to update the state according to a simulation.
