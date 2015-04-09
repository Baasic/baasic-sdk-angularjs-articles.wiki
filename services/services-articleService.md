# baasicArticleService

Baasic Articles Service provides an easy way to consume Baasic Articles REST API end-points. In order to obtain a needed routes `baasicArticleService` uses `baasicArticleRouteService`.



* * *

### baasicArticleService.statuses() 

Contains a refrerence to valid list of article statuses. It returns an object containing all article statuses: `{ draft: 1, published: 2, archive: 4 }`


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
baasicArticleService.toSlug('<slug>');
```


### baasicArticleService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article resources matching the given criteria.


**Example**:
```js
baasicArticleService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : '<field>',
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


### baasicArticleService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns a single article resource.


**Example**:
```js
baasicArticleService.get('<article-id>')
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
  $tags : ['<tag1>', '<tag2>']
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.update() 

Returns a promise that is resolved once the update article action has been performed; this action updates an article resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply 'baasicArticleRouteService' route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(article);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// article is a resource previously fetched using get action.
article.title = '<title>';
baasicArticleService.update(article)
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
// article is a resource previously fetched using get action.
baasicArticleService.saveDraft(article)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.remove() 

Returns a promise that is resolved once the remove article action has been performed. If the action is successfully completed, the article resource will be permanently removed from the system. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply 'baasicArticleRouteService' route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(article);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// article is a resource previously fetched using get action.				 
baasicArticleService.remove(article)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.archive() 

Returns a promise that is resolved once the archive article action has been performed. This action sets the status of an article from "published" to "archive". This route uses HAL enabled objects to obtain routes and therefore it doesn't apply 'baasicArticleRouteService' route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(article);
var uri = params['model'].links('archive').href;
```


**Example**:
```js
// article is a resource previously fetched using get action.				 
baasicArticleService.archive(article)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.restore() 

Returns a promise that is resolved once the restore article action has been performed. This action sets the status of an article from "archive" to "published". This route uses HAL enabled objects to obtain routes and therefore it doesn't apply 'baasicArticleRouteService' route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(article);
var uri = params['model'].links('restore').href;
```


**Example**:
```js
// article is a resource previously fetched using get action.				 
baasicArticleService.restore(article)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.unpublish() 

Returns a promise that is resolved once the unpublish article action has been performed. This action sets the status of an article from "published" to "draft". This route uses HAL enabled objects to obtain routes and therefore it doesn't apply 'baasicArticleRouteService' route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(article);
var uri = params['model'].links('unpublish').href;
```


**Example**:
```js
// article is a resource previously fetched using get action.				 
baasicArticleService.unpublish(article)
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
baasicArticleService.publish('<article-id>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.purge() 

Returns a promise that is resolved once the purge articles action has been performed. Please note that all article resources will be deleted from the system once the action is successfully completed and therefore it can only be executed by user assigned to account owner role.


**Example**:
```js
baasicArticleService.purge({})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.routeService() 

Provides direct access to `baasicArticleRouteService`.


**Example**:
```js
baasicArticleService.routeService.get.expand(expandObject);
```


### baasicArticleService.ratings.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article rating resources for a specified article.


**Example**:
```js
baasicArticleService.ratings.find('<article-id>')
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleService.ratings.findByUsername() 

Returns a promise that is resolved once the findByUsername action has been performed. Success response returns a list of article rating resources filtered by username and article identifier.


**Example**:
```js
baasicArticleService.ratings.findByUsername('<article-id>', '<username>')
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleService.ratings.create() 

Returns a promise that is resolved once the create article rating action has been performed; this action creates a new rating for an article.


**Example**:
```js
baasicArticleService.ratings.create({
  articleId : '<article-id>',
  rating : 5,
  userId : '<user-id>'
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.ratings.update() 

Returns a promise that is resolved once the update article rating action has been performed; this action updates a rating of an article.


**Example**:
```js
// article is a resource previously fetched using get action.
article.rating = 4;
baasicArticleService.update(article)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.ratings.remove() 

Returns a promise that is resolved once the remove article rating action has been performed. This action will remove a rating from an article if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply 'baasicArticleRouteService' route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(articleRating);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// articleRating is a resource previously fetched using get action.					
baasicArticleService.remove(articleRating)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.ratings.removeAll() 

Returns a promise that is resolved once the removeAll article rating action has been performed. If the action is successfully completed, the article rating resources will be permanently removed from the system for a specified article resource. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply 'baasicArticleRouteService' route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(article);
var uri = params['model'].links('delete-ratings-by-article').href;
```


**Example**:
```js
// article is a resource previously fetched using get action.					
baasicArticleService.removeAll(article)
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
baasicArticleService.tags.find('<article-id>')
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
baasicArticleRatingsService.get('<article-id>', '<tag>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.tags.create() 

Returns a promise that is resolved once the create article tag action has been performed; this action creates a new tag for an article.


**Example**:
```js
baasicArticleService.tags.create({
  articleId : '<article-id>',
  tag : {
    slug : '<slug>',
    sortOrder : 1,
    tag : '<tag>'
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

Returns a promise that is resolved once the remove article tag action has been performed. This action will remove a tag from an article if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply 'baasicArticleRouteService' route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(articleTag);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// articleTag is a resource previously fetched using get action.					 
baasicArticleService.tags.remove(articleTag)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.tags.removeAll() 

Returns a promise that is resolved once the removeAll article tag action has been performed. This action will remove all tags from an article if successfully completed. This route uses HAL enabled objects to obtain routes and therefore it doesn't apply 'baasicArticleRouteService' route template. Here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(article);
var uri = params['model'].links('delete-tags-by-article').href;
```


**Example**:
```js
// article is a resource previously fetched using get action.					
baasicArticleService.tags.removeAll(article)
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
baasicArticleService.permissions.get({id: '<article-id>'})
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
var options = {id : '<article-id>'};
var permissionObj =  {
 actionId: '<action-id'>,
 roleId: '<roleId>',
 userId: '<userId>'
};
options[baasicConstants.modelPropertyName] = permissionObj;
baasicArticleService.permissions.update(options)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.permissions.update() 

Returns a promise that is resolved once the removeByUser action has been performed. This action deletes ACL policy assigned to the specified user and article resource.


**Example**:
```js
baasicArticleService.permissions.removeByUser('<article-id>', '<access-action>', '<username>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.permissions.update() 

Returns a promise that is resolved once the removeByRole action has been performed. This action deletes ACL policy assigned to the specified role and article resource.


**Example**:
```js
baasicArticleService.permissions.removeByRole('<article-id>', '<access-action>', '<role-name>')
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

