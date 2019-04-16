The Typescript version of t-koa is slightly different, you need to understand some types of values to work better.

## Context
### API
- ctx.req [object]
- ctx.res [object]
- ctx.request [object]
- ctx.response [object]
- ctx.state [object]
- ctx.app [app(object)]
- ctx.app.emit [function]
- ctx.cookies.get(name，[options])
- ctx.cookies.set(name, value, [options])
- ctx.throw([status], [msg], [properties])
- ctx.assert(value, [status], [msg], [properties])
- ctx.respond [boolean]

#### Request aliases
The following accessors and alias Request equivalents:

* ctx.header
* ctx.headers
* ctx.method
* ctx.method=
* ctx.url
* ctx.url=
* ctx.originalUrl
* ctx.origin
* ctx.href
* ctx.path
* ctx.path=
* ctx.query
* ctx.query=
* ctx.querystring
* ctx.querystring=
* ctx.host
* ctx.hostname
* ctx.fresh
* ctx.stale
* ctx.socket
* ctx.protocol
* ctx.secure
* ctx.ip
* ctx.ips
* ctx.subdomains
* ctx.is()
* ctx.accepts()
* ctx.acceptsEncodings()
* ctx.acceptsCharsets()
* ctx.acceptsLanguages()
* ctx.get()