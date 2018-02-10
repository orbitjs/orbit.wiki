## Hints and tips

### JSONAPISource

JSONAPISource requires the response to have a Content-Type of `application/vnd.api+json`. It will fail to create a document if `application/json` is returned. If using active_model_serializers on Rails, see [this issue](https://github.com/rails-api/active_model_serializers/issues/1027) for more info on configuring the right Content-Type.

### Coordinators

Both a request **and** a sync strategy are required for a query on a local store to be fulfilled by a remote query to a JSONAPIStore.

