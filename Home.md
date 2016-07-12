# 腾讯云&慧科合作 Node 课程系列 - 项目7

##本仓库为 Node 课程系列「项目 7」源码。包含以下功能完整实现：

1. RESTful风格设计API；
2. 部署API Gateway服务，访问项目1~6所有的API；
3. 增加安全验证机制，通过Basic Authentication才能访问所有的API。

## 实现过程中遇到的坑：
* 把不同的请求路由到不同的IP或DNS上，需要考虑不同的请求类型；
* 在不确定请求类型时，可以使用epxress的use()方法进行路由处理；
* 在做转发请求时，不能使用bodyParser等中间件，这些中间件会改变req的初始结构，就不能再使用pipe方法；
* 在request（https://github.com/request/request） 模块中，可以使用pipe方法进行数据流传输，可以把method/headers/entity-body data一起传输给下一个请求；
* 若不使用pipe方法进行数据流传输，在处理post发送的数据时会产生一些坑（multipart/form-data,还需要一个boundary），需要具体判断传输的数据类型，并取得相应的数据随后进行转发，而不同的数据类型需要经过不同的方式获取；
* 针对不同的发送数据类型进行特殊处理，写出来的代码不是优雅，不如使用pipe，只需根据RESTful模式，重新定义请求的方式即可。

微服务：http://kb.cnblogs.com/page/521880/
RESTful:http://www.ruanyifeng.com/blog/2011/09/restful