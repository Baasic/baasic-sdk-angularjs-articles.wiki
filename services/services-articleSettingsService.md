# baasicArticleSettingsService

Baasic Article Settings Service provides an easy way to consume Baasic Article Settings REST API. `baasicArticleSettingsService` functions are not bound to particular article items but are meant to be used on article settings directly. In order to obtain a needed routes `baasicArticleSettingsService` uses `baasicArticleSettingsRouteService`.



* * *

### baasicArticleSettingsService.routeService() 

Provides direct access to `baasicArticleSettingsRouteService`.


**Example**:
```js
baasicArticleSettingsService.routeService.get.expand(expandObject);
```


### baasicArticleSettingsService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the article settings.


**Example**:
```js
baasicArticleSettingsService.get()
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleSettingsService.update() 

Returns a promise that is resolved once the update article settings action has been performed; this action updates article settings. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply `baasicArticleSettingsRouteService` route template. Here is an example of how a route can be obtained from HAL enabled objects::
```
var params = baasicApiService.removeParams(articleSettings);
var uri = params['model'].links('put').href;
```

Deprecated: true


**Example**:
```js
// articleSettings is a resource previously fetched using get action.
articleSettings.allowArchive = true;
baasicArticleSettingsService.update(articleSettings)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```



* * *

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

