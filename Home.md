Welcome to the Comet documentation!

### Getting started

If you want to start from scratch, create a new Cloudflare Workers project via [Wrangler][wrangler-url]
```bash
wrangler init
```
Then install this library from the npm package registry
```bash
npm install @neoaren/comet
```
Finally, export a fetch handler in your entry file, such as `index.ts`
```ts
export default { fetch: comet() }
```
And that's it, you can start developing your serverless application!

[wrangler-url]: https://developers.cloudflare.com/workers/wrangler/get-started/
