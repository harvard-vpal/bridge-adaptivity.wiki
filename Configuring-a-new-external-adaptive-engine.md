Open the bridge admin interface ({host}/admin).

Go to Module > Engines > Add engine.

Fill out the fields:
* Engine: The type of engine that you are configuring. The engine types are populated based on available engine adapters that are implemented in [`bridge_adaptivity/module/engines`](https://github.com/harvard-vpal/bridge-adaptivity/tree/master/bridge_adaptivity/module/engines).
* Engine name: label for the engine instance to help you identify it later
* Host: Engine host (e.g. `https://example-engine.com`)
* Token: API token to send with HTTP requests
* LTI parameters: parameters from the learner's LTI launch that should be added to engine API requests
* is default: check the box if this should be the default engine