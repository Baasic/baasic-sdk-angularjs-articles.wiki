# baasicArticleRouteService

Baasic Article Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Article Route Service to obtain a needed routes while some routes will be obtained through HAL. By convention, all route services  use the same function names as their corresponding services.



* * *

### baasicArticleRouteService.find() 

Parses find article route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page offset, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.- `startDate` - A value used to specify the article creation date starting from which article resource collection should be returned.- `endDate` - A value used to specify the article creation date until (and including) which article resource collection should be returned.- `statuses` - Comma separated list of article statuses that specify where search should be done (Allowed statuses: Published, Draft and Archived).-  `tags` - A value used to restrict the search to article resources with these tags. Multiple tags should be comma separated.


**Example**:
```js
baasicArticleRouteService.find.expand({searchQuery: '<search-phrase>'});               
```


### baasicArticleRouteService.get() 

Parses get article route which must be expanded with the Id of the previously created article resource in the system. Additional expand supported items are:- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.get.expand({id: '<article-id>'});               
```


### baasicArticleRouteService.publish() 

Parses publish article route which must be expanded with the Id of the previously created article resource in the system.


**Example**:
```js
baasicArticleRouteService.publish.expand({id: '<article-id>'});               
```


### baasicArticleRouteService.purge() 

Parses purge article route, this URI template doesn't expose any additional properties.


**Example**:
```js
baasicArticleRouteService.purge.expand({});               
```


### baasicArticleRouteService.create() 

Parses create article route; this URI template doesn't expose any additional properties.


**Example**:
```js
baasicArticleRouteService.create.expand({});               
```


### baasicArticleRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleRouteService.parse('<route>/{?embed,fields,options}').expand({embed: '<embedded-resource>'});
```


### baasicArticleRouteService.ratings.find() 

Parses find article rating route which can be expanded with additional options. Supported items are: - `articleId` - Id of the article.- `page` - A value used to set the page offset, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.ratings.find.expand({articleId`: '<article-id>'});               
```


### baasicArticleRouteService.ratings.findByUsername() 

Parses findByUser article rating route which can be expanded with additional options. Supported items are: - `articleId` - Id of the article.- `username` - A value that uniquely identifies a user which has created an article rating.- `page` - A value used to set the page offset, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.ratings.findByUsername.expand({articleId: '<article-id>', username: '<username>'});
```


### baasicArticleRouteService.ratings.create() 

Parses create article rating route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.ratings.create.expand({articleId: '<article-id>'});
```


### baasicArticleRouteService.ratings.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleRouteService.ratings.parse('<route>/{?embed,fields,options}').expand({embed: '<embedded-resource>'});
```


### baasicArticleRouteService.tags.find() 

Parses find article tags route which can be expanded with additional options. Supported items are: - `id` - Id of the article.- `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page offset, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.tags.find.expand({id: '<article-id>', searchQuery: '<search-phrase>'});
```


### baasicArticleRouteService.tags.get() 

Parses get article tags route which can be expanded with additional options. Supported items are: - `id` - Id of the article.					- `tag` - Article slug which uniquely identifies article tag resource that needs to be retrieved.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.tags.find.expand({id: '<article-id>', tag: '<tag>'});
```


### baasicArticleRouteService.tags.create() 

Parses create article tag route; this URI template should be expanded with the tag and Id of the article.


**Example**:
```js
baasicArticleRouteService.tags.create.expand({id: '<article-id>', tag: '<tag>'});
```


### baasicArticleRouteService.tags.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleRouteService.tags.parse('<route>/{?embed,fields,options}').expand({embed: '<embedded-resource>'});
```


### baasicArticleRouteService.permissions.get() 

Parses get article permissions route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.permissions.get.expand({id: '<article-id>'});
```


### baasicArticleRouteService.permissions.update() 

Parses update article permissions route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.permissions.update.expand({id: '<article-id>'});
```


### baasicArticleRouteService.permissions.deleteByUser() 

Parses deleteByUser article permissions route which can be expanded with additional options. Supported items are:- `id` - Id of the article.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified user and article resource.- `user` - A value which uniquely identifies user for which ACL policy needs to be removed.


**Example**:
```js
baasicArticleRouteService.permissions.deleteByUser.expand({id: '<article-id>', accessAction: '<access-action>', user: '<username>'});
```


### baasicArticleRouteService.permissions.deleteByRole() 

Parses deleteByUser article permissions route which can be expanded with additional options. Supported items are:- `id` - Id of the article.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified role and article resource.- `role` - A value which uniquely identifies role for which ACL policy needs to be removed.


**Example**:
```js
baasicArticleRouteService.permissions.deleteByRole.expand({id: '<article-id>', accessAction: '<access-action>', role: '<role-name>'});
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;baasic-rest-api&#x2F;wiki) for detailed information about Baasic REST API end-points.
 - [URI Template](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

