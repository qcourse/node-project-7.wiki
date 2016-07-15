# 腾讯云&慧科合作 Node 课程系列 - 项目7

###本仓库为 Node 课程系列「项目 7」源码。包含以下功能完整实现：

1. RESTful风格设计API
2. 部署API Gateway服务，访问项目1~6所有的API
3. 增加安全验证机制，通过Basic Authentication才能访问所有的API

代码结构：
> 
* config/authConfig.js 授权用户名单配置
* config/proxyConfig.js 转发服务器信息配置
* middlewares/basicAuth.js 授权验证处理
* routes/index.js 路由配置
* package.json 项目配置文件
* server.js 请求处理

###本次课程要点：Auth；RESTful；微服务。

##1.Basic Auth
###安装
```
$npm intall basic-auth
```
###介绍
- basicAuth(req)将req.headers.authorization中解析出用户输入的用户名和密码。在http头部的auth信息表现为：“Basic [base64.encode.string]”（关于编码规则的一些信息可看：http://www.cnblogs.com/syfwhu/p/5125327.html）。
- 可以针对某些路径下的访问使用auth处理。

##2.RESTful

RESTful为一种软件架构风格，设计风格而不是标准，只是提供了一组设计原则和约束条件。它主要用于客户端和服务器交互类的软件。基于这个风格设计的软件可以更简洁，更有层次，更易于实现缓存等机制。

Restful 架构最早由 Roy Thomas Fielding 于 2000 年在其毕业论文中提出， Roy博士是HTTP协议规范的主要编写者之一。它是目前三种主流 Web 服务交互方案之一，因其结构清晰、易于理解和易扩展等 优点，越来越受到众多网站系统的青睐。
RESTful最重要的原则是客户端和服务器间的交互在请求之间是无状态的，但每个请求都必须包含理解请求所必须的信息，所以RESTful以请求方式(get/post/put/delete)来区分资源的操作方式，在URI中不应包含动词。

RPC样式架构关注点在于方法，它忽略HTTP的大部分特性，且仅支持post方法。Leonard Richardson和Sam Ruby提出了REST-RPC混合架构。REST-RPC混合web服务不使用信封包装方法、参数和数据，而是直接通过HTTP传输数据，与REST样式类似。但它不使用标准的HTTP方法操作资源，在HTTP请求的URI部分存储方法信息。

在设计 API 时，需要遵循以下标准： 

1. API 符合开发者需要，并且容易测试； 
2. API 易于使用，同时具备可扩展性； 
3. API 具有灵活性，对上层调用是透明的； 
4. 当数据量太大时，不可能全部返回给客户端，应当提供合理的参数，返回恰当的查询结果；
5. 服务器对用户进行良好的信息反馈（标准的状态码和恰当的提示信息）。
**Restful API是面向资源的，所有操作都是由 HTTP 动词(get/put/post/delete)实现，API中一般不含动词。**

##3.微服务

微服务架构是一种特定的软件应用程序设计方式——将大型软件拆分为多个独立可部署服务组合而成的套件方案。简而言之，微服务架构风格是一类将单一应用程序作为由众多小型服务构成之套件加以开发的方式，其中各项服务都拥有自己的进程并利用轻量化机制（通常为HTTP源API）实现通信。这些服务围绕业务功能建立而成，且凭借自动化部署机制实现独立部署。这些服务匹配一套最低限度的中央式管理机制，且各服务可通过不同编程语言编写而成并使用不同的数据存储技术。
微服务架构即以服务套件的形式构建应用程序。除了各服务能够单独进行部署与规模伸缩之外，每项服务还具备牢固的模块边界，甚至允许我们在不同的服务当中使用不同的编程语言进行代码编写。另外，各服务亦可由不同团队负责管理。这就为开发和维护工作带来了很大的便利！

##4.实现过程中遇到的坑：
* 把不同的请求路由到不同的IP或DNS上，需要考虑不同的请求类型；
* 在不确定请求类型时，可以使用epxress的use()方法进行路由处理；
* 在做转发请求时，不能使用bodyParser等中间件，这些中间件会改变req的初始结构，就不能再使用pipe方法；
* 在request（https://github.com/request/request） 模块中，可以使用pipe方法进行数据流传输，可以把method/headers/entity-body data一起传输给下一个请求；
* 若不使用pipe方法进行数据流传输，在处理post发送的数据时会产生一些坑（multipart/form-data,还需要一个boundary），需要具体判断传输的数据类型，并取得相应的数据随后进行转发，而不同的数据类型需要经过不同的方式获取；
* 针对不同的发送数据类型进行特殊处理，写出来的代码不是优雅，不如使用pipe，只需根据RESTful模式，重新定义请求的方式即可；

微服务：http://kb.cnblogs.com/page/521880/
RESTful:http://www.ruanyifeng.com/blog/2011/09/restful
