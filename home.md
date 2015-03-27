## SDK Documentation
* [Baasic App. Settings SDK Documentation](../../../baasic-sdk-angularjs-app-settings/wiki)
* [Baasic Core SDK Documentation](../../../baasic-sdk-angularjs-core/wiki)
* [Baasic Dynamic Resource SDK Documentation](../../../baasic-sdk-angularjs-dynamic-resource/wiki)
* [Baasic Key Value SDK Documentation](../../../baasic-sdk-angularjs-key-value/wiki)
* [Baasic Membership SDK Documentation](../../../baasic-sdk-angularjs-membership/wiki)
* [Baasic Security SDK Documentation](../../../baasic-sdk-angularjs-security/wiki)
* [Baasic Value Set SDK Documentation](../../../baasic-sdk-angularjs-value-set/wiki)

## Articles Module

Baasic AngularJS Articles services and their functions can be found bellow. For further details please check the [API documentation](../../../baasic-rest-api/wiki)

##### baasicArticleService

Baasic Articles Service provides an easy way to consume Baasic Articles REST API.

* `get` - Gets a single article
* `find` - Finds articles by given criteria
* `create` - Creates a new article
* `update` - Updates an article
* `remove` - Deletes an article
* `saveDraft` - Saves an article with "draft" status
* `archive` - Sets the status of an article from "published" to "archive"
* `restore` - Sets the status of an article from "archive" to "published"
* `unpublish` - Sets the status of an article from "published" to "draft"
* `publish` - Sets the status of an article from "draft" to "published"
* `purge` - Deletes all articles
* `statuses` - Returns an object containing all article statuses: `{ none: 0, published: 2, draft: 1, archive: 4 }`
* `updateSlug` - Updates slug of an article
* `toSlug` - Generates and returns a valid slug string
* `ratings.*`
 * `find` - Finds ratings of an article
 * `findByUsername` - Finds rating of an article by _userName_
 * `create` - Creates a new rating for an article
 * `update` - Updates a rating of an article
 * `remove` - Removes a rating from an article
 * `removeAll` - Removes all ratings from an article
* `tags.*`
 * `get` - Gets an article tag
 * `find` - Finds article tags by given criteria
 * `create` - Creates a new tag for an article
 * `remove` - Removes a tag from an article
 * `removeAll` - Removes all tags from an article
* `permissions.*`
 * `get` - Gets an article permission
 * `update` - Updates an article permission
 * `removeByUser` - This action deletes all ACL assigned to the specified user and article resource
 * `removeByRole` - This action deletes all ACL assigned to the specified role and article resource
* `routeService` - Provides direct access to `baasicArticleRouteService`

Here are a few examples on how to use the `baasicAArticleService`:

```javascript
var id = "73a22b5d-e5ef-44f2-9c81-a3fb01063f86";
baasicArticlesService.get(id)
    .success(function(data) {
        // data variable contains a single article object that match the id
    });
```

```javascript
var options = { searchQuery: "myQuery", page: 4, rpp: 3 };
baasicArticlesService.find(options)
    .success(function(data) {
        // data variable contains a collection of article objects that match the filtering parameters
    });
```

For functions such as `update` and `remove` that don't use `baasicArticleRouteService` for obtaining route templates, routes can be obtained from article (HAL enabled) objects like this:

```javascript
var params = baasicApiService.removeParams(articleObject);
var uri = params["model"].links('delete').href;
// i.e. if the articleObject had the following id: "73a22b5d-e5ef-44f2-9c81-a3fb01063f86"
// the uri would yield "/articles/73a22b5d-e5ef-44f2-9c81-a3fb01063f86"
```

##### baasicArticleRatingsService

Baasic Article Ratings Service provides an easy way to consume Baasic Article Ratings REST routes. `baasicArticleRatingsService` functions are not bound to particular article items but are meant to be used on ratings resources directly.

* `get` - Gets a single article rating
* `find` - Finds article ratings by given criteria
* `findByUser` - Finds article ratings by _user_
* `create` - Creates a new article rating
* `update` - Updates an article rating
* `remove` - Deletes an article rating
* `routeService` - Provides direct access to `baasicArticleRatingsRouteService`

`baasicArticleRatingsService` is used in the same way as the `baasicArticleService`.

##### baasicArticleTagsService

Baasic Article Tags Service provides an easy way to consume Baasic Article Tags REST routes. `baasicArticleTagsService` functions are not bound to particular article items but are meant to be used on tag resources directly.

* `get` - Gets a single article tag
* `find` - Finds article tags by given criteria
* `create` - Creates a new tag rating
* `update` - Updates an tag rating
* `remove` - Deletes an tag rating
* `routeService` - Provides direct access to `baasicArticleTagsRouteService`

`baasicArticleTagsService` is used in the same way as the `baasicArticleService`.

##### baasicArticleSettingsService

Baasic Article Settings Service provides an easy way to consume Baasic Article Settings REST routes. `baasicArticleSettingsService` functions are not bound to particular article items but are meant to be used on settings resources directly.

* `get` - Gets article settings
* `update` - Updates article settings
* `routeService` - Provides direct access to `baasicArticleSettingsRouteService`

`baasicArticleSettingsService` is used in the same way as the `baasicArticleService`.

##### Route Services

Baasic Articles Route Services (`baasicArticleRouteService`, `baasicArticleRatingsRouteService`, `baasicArticleTagsRouteService`, `baasicArticleSettingsRouteService`) provide Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. For example `baasicArticleService` uses `baasicArticleRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.

* __baasicArticleRouteService__
 * `get`, `find`, `create`, `publish`, `purge`
 * `ratings.*` - `find`, `findByUsername`, `create`
 * `tags.*` - `get`, `find`, `create`
 * `permissions.*` - `get`, `update`, `removeByUser`, `removeByRole`
 * `parse` - Provides direct access to the `uriTemplateService`

* __baasicArticleRatingsRouteService__
 * `get`, `find`, `findByUser`, `create`
 * `parse` - Provides direct access to the `uriTemplateService`

* __baasicArticleTagsRouteService__
 * `get`, `find`, `create`
 * `parse` - Provides direct access to the `uriTemplateService`

* __baasicArticleSettingsRouteService__
 * `get`
 * `parse` - Provides direct access to the `uriTemplateService`

URI templates can be expanded manually like this:

```javascript
var params = { searchQuery: "myQuery", page: 4, rpp: 3 };
var uri = baasicArticleRouteService.find.expand(params);
// uri will yield "/articles/?searchQuery=myQuery&page=4&rpp=3"
```