Routes are the backbone of your server, they are the endpoints that can be called by clients.

### Using routes
Routes can easily be set up via the `useRoute()` function, which takes an `options` object and a `handler` function to process the event and provide a response.
```ts
useRoute({
  method: Method.GET,
  pathname: '/api'
}, event => {
  return event.reply.ok({ message: 'Hello world!' })
})
```

### Event handling
Events contain data about the request such as method, pathname, headers, body, etc. The handler must return a reply via one of the built-in methods (e.g. `event.reply.ok()`, `event.reply.badRequest()`) or a `Promise` that resolves to such a reply.
```ts
useRoute({
  method: Method.GET,
  pathname: '/api'
}, async event => {
  try {
    await longRunningProcess()
    return event.reply.ok()
  } catch (error) {
    return event.reply.internalServerError(error)
  }
})
```

### Advanced routing
Routing in this library is powered by the [URL Pattern API][url-pattern-api-url], which allows for a variety of routing patterns from simple path parameters to complex capture groups and wildcards.
```ts
useRoute({
  method: Method.GET,
  pathname: '/api/users/:userId' // Path parameter of one segment
}, event => {
  console.info(event.params.userId) // e.g.: '123'
  return event.reply.ok()
})
```

### Compatibility dates for versioning routes
The `useRoute` functions can take a `compatibilityDate` parameter with a value in the format `YYYY-MM-DD`, allowing clients to pick the version of the route they wish to call by including the `x-compatibility-date` header in their request. The latest version that is still older than the compatibility date specified in the header will run. Routes without a specified compatibility date will be considered the "default" and will be used if no `x-compatibility-date` header is present on a request or if there is no other match. Requests with a future compatibility date will be rejected with a `400` response.
```ts
useRoute({
  method: Method.GET,
  pathname: '/api/signin',
  compatibilityDate: '2022-04-20'
}, event => { /* ... */ })
```

[url-pattern-api-url]: https://developer.mozilla.org/en-US/docs/Web/API/URL_Pattern_API
