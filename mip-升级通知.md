各位站长和开发者好：

mip 开发团队将会长期致力于优化 mip 性能，提供更丰富的功能以及更流畅的 Web 体验，近期已经发布了 v2 版本的 mip，主要升级点如下：

1、优化 mip 性能
2、提供 mip-shell 内置组件，支持 mip 站点单页化
3、mip 内置组件功能升级

在近期（12.29 前）mip 团队会以小流量的方式逐步将线上 mip 站点的 mip.js 和 mip.css 进行 v1 到 v2 的版本升级。mip2 会向前兼容现有的所有存量的 mip 站点和组件，正常情况下所有的站点都能正常运行。但由于 mip 站点众多，我们无法一一回归测试，请各位站长和开发者关注并回归测试自己的站点和组件是否正常，如有任何问题，可以通过 mip QQ 群或 mip-support@baidu.com 邮件反馈给我们，我们会第一时间高优处理。

回归测试方法：

step1:
  
  将 mip 站点的 https://c.mipcdn.com/static/v1/mip.css 替换成 https://c.mipcdn.com/static/v2/mip.css
  将 mip 站点的 https://c.mipcdn.com/static/v1/mip.js 替换成 https://c.mipcdn.com/static/v2/mip.js

step2:

  验证 mip 站点的各项功能和组件是否正常

友情提醒：如果验证没有问题，各位站长可以先自行在站点内主动替换 mip 版本到 v2（mip.css 和 mip.js 需同时替换），详见 mip2 文档：https://www.mipengine.org/v2
