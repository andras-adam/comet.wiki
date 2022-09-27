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
Finally, add some routes and export a fetch handler in your entry file, such as `index.ts`
```ts
import { comet, useRoute } from '@neoaren/comet'

useRoute({ pathname: '/api', method: 'GET' }, event => {  
  return event.reply.ok({ message: 'Hello world!' })  
})

export default { fetch: comet() }
```
And that's it, you can start developing your serverless application!

### Dependencies
Comet currently depends on [zod][zod-url] for schema validation and type support. It is at the moment mandatory to have zod installed alongside Comet.

[wrangler-url]: https://developers.cloudflare.com/workers/wrangler/get-started/
[zod-url]: https://github.com/colinhacks/zod
