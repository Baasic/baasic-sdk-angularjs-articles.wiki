# baasicArticleSettingsService

Baasic Article Settings Service provides an easy way to consume Baasic Article Settings REST API. `baasicArticleSettingsService` functions are not bound to particular article items but are meant to be used on settings resources directly.



* * *

### baasicArticleSettingsService.routeService() 

Provides direct access to `baasicArticleSettingsRouteService`.


**Example**:
```js
baasicArticleSettingsRouteService.routeService.get.expand(expandObject);
```


### baasicArticleSettingsService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the article settings resource.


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

Returns a promise that is resolved once the update article settings action has been performed, this action updates article settings. This function doesn't use `baasicArticleSettingsRouteService` for obtaining route templates, however `update` route can be obtained from article setting (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleSettingObject);
var uri = params["model"].links('update').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.allowArchive = true;
baasicArticleSettingsService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

