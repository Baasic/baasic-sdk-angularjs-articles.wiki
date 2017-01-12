# baasicArticleFilesRouteService

Baasic Article Files Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Article Files Route Service to obtain needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicArticleFilesRouteService.find() 

Parses find route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing file properties using the phrase search.- `page` - A value used to set the page number, i.e. to retrieve certain file subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the file property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleFilesRouteService.find.expand(
    {searchQuery: '<search-phrase>'}
);               
```


### baasicArticleFilesRouteService.get() 

Parses get route; this route should be expanded with the Id of the file resource.


**Example**:
```js
baasicArticleFilesRouteService.get.expand(
    {id: '<file-id>'}
);               
```


### baasicArticleFilesRouteService.link() 

Parses link route; this URI template does not expose any additional options.


**Example**:
```js
baasicArticleFilesRouteService.link.expand({});              
```


### baasicArticleFilesRouteService.streams.get() 

Parses get route; this route should be expanded with id of desired file stream. Additional supported items are:- `width` - width of desired derived image.- `height` - height of desired derived image.


**Example**:
```js
baasicArticleFilesRouteService.streams.get.expand(
    {id: '<filename>'}
);               
```


### baasicArticleFilesRouteService.streams.create() 

Parses create route; this route should be expanded with the filename which indicates where the stream will be saved.


**Example**:
```js
baasicArticleFilesRouteService.streams.create.expand(
    {filename: '<filename>'}
);               
```


### baasicArticleFilesRouteService.streams.update() 

Parses update route; this route should be expanded with the id of the previously saved resource. Additional supported items are:- `width` - width of derived image to update.- `height` - height of derived image to update.


**Example**:
```js
baasicArticleFilesRouteService.streams.update.expand(
    {id: '<filename>'}
);               
```


### baasicArticleFilesRouteService.batch.unlink() 

Parses unlink route; this URI template does not expose any additional options.


**Example**:
```js
baasicArticleFilesRouteService.batch.unlink.expand({});              
```


### baasicArticleFilesRouteService.batch.update() 

Parses update route; this URI template does not expose any additional options.


**Example**:
```js
baasicArticleFilesRouteService.batch.update.expand({});              
```


### baasicArticleFilesRouteService.batch.link() 

Parses update route; this URI template does not expose any additional options.


**Example**:
```js
baasicArticleFilesRouteService.batch.link.expand({});              
```


### baasicArticleFilesRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleFilesRouteService.parse(
	'<route>/{?embed,fields,options}'
).expand(
	{embed: '<embedded-resource>'}
);
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.







