### Introduction

Middleware make it easy to reuse functionality between routes without duplicating code. They can be global or local, and run before or after the route handler. The middleware and the response handler together form the middleware chain. The next handler in the chain must always be called with the `event.next()` function, unless a response was sent from the handler.

### Before vs. after
Middleware can run `before` or `after` a route handler. The `before` middleware can send a response the same way as route handlers can, this will interrupt the middleware chain and skip the remaining `before` handlers as well as the route handler. The `after` middleware will always run regardless of any response that was sent as they can only observe the response and cannot modify it any longer.

### Global vs. local
Global middleware can be registered with the `useBefore()` and `useAfter()` functions and will run in the order they are registered, while local middleware need to be created with the `middleware()` function and passed to the `useRoute()`-s `before` and `after` arrays in the order they need to be called. Global middleware will always run before and after any request is handled, regardless of whether a route handler is found for said request. This allows e.g. the quick and easy logging of incoming requests and their responses.

### Built-ins
There are several built-in middleware, including CORS and request validation ones. See their individual documentation to see how they can be configured. In the middleware chain they usually run after the global `before` middleware, but before the local `before` ones.

### Basic usage

```ts
useBefore(event => {
  console.log('Global "before" mw running')
  return event.next()
})

useAfter(event => {
  console.log('Global "after" mw running')
  return event.next()
})

const before = middleware(event => {
  console.log('Local "before" mw running')
  return event.next()
})

const after = middleware(event => {
  console.log('Local "after" mw running')
  return event.next()
})

useRoute({
  pathname: '/',
  method: Method.GET,
  before: [ before ],
  after: [ after ]
}, event => {
  console.log('Route handler running')
  return event.reply.ok({ success: true })
})

// Expected output of GET /

// Global "before" mw running
// Local "before" mw running
// Route handler running
// Local "after" mw running
// Global "after" mw running
```

### Naming
Middleware can optionally have a name to help identify them better by using the `name` parameter in their optional `options` object.
```ts
const logger = middleware({ name: 'Logger' }, event => event.next())
```

### Extending the event
The same event data is passed to each handler in the middleware chain, thus a field added to the event object will be persisted between handlers. However, this on its own will cause type errors that can only be suppressed with `@ts-ignore` comments. As a better solution local before middleware can take an `extension` parameter in their optional `options` object. A [zod][zod-url] object schema can be used to describe the extension. The types of these extensions from local before middleware will be accumulated and added to the route handler's event type.
```ts
const logger = middleware({ name: 'Logger', extension: z.object({ logId: z.number() }) }, event => {
  event.logId = logToRemoteLoggerService()
  return event.next()
})

const auth = middleware({ name: 'Authentication', extension: z.object({ user: z.instanceof(User) }) }, event => {
  event.user = new User()
  return event.next()
})

useRoute({ pathname: '/', method: Method.GET, before: [ logger, auth ] }, event => {
  event.logId // inferred as number
  event.user // inferred as User
  return event.reply.ok()
})
```

[zod-url]: https://github.com/colinhacks/zod
