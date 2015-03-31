## Articles Module

Baasic AngularJS Articles services and their functions can be found bellow. For further details please check the [API documentation](../../../baasic-rest-api/wiki)

### SDK Documentation
* [Baasic App. Settings SDK Documentation](../../../baasic-sdk-angularjs-app-settings/wiki)
* [Baasic Core SDK Documentation](../../../baasic-sdk-angularjs-core/wiki)
* [Baasic Dynamic Resource SDK Documentation](../../../baasic-sdk-angularjs-dynamic-resource/wiki)
* [Baasic Key Value SDK Documentation](../../../baasic-sdk-angularjs-key-value/wiki)
* [Baasic Membership SDK Documentation](../../../baasic-sdk-angularjs-membership/wiki)
* [Baasic Security SDK Documentation](../../../baasic-sdk-angularjs-security/wiki)
* [Baasic Value Set SDK Documentation](../../../baasic-sdk-angularjs-value-set/wiki)

#### baasicArticleService

Baasic Articles Service provides an easy way to consume Baasic Articles REST API.

Here are a few examples on how to use the `baasicArticleService`:

```javascript
var id = "4MKkskdd1213mmkk";
baasicArticlesService.get(id)
    .success(function(data) {
        // data variable contains a single article object that match the id
    });
```

```javascript
var options = { searchQuery: "<search-phrase>", page: 4, rpp: 3 };
baasicArticlesService.find(options)
    .success(function(data) {
        // data variable contains a collection of article objects that match the filtering parameters
    });
```

For functions such as `update` and `remove` that don't use `baasicArticleRouteService` for obtaining route templates, routes can be obtained from article (HAL enabled) objects like this:

```javascript
var params = baasicApiService.removeParams(articleObject);
var uri = params["model"].links('delete').href;
// i.e. if the articleObject had the following id: "4MKkskdd1213mmkk"
// the uri would yield "/articles/4MKkskdd1213mmkk"
```

For more information please see [articleService](services-articleService) documentation.

#### baasicArticleRatingsService

Baasic Article Ratings Service provides an easy way to consume Baasic Article Ratings REST routes. `baasicArticleRatingsService` functions are not bound to particular article items but are meant to be used on ratings resources directly.

`baasicArticleRatingsService` is used in the same way as the `baasicArticleService`.

For more information please see [articleRatingsService](services-articleRatingsService) documentation.

#### baasicArticleTagsService

Baasic Article Tags Service provides an easy way to consume Baasic Article Tags REST routes. `baasicArticleTagsService` functions are not bound to particular article items but are meant to be used on tag resources directly.

`baasicArticleTagsService` is used in the same way as the `baasicArticleService`.

For more information please see [articleTagsService](services-articleTagsService) documentation.

##### baasicArticleSettingsService

Baasic Article Settings Service provides an easy way to consume Baasic Article Settings REST routes. `baasicArticleSettingsService` functions are not bound to particular article items but are meant to be used on settings resources directly.

`baasicArticleSettingsService` is used in the same way as the `baasicArticleService`.

For more information please see [articleSettingsService](services-articleSettingsService) documentation.

#### Route Services

Baasic Articles Route Services (`baasicArticleRouteService`, `baasicArticleRatingsRouteService`, `baasicArticleTagsRouteService`, `baasicArticleSettingsRouteService`) provide Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. For example `baasicArticleService` uses `baasicArticleRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.

```javascript
var params = { searchQuery: "<search-phrase>", page: 4, rpp: 3 };
var uri = baasicArticleRouteService.find.expand(params);
// uri will yield "/articles/?searchQuery=<search-phrase>&page=4&rpp=3"
```
For more information please visit the routing services documentation:
 * [articleRatingsRouteService](services-articleRatingsRouteService)
 * [articleRouteService](services-articleRouteService)
 * [articleSettingsRouteService](services-articleSettingsRouteService)
 * [articleTagsRouteService](services-articleTagsRouteService)