开发 MIP2 的过程中，允许使用 ES5, ES2015, ES2016+ 等语法，但是由于 MIP2 需要控制编译后的代码体积，没有引入 transform-runtime，所以也就没有引入 core-js 的 Polyfill，MIP2 引入了一些常用的 Polyfill 以满足开发需求。

目前提供了以下 Pollyfill:

- Promise
- Object.assign
- fetch
- fetchJSON

MIP2 可以用所有的 ES5 的语法：[http://kangax.github.io/compat-table/es5/](http://kangax.github.io/compat-table/es5/)

关于 ES2015+，可以查看 [http://kangax.github.io/compat-table/es6/](http://kangax.github.io/compat-table/es6/)

- 首先：`babel6 + core-js` 如果都不支持的特性，在 MIP2 开发中不允许出现
- 由于 MIP2 构建没有引入 `core-js`，所以就算在[表格](http://kangax.github.io/compat-table/es6/)中列出的 `babel6 + core-js` 能支持的特性，在 MIP2 中也不一定能用。

可以通过表格列出的信息确认，哪些特性不能在 MIP2 中被使用：

<img width="665" alt="50b832df278fb5d82e6c93a566978ff4" src="https://user-images.githubusercontent.com/3365978/42432295-71e92888-837c-11e8-8e97-75715f78699d.png">

1. 找到 `babel6 + core-js` 列
2. 点开左边的具体特性查看详细情况，找到 `babel6 + core-js` 这列中对应的项是否标有 `[8]`，标有 `[8]` 的代表依赖 core-js，所以不能在 MIP2 中使用。

