Some setups might require multiple separate servers to be running. This can be achieved by passing a `name` property to the `comet()` function, and all `use` functions accept a `server` property. All routes, middleware, etc. will only be registered to the specified server, or the default one named "main" if no server is provided.

```ts
useRoute({
  server: 'my-server'
}, event => { /* ... */ })

export default {
  fetch: comet({ name: 'my-server' })
}
```
