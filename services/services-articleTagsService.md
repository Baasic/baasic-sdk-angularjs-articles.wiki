# baasicArticleTagsService

Baasic Article Tags Service provides an easy way to consume Baasic Article Tags REST API. `baasicArticleTagsService` functions are not bound to particular article items but are meant to be used on tag resources directly. In order to obtain a needed routes `baasicArticleTagsService` uses `baasicArticleTagsRouteService`.



* * *

### baasicArticleTagsService.routeService() 

Provides direct access to `baasicArticleTagsRouteService`.


**Example**:
```js
baasicArticleTagsService.routeService.get.expand(expandObject);
```


### baasicArticleTagsService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article tag resources matching the given criteria.


**Example**:
```js
baasicArticleTagsService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : '<tag>',
  orderDirection : '<asc|desc>',
  search : '<search-phrase>'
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
baasicArticleTagsService.get('<article-id>')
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
  slug : '<slug>',
  sortOrder : 5,
  tag : '<tag>'
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleTagsService.update() 

Returns a promise that is resolved once the update article tag action has been performed, this action updates a tag. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicArticleTagsRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(articleTag);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
articleTag.tag = '<new-tag>';
baasicArticleTagsService.update(articleTag)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleTagsService.remove() 

Returns a promise that is resolved once the remove article tag action has been performed. If the action is successfully completed the article tag resource is permanently removed from the system. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicArticleTagsRouteService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(articleTag);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleTagsService.remove(articleTag)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;baasic-rest-api&#x2F;wiki) for detailed information about Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

