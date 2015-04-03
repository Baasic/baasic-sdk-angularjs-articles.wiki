# baasicArticleTagsRouteService

Baasic Article Tags Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Article Tags Route Service to obtain a needed routes while some routes will be obtained through HAL. By convention, all route services  use the same function names as their corresponding services.



* * *

### baasicArticleTagsRouteService.find() 

Parses find article tags route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page offset, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleTagsRouteService.find.expand({searchQuery: '<search-phrase>'});               
```


### baasicArticleTagsRouteService.get() 

Parses get article tag route which must be expanded with the Id of the previously created article resource in the system. Additional expand supported items are:- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleTagsRouteService.find.expand({id: '<article-id>'});               
```


### baasicArticleTagsRouteService.create() 

Parses create article tag route; this URI template doesn't expose any additional properties.


**Example**:
```js
baasicArticleTagsRouteService.create.expand({});              
```


### baasicArticleTagsRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleTagsRouteService.parse('<route>/{?embed,fields,options}').expand({embed: '<embedded-resource>'});
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;baasic-rest-api&#x2F;wiki) for detailed information about Baasic REST API end-points.
 - [URI Template](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

