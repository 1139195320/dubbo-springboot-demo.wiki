Welcome to the dubbo-springboot-demo wiki!

api：项目对外暴露接口的模块，内部不可引用。

bpi：项目内部使用的接口，外部无法访问。

app：项目的启动类，存放controller。

common：存放项目的dto，外部需要则引用。

repository：项目的仓储文件，存放项目的entity和仓储层，项目内部使用。