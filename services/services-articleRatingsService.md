# baasicArticleRatingsService

Baasic Article Ratings Service provides an easy way to consume Baasic Article Ratings REST API. `baasicArticleRatingsService` functions are not bound to particular article items but are meant to be used on ratings resources directly.



* * *

### baasicArticleRatingsService.routeService() 

Provides direct access to `baasicArticleRatingsRouteService`.


**Example**:
```js
baasicArticleRatingsRouteService.routeService.get.expand(expandObject);
```


### baasicArticleRatingsService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article rating resources matching the given criteria.


**Example**:
```js
baasicArticleRatingsService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "<article.title>",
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


### baasicArticleRatingsService.findByUser() 

Returns a promise that is resolved once the findByUser action has been performed. Success response returns a list of article rating resources filtered by username.


**Example**:
```js
baasicArticleRatingsService.find("<username>", {
  pageNumber : 1,
  pageSize : 10,
  orderBy : "<article.title>",
  orderDirection : "<desc>"
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleRatingsService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the specified article rating resource.


**Example**:
```js
baasicArticleRatingsService.get("<article-id>")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleRatingsService.create() 

Returns a promise that is resolved once the create article rating action has been performed, this action creates a new article rating.


**Example**:
```js
baasicArticleRatingsService.create({
  articleId : "<article-id>",
  rating : 5,
  userId : "<user-id>"
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleRatingsService.update() 

Returns a promise that is resolved once the update article rating action has been performed, this action updates an article rating. This function doesn't use `baasicArticleRatingsRouteService` for obtaining route templates, however `update` route can be obtained from article rating (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleRatingObject);
var uri = params["model"].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.rating = 4;
baasicArticleRatingsService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleRatingsService.remove() 

Returns a promise that is resolved once the remove article rating action has been performed. If the action is successfully completed the article rating resource is permanently removed from the system. This function doesn't use `baasicArticleRatingsRouteService` for obtaining route templates, however `remove` route can be obtained from article rating (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleRatingObject);
var uri = params["model"].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleRatingsService.remove(existingResource)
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

