Comet ships with built-in support for [Cross-Origin Resource Sharing (CORS)][cors-url]. CORS headers can be configured globally for the entire server or for a single pathname with the `useCors` hook. The settings from the hook will always override the global settings. The default configuration follows a zero-tolerance policy and permits no origins, methods, headers, exposed headers and credentials, and allows a 24 hour maximum age for cached preflight responses. The options can be specified with an array of strings, comma separated values, single values or the `*` wildcard.

```ts
useCors({
  pathname: '/api/users/auth',
  origins: 'https://example-a.com',
  maxAge: 2400
})

export default {
  fetch: comet({
    cors: {
      origins: [ 'https://example-a.com', 'https://example-b.com' ],
      methods: [ 'GET', 'POST', 'DELETE' ],
      headers: '*',
      exposedHeaders: '*',
      credentials: false,
      maxAge: 7200
    }
  })
}
```

[cors-url]: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
