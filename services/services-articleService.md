# baasicArticleService

Baasic Articles Service provides an easy way to consume Baasic Articles REST API.



* * *

### baasicArticleService.statuses() 

Contains a refrerence to valid list of article statuses. Valid article statuses are: none, published, draft and archive.


**Example**:
```js
baasicArticleService.statuses.archive;
```


### baasicArticleService.updateSlug() 

Parses article object and generates a valid slug.


**Example**:
```js
baasicArticleService.updateslug(article);
```


### baasicArticleService.toSlug() 

Generates and returns a valid slug string.


**Example**:
```js
baasicArticleService.toSlug("articleSlug");
```


### baasicArticleService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article resources.


**Example**:
```js
baasicArticleService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "publishDate",
  orderDirection : "desc",
  search : "searchTerm"
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the article resource.


**Example**:
```js
baasicArticleService.get("uniqueID")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.create() 

Returns a promise that is resolved once the create article action has been performed.


**Example**:
```js
baasicArticleService.create({
  publishDate : new Date(),
  title : 'Lorem ipsum',
  content : 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Pellentesque nec quam magna. Maecenas non quam eget dui accumsan aliquam.'
  slug : '',
  status : baasicArticleService.statuses.draft;
  $tags : ["lorem", "ipsum"]
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.update() 

Returns a promise that is resolved once the update article action has been performed.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.title = 'Lorem ipsum dolor sit amet';
baasicArticleService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.saveDraft() 

Returns a promise that is resolved once the saveDraft article action has been performed. The action will determine whether the draft should be created or updated.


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

Returns a promise that is resolved once the remove article action has been performed. If the action is successfully completed the article resource is permanently removed from the system.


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

Returns a promise that is resolved once the archive article action has been performed.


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

Returns a promise that is resolved once the restore article action has been performed. This action will restore a previously archived article resource.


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

Returns a promise that is resolved once the unpublish article action has been performed.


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

Returns a promise that is resolved once the publish article action has been performed.


**Example**:
```js
baasicArticleService.publish("uniqueID")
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
baasicArticleService.publish("uniqueID")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicArticleService.ratings.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article rating resources.


**Example**:
```js
baasicArticleService.ratings.find("uniqueID")
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleService.ratings.findByUsername() 

Returns a promise that is resolved once the findByUsername action has been performed. Success response returns a list of article rating resources.


**Example**:
```js
baasicArticleService.ratings.findByUsername("uniqueID", "userName")
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleService.ratings.create() 

Returns a promise that is resolved once the create article rating action has been performed.


**Example**:
```js
baasicArticleService.ratings.create({
  articleId : "articleId",
  rating : 5,
  userId : "userId"
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.ratings.update() 

Returns a promise that is resolved once the update article rating action has been performed.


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

Returns a promise that is resolved once the remove article rating action has been performed. If the action is successfully completed the article rating resource is permanently removed from the system.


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

Returns a promise that is resolved once the removeAll article rating action has been performed. If the action is successfully completed the article rating resources are permanently removed from the system for a specified article resource.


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

Returns a promise that is resolved once the find action has been performed. Success response returns a list of article tag resources.


**Example**:
```js
baasicArticleService.tags.find("uniqueID")
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicArticleService.tags.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the article tag resource.


**Example**:
```js
baasicArticleRatingsService.get("uniqueID")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.tags.create() 

Returns a promise that is resolved once the create article rating action has been performed.


**Example**:
```js
baasicArticleService.tags.create({
  articleId : "uniqueId",
  tag : {
    slug : "slug",
    sortOrder : 1,
    tag : "tag"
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

Returns a promise that is resolved once the remove article tag action has been performed. If the action is successfully completed the article tag resource is permanently removed from the system.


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

Returns a promise that is resolved once the removeAll article tag action has been performed. If the action is successfully completed the article tag resources are permanently removed from the system for a specified article resource.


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
baasicArticleService.permissions.get({id: "uniqueId"})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicArticleService.permissions.update() 

Returns a promise that is resolved once the update permissions action has been performed.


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
baasicArticleService.permissions.removeByUser("read", "userName")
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
baasicArticleService.permissions.removeByRole("read", "role name")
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

