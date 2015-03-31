# baasicArticleService

Baasic Articles Service provides an easy way to consume Baasic Articles REST API.



* * *

### baasicArticleService.routeService() 

Provides direct access to `baasicArticleRouteService`.


**Example**:
```js
baasicArticleRouteService.routeService.get.expand(expandObject);
```


### baasicArticleService.statuses() 

Contains a refrerence to valid list of article statuses. It returns an object containing all article statuses: `{ published: 2, draft: 1, archive: 4 }`


**Example**:
```js
baasicArticleService.statuses.archive;
```


### baasicArticleService.updateSlug() 

Parses article object and updates slug of an article.


**Example**:
```js
baasicArticleService.updateslug(article);
```


### baasicArticleService.toSlug() 

Generates and returns a valid slug url string.


**Example**:
```js
baasicArticleService.toSlug("<slug>");
```


### baasicArticleService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article resources matching the given criteria.


**Example**:
```js
baasicArticleService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "<publishDate>",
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


### baasicArticleService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns a single article resource.


**Example**:
```js
baasicArticleService.get("<article-id>")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.create() 

Returns a promise that is resolved once the create article action has been performed, this action creates a new article resource.


**Example**:
```js
baasicArticleService.create({
  publishDate : new Date(),
  title : '<title>',
  content : '<content>'
  slug : '',
  status : baasicArticleService.statuses.draft;
  $tags : ["<tag1>", "<tag2>"]
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.update() 

Returns a promise that is resolved once the update article action has been performed, this action updates an article resource. This function doesn't use `baasicArticleRouteService` for obtaining route templates, however `update` route can be obtained from article (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleObject);
var uri = params["model"].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.title = '<title>';
baasicArticleService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.saveDraft() 

Returns a promise that is resolved once the saveDraft article action has been performed. This action saves an article with "draft" status. If an article does not exist it will create a new article resource otherwise it will update an existing article resource.


**Example**:
```js
baasicArticleService.saveDraft(article)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.remove() 

Returns a promise that is resolved once the remove article action has been performed. If the action is successfully completed the article resource is permanently removed from the system. This function doesn't use `baasicArticleRouteService` for obtaining route templates, however `remove` route can be obtained from article (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleObject);
var uri = params["model"].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleService.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.archive() 

Returns a promise that is resolved once the archive article action has been performed. This action sets the status of an article from "published" to "archive". This function doesn't use `baasicArticleRouteService` for obtaining route templates, however `archive` route can be obtained from article (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleObject);
var uri = params["model"].links('archive').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleService.archive(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.restore() 

Returns a promise that is resolved once the restore article action has been performed. This action sets the status of an article from "archive" to "published". This function doesn't use `baasicArticleRouteService` for obtaining route templates, however `restore` route can be obtained from article (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleObject);
var uri = params["model"].links('restore').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleService.restore(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.unpublish() 

Returns a promise that is resolved once the unpublish article action has been performed. This action sets the status of an article from "published" to "draft". This function doesn't use `baasicArticleRouteService` for obtaining route templates, however `unpublish` route can be obtained from article (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleObject);
var uri = params["model"].links('unpublish').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleService.unpublish(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.publish() 

Returns a promise that is resolved once the publish article action has been performed. This action sets the status of an article from "draft" to "published".


**Example**:
```js
baasicArticleService.publish("<article-id>")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.purge() 

Returns a promise that is resolved once the purge articles action has been performed. This action will delete all article resources from the system.


**Example**:
```js
baasicArticleService.purge("<article-id>")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.ratings.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article rating resources for a specified article which match the given criteria.


**Example**:
```js
baasicArticleService.ratings.find("<article-id>")
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleService.ratings.findByUsername() 

Returns a promise that is resolved once the findByUsername action has been performed. Success response returns a list of article rating resources filtered by username for a specified article.


**Example**:
```js
baasicArticleService.ratings.findByUsername("<article-id>", "<username>")
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleService.ratings.create() 

Returns a promise that is resolved once the create article rating action has been performed, this action creates a new rating for an article.


**Example**:
```js
baasicArticleService.ratings.create({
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


### baasicArticleService.ratings.update() 

Returns a promise that is resolved once the update article rating action has been performed, this action updates a rating of an article.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.rating = 4;
baasicArticleService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.ratings.remove() 

Returns a promise that is resolved once the remove article rating action has been performed. This action removes a rating from an article if successfully completed. This function doesn't use `baasicArticleRouteService` for obtaining route templates, however `remove` route can be obtained from article rating (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleRatingObject);
var uri = params["model"].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleService.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.ratings.removeAll() 

Returns a promise that is resolved once the removeAll article rating action has been performed. If the action is successfully completed the article rating resources are permanently removed from the system for a specified article resource. This function doesn't use `baasicArticleRouteService` for obtaining route templates, however `removeAll` route can be obtained from article rating (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleRatingObject);
var uri = params["model"].links('delete-ratings-by-article').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleService.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.tags.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article tag resources matching the given criteria.


**Example**:
```js
baasicArticleService.tags.find("<article-id>")
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleService.tags.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the specified article tag resource.


**Example**:
```js
baasicArticleRatingsService.get("<article-id")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.tags.create() 

Returns a promise that is resolved once the create article rating action has been performed, this action creates a new tag for an article.


**Example**:
```js
baasicArticleService.tags.create({
  articleId : "<article-id>",
  tag : {
    slug : "<slug>",
    sortOrder : 1,
    tag : "<tag>"
  }
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.tags.remove() 

Returns a promise that is resolved once the remove article tag action has been performed. This action removes a tag from an article if successfully completed. This function doesn't use `baasicArticleRouteService` for obtaining route templates, however `remove` route can be obtained from article rating (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleTagObject);
var uri = params["model"].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleService.tags.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.tags.removeAll() 

Returns a promise that is resolved once the removeAll article tag action has been performed. This action removes all tags from an article if successfully completed. This function doesn't use `baasicArticleRouteService` for obtaining route templates, however `removeAll` route can be obtained from article rating (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(articleTagObject);
var uri = params["model"].links('delete-tags-by-article').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicArticleService.tags.removeAll(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.permissions.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns a list of article permissions.


**Example**:
```js
baasicArticleService.permissions.get({id: "<article-id>"})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.permissions.update() 

Returns a promise that is resolved once the update permissions action has been performed, this action updates an article permission.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
baasicArticleService.permissions.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.permissions.update() 

Returns a promise that is resolved once the removeByUser action has been performed. This action deletes all ACL assigned to the specified user and article resource.


**Example**:
```js
baasicArticleService.permissions.removeByUser("<access-action>", "<username>")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.permissions.update() 

Returns a promise that is resolved once the removeByRole action has been performed. This action deletes all ACL assigned to the specified role and article resource.


**Example**:
```js
baasicArticleService.permissions.removeByRole("<access-action>", "<role-name>")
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

