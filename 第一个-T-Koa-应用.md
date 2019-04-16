## 第一个 T-Koa 应用
### 开始
在本章中，你将会学习到如何创建一个 **T-Koa 应用**。

首先，你需要初始化一个 node.js 项目并安装最新版本的 typescript 和 t-koa。

```shell
$ npm init
$ npm i tkoa
$ npm i typescript
```

接下来，你需要创建一个 `index.ts` 文件。

并在 `index.ts` 内写入如下内容：

```typescript
//导入 tkoa
import tKoa = require('tkoa');

// 定义借口
interface ctx {
    response: {
        end: Function
    }
}

const app = new tKoa();

// 响应
app.use((ctx: ctx) => {
    ctx.response.end('Hello T-koa!');
});

app.listen(3000);
```

在终端中输入：
```shell
$ tsc -t es6 -m commonjs index.ts
$ node index.js
```

现在你可以打开浏览器，并访问 `localhost:3000`，就可以看到响应结果了。