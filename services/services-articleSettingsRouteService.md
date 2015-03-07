# baasicArticleSettingsRouteService





* * *

### baasicArticleSettingsRouteService.get() 

Parses get article settings route; this URI template doesn't expose any additional properties.


**Example**:
```js
baasicArticleSettingsRouteService.permissions.get.expand({id: "articleId"});               
```


### baasicArticleSettingsRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [github](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleSettingsRouteService.parse("route/{?embed,fields,options}").expand({embed: "embeddedResource"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

**Overview:** Article settings route service.


