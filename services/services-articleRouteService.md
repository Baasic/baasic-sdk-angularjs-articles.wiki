# baasicArticleRouteService

Baasic Article Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Article Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicArticleRouteService.find() 

Parses find article route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing article properties using the phrase or BQL (Baasic Query Language) search.- `page` - A value used to set the page number, i.e. to retrieve certain article subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the article property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.- `startDate` - A value used to specify the article creation, publish or archive date date starting from which article resource collection should be returned.- `endDate` - A value used to specify the article creation, publish or archive date until (and including) which article resource collection should be returned.- `statuses` - Comma separated list of article statuses that specify where search should be done (Allowed statuses: Published, Draft and Archived).-  `tags` - A value used to restrict the search to article resources with these tags. Multiple tags should be comma separated.


**Example**:
```js
baasicArticleRouteService.find.expand(
	{searchQuery: '<search-phrase>'}
);               
```


### baasicArticleRouteService.get() 

Parses get article route which must be expanded with the Id of the previously created article resource in the system. Additional expand supported items are:- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.get.expand(
	{id: '<article-id>'}
);               
```


### baasicArticleRouteService.publish() 

Parses publish article route which must be expanded with the Id of the previously created article resource in the system.


**Example**:
```js
baasicArticleRouteService.publish.expand(
	{id: '<article-id>'}
);               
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
baasicArticleRouteService.parse(
	'<route>/{?embed,fields,options}'
).expand(
	{embed: '<embedded-resource>'}
);
```


### baasicArticleRouteService.subscriptions.section.subscribe() 

Parses get article section subscribe route which must be expanded with the username or email of the subscriber.


**Example**:
```js
baasicArticleRouteService.subscriptions.section.subscribe.expand(
    {username: '<userName>'}
);   
```


### baasicArticleRouteService.subscriptions.section.isSubscribed() 

Parses get article section isSubscribed route which must be expanded with the username or email of the subscriber.


**Example**:
```js
baasicArticleRouteService.subscriptions.section.isSubscribed.expand(
    {username: '<userName>'}
);   
```


### baasicArticleRouteService.subscriptions.unSubscribe.unSubscribe() 

Parses get article section unSubscribe route which must be expanded with the username or email of the subscriber.


**Example**:
```js
baasicArticleRouteService.subscriptions.section.unSubscribe.expand(
    {username: '<userName>'}
);   
```


### baasicArticleRouteService.subscriptions.article.subscribe() 

Parses get article subscribe route which must be expanded with the username or email of the subscriber.


**Example**:
```js
baasicArticleRouteService.subscriptions.article.subscribe.expand(
    {username: '<userName>'}
);   
```


### baasicArticleRouteService.subscriptions.article.isSubscribed() 

Parses get article isSubscribed route which must be expanded with the username or email of the subscriber.


**Example**:
```js
baasicArticleRouteService.subscriptions.article.isSubscribed.expand(
    {username: '<userName>'}
);   
```


### baasicArticleRouteService.subscriptions.article.unSubscribe() 

Parses get article unSubscribe route which must be expanded with the username or email of the subscriber.


**Example**:
```js
baasicArticleRouteService.subscriptions.article.unSubscribe.expand(
    {username: '<userName>'}
);   
```


### baasicArticleRouteService.subscriptions.tags.subscribe() 

Parses get article tags subscribe route which must be expanded with the username or email of the subscriber.


**Example**:
```js
baasicArticleRouteService.subscriptions.tags.subscribe.expand(
    {username: '<userName>'}
);   
```


### baasicArticleRouteService.subscriptions.tags.isSubscribed() 

Parses get article tags isSubscribed route which must be expanded with the username or email of the subscriber.


**Example**:
```js
baasicArticleRouteService.subscriptions.tags.isSubscribed.expand(
    {username: '<userName>'}
);   
```


### baasicArticleRouteService.subscriptions.tags.unSubscribe() 

Parses get article tags unSubscribe route which must be expanded with the username or email of the subscriber.


**Example**:
```js
baasicArticleRouteService.subscriptions.tags.unSubscribe.expand(
    {username: '<userName>'}
);   
```


### baasicArticleRouteService.ratings.get() 

Parses get article rating route which must be expanded with the Id of the previously created article rating resource in the system and the ArticleId. Additional expand supported items are:- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.ratings.get.expand(
        {
            articleId: '<article-id>'
            id: '<articleRating-id>'
        }
    );               
```


### baasicArticleRouteService.ratings.find() 

Parses find article rating route which can be expanded with additional options. Supported items are: - `articleId` - Id of the article.- `page` - A value used to set the page number, i.e. to retrieve certain article rating subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the article rating property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.ratings.find.expand(
	{articleId: '<article-id>'}
);               
```


### baasicArticleRouteService.ratings.findByUsername() 

Parses findByUser article rating route which can be expanded with additional options. Supported items are: - `articleId` - Id of the article.- `username` - A value that uniquely identifies a user which has created an article rating.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.ratings.findByUsername.expand({
    articleId: '<article-id>', 
    username: '<username>'
});
```


### baasicArticleRouteService.ratings.create() 

Parses create article rating route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.ratings.create.expand(
	{articleId: '<article-id>'}
);
```


### baasicArticleRouteService.ratings.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleRouteService.ratings.parse(
	'<route>/{?embed,fields,options}'
).expand(
	{embed: '<embedded-resource>'}
);
```


### baasicArticleRouteService.tags.find() 

Parses find article tags route which can be expanded with additional options. Supported items are: - `id` - Id of the article.- `searchQuery` - A string value used to identify article tag resources using the phrase search.- `page` - A value used to set the page number, i.e. to retrieve certain article tag subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the article tag property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.tags.find.expand({
    id: '<article-id>', 
    searchQuery: '<search-phrase>'
});
```


### baasicArticleRouteService.tags.get() 

Parses get article tags route which can be expanded with additional options. Supported items are: - `id` - Id of the article.					- `tag` - Article slug which uniquely identifies article tag resource that needs to be retrieved.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.tags.get.expand({
	id: '<article-id>', 
	tag: '<tag>'
});
```


### baasicArticleRouteService.tags.create() 

Parses create article tag route; this URI template should be expanded with the tag and Id of the article.


**Example**:
```js
baasicArticleRouteService.tags.create.expand({
    id: '<article-id>', 
    tag: '<tag>'
});
```


### baasicArticleRouteService.tags.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleRouteService.tags.parse(
	'<route>/{?embed,fields,options}'
).expand(
	{embed: '<embedded-resource>'}
);
```


### baasicArticleRouteService.comments.find() 

Parses find article comments route which can be expanded with additional options. Supported items are:- `articleId` - Id of the article.- `searchQuery` - A string value used to identify article comment resources using the phrase search.- `page` - A value used to set the page number, i.e. to retrieve certain article comment subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the article comment property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.- `statuses` - Comma separated list of article comment statuses that specify where search should be done (Allowed statuses: Approved, Spam, Reported, Flagged and UnApproved).


**Example**:
```js
baasicArticleRouteService.comment.find.expand({
  articleId: '<article-id>',
  searchQuery: '<search-phrase>'
});
```


### baasicArticleRouteService.comments.get() 

Parses get article comments route which can be expanded with additional options. Supported items are:- `articleId` - Id of the article.- `id` - Id which uniquely identifies article comment resource that needs to be retrieved.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.comments.get.expand({
  articleId: '<article-id>',
  id: '<comment-id>'
});
```


### baasicArticleRouteService.comments.create() 

Parses create article comments route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.comments.create.expand({
    id: '<article-id>'
});
```


### baasicArticleRouteService.comments.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleRouteService.comments.parse(
  '<route>/{?embed,fields,options}').expand({
  embed: '<embedded-resource>'
});
```


### baasicArticleRouteService.comments.replies.find() 

Parses find article comment replies route which can be expanded with additional options. Supported items are:- `articleId` - Id of the article.- `commentId` - Id of the parent comment.- `searchQuery` - A string value used to identify article comment reply resources using the phrase search.- `page` - A value used to set the page number, i.e. to retrieve certain article comment reply subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the article comment reply property to sort the result collection by.- `embed` - Comma separated list of resources to be contained within the current representation.- `statuses` - Comma separated list of article comment statuses that specify where search should be done (Allowed statuses: Approved, Spam, Reported, Flagged and UnApproved).


**Example**:
```js
baasicArticleRouteService.comment.replies.find.expand({
  articleId: '<article-id>',
  commentId: '<comment-id>',
  searchQuery: '<search-phrase>'
});
```


### baasicArticleRouteService.comments.replies.get() 

Parses get article comment reply route which can be expanded with additional options. Supported items are:- `articleId` - Id of the article.- `commentId` - Id of the parent comment.- `id` - Id which uniquely identifies article comment reply resource that needs to be retrieved.- `embed` - Comma separated list of resources to be contained within the current representation.


**Example**:
```js
baasicArticleRouteService.comments.replies.get.expand({
  articleId: '<article-id>',
  commentId: '<comment-id>',
  id: '<comment-reply-id>'
});
```


### baasicArticleRouteService.comments.replies.create() 

Parses create article comment reply route; this URI template should be expanded with the:- `articleId` - Id of the article.- `commentId` - Id of the parent comment.


**Example**:
```js
baasicArticleRouteService.comments.replies.create.expand({
  articleId: '<article-id>',
  commentId: '<comment-id>'  
});
```


### baasicArticleRouteService.comments.replies.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicArticleRouteService.comments.replies.parse(
  '<route>/{?embed,fields,options}').expand({
  embed : '<embedded-resource>'
});
```


### baasicArticleRouteService.acl.get() 

Parses get article acl route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.acl.get.expand(
	{id: '<article-id>'}
);
```


### baasicArticleRouteService.acl.update() 

Parses update article acl route; this URI template should be expanded with the Id of the article.


**Example**:
```js
baasicArticleRouteService.acl.update.expand(
	{id: '<article-id>'}
);
```


### baasicArticleRouteService.acl.deleteByUser() 

Parses deleteByUser article acl route which can be expanded with additional options. Supported items are:- `id` - Id of the article.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified user and article resource.- `user` - A value which uniquely identifies user for which ACL policy needs to be removed.


**Example**:
```js
baasicArticleRouteService.acl.deleteByUser.expand({
    id: '<article-id>', 
    accessAction: '<access-action>', 
    user: '<username>'
});
```


### baasicArticleRouteService.acl.deleteByRole() 

Parses deleteByUser article acl route which can be expanded with additional options. Supported items are:- `id` - Id of the article.- `accessAction` - Action abbreviation which identifies ACL policy assigned to the specified role and article resource.- `role` - A value which uniquely identifies role for which ACL policy needs to be removed.


**Example**:
```js
baasicArticleRouteService.acl.deleteByRole.expand({
    id: '<article-id>', 
    accessAction: '<access-action>', 
    role: '<role-name>'
});
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https://github.com/Baasic/baasic-rest-api/wiki) for detailed information about available Baasic REST API end-points.
 - [URI Template](https://github.com/Baasic/uritemplate-js) syntax enables expanding the Baasic route templates to Baasic REST URIs providing it with an object that contains URI parameters.
 - All end-point objects are transformed by the associated route service.







