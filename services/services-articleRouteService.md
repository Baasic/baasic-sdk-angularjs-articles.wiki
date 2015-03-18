# baasicArticleRouteService

Baasic Article Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](https://github.com/Baasic/uritemplate-js) by providing it with an object that contains URI parameters. For example `baasicArticleRouteService` uses `baasicArticleRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.



* * *

### baasicArticleRouteService.find() 

Parses find article route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.- `startDate` - A value used to specify the article creation date starting from which article resource collection should be returned.- `endDate` - A value used to specify the article creation date until (and including) which article resource collection should be returned.- `statuses` - Comma separated list of article statuses that specify where search should be done (Allowed statuses: Published, Draft and Archived).-  `tags` - A value used to restrict the search to article resources with these tags. Multiple tags should be comma separated.


**Example**:
```js
baasicArticleRouteService.find.expand({searchQuery: "searchTerm"});               
```


### baasicArticleRouteService.get() 

Parses get article route which must be expanded with the Id of the previously created article resource in the system. Additional expand supported items are:- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.get.expand({id: "uniqueID"});               
```


### baasicArticleRouteService.publish() 

Parses publish article route which must be expanded with the Id of the previously created article resource in the system.


**Example**:
```js
baasicArticleRouteService.publish.expand({id: "uniqueID"});               
```


### baasicArticleRouteService.purge() 

Parses purge article route, this URI template doesn't expose any additional properties.


**Example**:
```js
baasicArticleRouteService.purge.expand({id: "uniqueID"});               
```


### baasicArticleRouteService.create() 

Parses create article route; this URI template doesn't expose any additional properties.


**Example**:
```js
baasicArticleRouteService.create.expand({});               
```


### baasicArticleRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [github](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleRouteService.parse("route/{?embed,fields,options}").expand({embed: "embeddedResource"});
```


### baasicArticleRouteService.ratings.find() 

Parses find article rating route which can be expanded with additional options. Supported items are: - `articleId` - Id of the article.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.ratings.find.expand({articleId`: "uniqueID"});               
```


### baasicArticleRouteService.ratings.findByUsername() 

Parses findByUser article rating route which can be expanded with additional options. Supported items are: - `articleId` - Id of the article.- `username` - A value that uniquely identifies a user which has created an article rating.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.ratings.findByUsername.expand({articleId: "uniqueID", username: "username"});               
```


### baasicArticleRouteService.ratings.create() 

Parses create article rating route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.ratings.create.expand({articleId: "uniqueID"});              
```


### baasicArticleRouteService.ratings.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [github](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleRouteService.ratings.parse("route/{?embed,fields,options}").expand({embed: "embeddedResource"});
```


### baasicArticleRouteService.tags.find() 

Parses find article tags route which can be expanded with additional options. Supported items are: - `id` - Id of the article.- `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.tags.find.expand({id: "uniqueID", searchQuery: "searchTerm"});               
```


### baasicArticleRouteService.tags.get() 

Parses get article tags route which can be expanded with additional options. Supported items are: - `id` - Id of the article.					- `tag` - Article slug which uniquely identifies article tag resource that needs to be retrieved.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.tags.find.expand({id: "uniqueID", tag: "keyword"});               
```


### baasicArticleRouteService.tags.create() 

Parses create article tag route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.tags.create.expand({id: "uniqueID"});              
```


### baasicArticleRouteService.tags.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [github](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleRouteService.tags.parse("route/{?embed,fields,options}").expand({embed: "embeddedResource"});
```


### baasicArticleRouteService.permissions.get() 

Parses get article permissions route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.permissions.get.expand({id: "articleId"});               
```


### baasicArticleRouteService.permissions.update() 

Parses update article permissions route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.permissions.update.expand({id: "articleId"});               
```


### baasicArticleRouteService.permissions.deleteByUser() 

Parses deleteByUser article permissions route which can be expanded with additional options. Supported items are:- `id` - Id of the article.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified user and article resource.- `user` - A value which uniquely identifies user for which ACL policy needs to be removed.


**Example**:
```js
baasicArticleRouteService.permissions.deleteByUser.expand({id: "articleId", accessAction: "read", user: "username"});               
```


### baasicArticleRouteService.permissions.deleteByRole() 

Parses deleteByUser article permissions route which can be expanded with additional options. Supported items are:- `id` - Id of the article.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified role and article resource.- `role` - A value which uniquely identifies role for which ACL policy needs to be removed.


**Example**:
```js
baasicArticleRouteService.permissions.deleteByRole.expand({id: "articleId", accessAction: "read", role: "roleName"});               
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

