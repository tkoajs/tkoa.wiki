The Typescript version of t-koa is slightly different, you need to understand some types of values to work better.

## Context
### API
* ctx.req [object]
* ctx.res [object]
```
res.statusCode [number]
res.writeHead()
res.write()
res.end()
```
* ctx.request [object]
* ctx.response [object]
* ctx.state [object]
* ctx.app [app(object)]
* ctx.app.emit [function]
* ctx.cookies.get(name，[options])
* ctx.cookies.set(name, value, [options])
* ctx.throw([status], [msg], [properties])
* ctx.assert(value, [status], [msg], [properties])
* ctx.respond [boolean]

#### Request aliases
The following accessors and alias Request equivalents:

* ctx.header [object]
* ctx.headers [object]
* ctx.method [string]
* ctx.method=
* ctx.url [string]
* ctx.url=
* ctx.originalUrl [string]
* ctx.origin [string]
* ctx.href [string]
* ctx.path [string]
* ctx.path=
* ctx.query [object]
* ctx.query=
* ctx.querystring [string]
* ctx.querystring=
* ctx.host [string]
* ctx.hostname [string]
* ctx.fresh [boolean]
* ctx.stale [boolean]
* ctx.socket [object]
* ctx.protocol [string]
* ctx.secure [boolean]
* ctx.ip [string]
* ctx.ips [object]
* ctx.subdomains [object]
* ctx.is()
* ctx.accepts()
* ctx.acceptsEncodings()
* ctx.acceptsCharsets()
* ctx.acceptsLanguages()
* ctx.get()

#### Response aliases
The following accessors and alias Response equivalents:
* ctx.body
* ctx.body=
* ctx.status
* ctx.status=
* ctx.message
* ctx.message=
* ctx.length=
* ctx.length
* ctx.type=
* ctx.type
* ctx.headerSent
* ctx.redirect()
* ctx.attachment()
* ctx.set()
* ctx.append()
* ctx.remove()
* ctx.lastModified=
* ctx.etag=