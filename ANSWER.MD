1. Is DELETE still idempotent?
Yes. Idempotent means that sending the same request once or many times leaves the server in the same state. It does not mean the responses must be identical. The first call removes event 2 (204), and the second finds nothing to remove, so the data does not change again (404).

2. Who blocks the response, and why can curl read it?
The browser blocks it. Ports 5173 and 3000 are different origins, so the browser only lets the Vue JavaScript read the response if the API sends an Access-Control-Allow-Origin header for that origin. The server still receives and answers the request, but the browser refuses to hand the answer to the script. curl is not a browser and has no same-origin policy, so it prints the response anyway.

3. Who creates EventsService, when, and how many?
Nest's dependency-injection container creates it. EventsModule lists it in providers, and Nest builds it when the application starts and passes it to the EventsController constructor. By default it is a singleton, so exactly one instance exists, and BookingsService gets the same one because EventsModule exports it.

4. Which line refuses booked: 50, and what happens without it?
forbidNonWhitelisted: true in src/setup.ts. booked has no decorator in CreateEventDto, so it isn't whitelisted, and with this option the pipe answers 400 "property booked should not exist". Without it, whitelist: true silently strips booked. The event is then created with booked: 0, because the service sets that value itself.

5. Why is the seat rule in BookingsService?
It is a business rule, and the service is where the rules and data live. A Vue form can be bypassed by anyone using curl or another client, so the server must always check. A rule in the controller wouldn't apply when something else calls the service, such as a test or another module. In the service, the seat check and the update of booked happen together in one step.