# baasicArticleSettingsRouteService

Baasic Article Settings Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Article Settings Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services  use the same function names as their corresponding services.



* * *

### baasicArticleSettingsRouteService.get() 

Parses get article settings route; this URI template doesn't expose any additional properties.


**Example**:
```js
baasicArticleSettingsRouteService.permissions.get.expand({id: '<article-id>'});               
```


### baasicArticleSettingsRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.

Deprecated: true


**Example**:
```js
baasicArticleSettingsRouteService.parse('<route>/{?embed,fields,options}').expand({embed: '<embedded-resource>'});
```



* * *

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

