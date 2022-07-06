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

## Event Subscription and Persistence

* We can subscribe to GitHub WebHook Events by using the [GitHub WebHooks REST APIs](https://docs.github.com/en/rest/webhooks/repos).
* All the functions which are needed to create, update or delete a WebHook can be found in the [`githubSDK`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/helpers/githubSDK.ts).   
* Whenever we create a subscription using the [createSubscription](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/helpers/githubSDK.ts#L73-#L88) method provided by the SDK, we must persist the data which can link the hook to the room in the Rocket.Chat apps persistent storage.
* Hence, whenever a hook is created, we create a [`Subscription`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/persistance/subscriptions.ts) object and use the [`createSubscription`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/persistance/subscriptions.ts#L19-#L66) method to save the WebHooks data inside the Applications persistent storage in the form of objects which extend [`ISubscription`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/definitions/subscription.ts) interface. This is internally done by the `Subscription` class by making use of  using the `RocketChatAssociationRecords`.

## Edge Cases with WebHook

* A user can only create a unique WebHook for a specific callback URI. Hence, if we want to subscribe to the same repository events in multiple channels, we cannot just create another hook with the exact events and the exact Endpoint URI. This will lead to an error.
* Similarly if `channel1` wants to subscribe to events A,B,C of a repository and `channel2` wants to subscribe to events B,C,D , there will be an overlap of events due to the same call back URI, leading to a server error.
* Solution :
  * We make a single WebHook and Persist the data in the applications storage.
  * Whenever we want to subscribe to an event, we will first check all the current repository subscriptions of the server using [`getSubscriptionsByRepo`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/persistance/subscriptions.ts#L208-#L237).
  * If a no subscriptions exits, we will just create a new subscription using  [`createSubscription`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/helpers/githubSDK.ts#L73-#L88).
  * If a subscription exists, we will store the `webHookId` and store all the unique subscriptions made to the repository by different rooms.
  * If our events already exists in the previously subscribed events, we will just store Subscriptions in the Persistent Storage using [`createSubscription`](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/persistance/subscriptions.ts#L19-#L66) method and use the webHookId of the existing hook. This will map the already repository subscription event to our room and when a payload is received, our room will also be in the list of subscribed room and receive notifications. This enables us to use the same WebHook to send notifications to multiple rooms instead of creating a new hook each time.
  * The code for the above mentioned solution can be found [here](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/handlers/ExecuteViewSubmitHandler.ts#L51-#L90).
  * Similar Logic can be used for deleting subscriptions as well. The code for unsubscribing can be found over [here](https://github.com/samad-yar-khan/Apps.Github22/blob/webhooks/github/handlers/ExecuteBlockActionHandler.ts#L143-#L169).


   
