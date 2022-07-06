# GitHub WebHooks / Event Subscriptions

* Rocket.Chat Apps enable us to add an API End Point to our application using [ApiEndPoint Abstract Class](https://github.com/RocketChat/Rocket.Chat.Apps-engine/blob/alpha/src/definition/api/ApiEndpoint.ts) which can be used to receive HTTP requests.
* In the GitHub App we have used this `ApiEndPoint` abstract class to enable an API end point which can be used to receive a `POST(HTTP)` request.
* We allow users to subscribe to different [repository events](https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads) using the [GitHub WebHooks](https://docs.github.com/en/developers/webhooks-and-events/webhooks/about-webhooks) and the payload is received on the above mentioned API end point using a POST(HTTP) request.
* As soon as a payload is received, we will match the payload's repository event to the subscribed rooms using the persisted data and send a repository event notification in the respected rooms.

## Registering an API End Point 

* We make a new class which extends `ApiEndPoint` class and register this endpoint in the Rocket.Chat Applications Extended Configuration.
* As soon as we received a payload, the [post](https://github.com/RocketChat/Rocket.Chat.Apps-engine/blob/alpha/src/definition/api/IApiEndpoint.ts#L33) method will be called, so it should contain all the logic which decides what happens with a received payload.
* GitHub app uses a [`githubWebHooks`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/endpoints/githubEndpoints.ts#L17-#L91) class to add the API end point.
* Code Snippet registering this API Endpoint in the `extendConfiguration` can be seen over [here](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/GithubApp.ts#L179-#L183).