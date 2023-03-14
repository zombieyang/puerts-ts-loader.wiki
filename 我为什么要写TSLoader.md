### 在社区高频出现的Typescript/加载问题
普洱项目组有一个重要理念：对于不同项目组会有不同实现的功能，普洱一概不提供。一是为了保证普洱的灵活性，二也是控制我们自身的开发成本。

因此，典型的比如JS加载方面，普洱只提供了`ILoader`和`DefaultLoader`；TS编译方面，普洱只提供了引擎API的dts生成。

这两个部分并不难学，网上资料也很多。但对于PuerTS服务的主要用户：游戏开发者来说，多少有些陌生，必然会带来一些学习成本与踩坑的可能性。除此之外，因为Unity对于TS来说也是一个新环境，Unity与TS的结合、Unity与NodeJS的结合，都会产生许多问题。我总结了一些如下：

1. debugpath是什么？怎么用？
1. ESM和CommonJS有什么区别？webpack/tsconfig里该如何配置？
2. source-map怎么支持？
3. 如何在console处实现点击ts路径跳转？
4. node_modules里的包的如何加载？

### WebGL下的特殊情况
WebGL上，尤其是在小游戏环境时，无法用loader加载并执行JS字符串。因此需要另外编写JS管理逻辑，具体来说是需要收集到可能用到的所有JS。

并且，由于无法劫持全局`require`，普洱有许多能力受到限制。

### 无法形成规范的第三方包结构
普洱自己的生态其实非常有潜力，有非常多的社区大佬为普洱做过贡献。但普洱的环境下，在写第三方包时有个难以处理的问题：如何在一个包里同时带有C#和TS代码？

在没有一个统一的TS处理与加载方式时，对于包的使用者来说，就得为每一个包编写TS编译/加载逻辑。如果每个包使用的结构不一样，其理解成本与维护成本的增长是很头痛的。

## TSLoader做了什么
首先，为了解决上述问题，必须要有一个东西负责`加载`相关的职能。但我们始终要保持灵活性，不涉足定制化需求高的部分。

所以，TSLoader所提供的，首先是一个统一的**仅Editor下**的Loader。使用该Loader时，你可以直接`ExecuteModule`或者`import`ts文件，TSLoader会实时帮你执行TS编译。这样，就解决了大部分TS加载学习成本的问题。

其次，TSLoader提供一套在Assets下存放ts的标准，TSLoader将`tsconfig.json`视为一个类似asmdef的角色，将附近的ts组织起来。上述直接加载ts文件的步骤所填的ts文件路径，即是ts文件相对于tsconfig的路径。这个tsconfig搜寻的能力不限于Assets目录，也可以是Assets外的。这样，就解决了第三方包存放JS的问题，解决了使用node_modules的难题，也解决了WebGL下构建组件收集所有ts文件的难题。基于该标准，TSLoader也提供了接口将所有TS编译为JS，让开发者可以编写构建脚本，将JS打包为发布资源。

最后，TSLoader还提供了一个链式添加Loader的能力。这个能力能在Runtime下作用。这样TSLoader就完全不会干扰运行时逻辑，同时还让开发者的加载逻辑可以更有条理地组织。

## TSLoader使用
TSLoader目前代码和指引都在github上。puerts-webgl也已经实装了该TSLoader，欢迎大家使用。