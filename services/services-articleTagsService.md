# baasicArticleTagsService

Baasic Article Tags Service provides an easy way to consume Baasic Article Tags REST API. `baasicArticleTagsService` functions are not bound to particular article items but are meant to be used on tag resources directly.



* * *

### baasicArticleTagsService.routeService() 

Provides direct access to `baasicArticleTagsRouteService`.


**Example**:
```js
baasicArticleTagsRouteService.routeService.get.expand(expandObject);
```


### baasicArticleTagsService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article tag resources matching the given criteria.


**Example**:
```js
baasicArticleTagsService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "<tag>",
  orderDirection : "<desc>",
  search : "<search-phrase>"
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleTagsService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the specified article tag resource.


**Example**:
```js
baasicArticleTagsService.get("<article-id>")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleTagsService.create() 

Returns a promise that is resolved once the create article tag action has been performed, this action creates a new tag.


**Example**:
```js
baasicArticleTagsService.create({
  slug : "<slug>",
  sortOrder : 5,
  tag : "<tag>"
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleTagsService.update() 

Returns a promise that is resolved once the update article tag action has been performed, this action updates a tag. This function doesn't use `baasicArticleTagsRouteService` for obtaining route templates, however `update` route can be obtained from article tag (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleTagObject);
var uri = params["model"].links('update').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.tag = "<new-tag>";
baasicArticleTagsService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleTagsService.remove() 

Returns a promise that is resolved once the remove article tag action has been performed. If the action is successfully completed the article tag resource is permanently removed from the system. This function doesn't use `baasicArticleTagsRouteService` for obtaining route templates, however `remove` route can be obtained from article tag (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleTagObject);
var uri = params["model"].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleTagsService.remove(existingResource)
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

