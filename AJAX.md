# AJAX
Trio.AJAX provides a way to intercept all network request globally.

# Content
- [interceptAllRequest] (#interceptallrequest-callback-)
- [interceptAllResponse] (#interceptallresponse-callback-)

# API
All API below are accessed thru:
```js
Trio.AJAX.*
```
***
#### interceptAllRequest( callback )
Intercept all requests from Trio.Resource

| Parameter     | Type                | Description                                       |
| ------------- | ------------------- | ------------------------------------------------- |
| callback      | Function( request ) | Callback invoked with the request object as input |

Sample:
```js
Trio.AJAX.interceptAllRequest(function(request) {
    request.setHeader("SOME-API-KEY", 'ncMF8IdvlKyiQsTuIv5');
});
```
***
#### interceptAllResponse( callback )
Intercept all response from Trio.Resource

| Parameter     | Type                 | Description                                        |
| ------------- | -------------------- | -------------------------------------------------- |
| callback      | Function( response ) | Callback invoked with the response object as input |

Sample:
```js
Trio.AJAX.interceptAllResponse(function(response) {
    return JSON.parse(response.text);
});
```