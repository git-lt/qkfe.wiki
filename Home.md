洽客前端规范 与 技术知识体系

[洽客技术博客](http://git-lt.github.io/qkfe/)

[静态项目示例](https://github.com/git-lt/qiakr_demo)

## 规范

- [CSS编码规范](https://github.com/git-lt/qkfe/wiki/css-style-guid)
- [JavaScript编码规范](https://github.com/git-lt/qkfe/wiki/javascript-style-guide)
- [HTML编码规范](https://github.com/git-lt/qkfe/wiki/html-style-guide)
- [Hybrid交互规范](http://coderlt.coding.me/2015/10/27/HybridApp-Doc/)
- [移动端开发技巧汇总](http://coderlt.coding.me/2016/02/24/Front-end-sharing/)
- [无线端最佳字体设置](https://github.com/git-lt/qkfe/wiki/font-family)
- JS模块编写和管理规范
- CSS模块编写和管理规范
- 项目目录结构规范


## 组件

### PC端

#### 公共组件

- [uiLoading 加载提示](http://git-lt.github.io/2016/03/01/uiLoading-readme/)
- [pagination 分页](http://git-lt.github.io/2016/02/24/bs-pagination/)
- [select2 下拉框](http://select2.github.io/examples.html)
- [dialog 弹出层](http://aui.github.io/artDialog/doc/index.html)
- [kindeditor 富文本编辑器](http://kindeditor.net/docs/usage.html)
- [qrcode 二维码生成](http://code.ciaoca.com/javascript/qrcode/)
- [ECharts 百度图表](http://echarts.baidu.com/index.html)
- [webuploader 文件上传](http://fex.baidu.com/webuploader/getting-started.html)
- [toastr 消息提醒](http://www.jqcool.net/demo/201406/jquery-toastr/demo.html)
- [artTemplate 模板](http://aui.github.io/artTemplate/)
- [nice validator 表单验证](http://validator.niceue.com/)



#### 业务组件

- 门店选择弹框
- 商品选择弹框
- 导购选择弹框
- 省市区选择
- 日期时间选择

### H5端

#### 公共组件

- [弹出层](http://git-lt.github.io/qiakr_demo/weui/dialog.html) 包含 dialog toast offcanvas loading actions
- 消息提示：notification
- 选项卡：tabs
- 折叠面板：accordion
- 搜索：searchbar
- 表单验证：validator
- 图片上传：imguploader
- 图片延迟加载：lazyload
- 类型,平台和环境检测
- 本地存储 cookie.js store.js
- 手势处理
- 无限加载
- 下拉刷新与上拉加载


#### 业务组件

- 登录

## 工具与优化

- [资源与工具](https://github.com/AlloyTeam/Mars/tree/master/tools)
- [前端优化不完全指南](http://aotu.io/notes/2016/03/16/optimization/)
- JavaScript编程技巧与优化

## 无线端疑难杂症速查参考

- [移动Web应用开发入门指南](https://github.com/maxzhang/maxzhang.github.com/issues/32)
- [手Q Mobile开发经验沉淀](https://github.com/imweb/mobile)
- [iOS与Android平台上问题列表](https://github.com/AlloyTeam/Mars/tree/master/issues)
- [微信内置浏览器WebApp开发，踩坑](https://github.com/maxzhang/maxzhang.github.com/issues/31)

## 关于fixed

- [移动端web页面使用position:fixed问题总结](https://github.com/maxzhang/maxzhang.github.com/issues/2)
- [解决position:fixed自适应BUG](https://github.com/maxzhang/maxzhang.github.com/issues/11)


---

## 切图指引

### PC端

基于BootstrapUI框架[UBOLD](http://view.jqueryfuns.com/%E9%A2%84%E8%A7%88-/2015/11/13/bd8e8c6b10cca97713963f286eabd735/)

资源依赖：

```
<link href="http://static.qiakr.com/source/qk.common.min.css" rel="stylesheet" type="text/css">
<script src="http://static.qiakr.com/source/jquery.min.js"></script>
<script src="http://static.qiakr.com/source/qk.common.min.js"></script>
```

公共组件库相关样式 `qk.common.css`

```
- bootstrap.min.css 源主框架样式库
- core.min.css 框架自定义样式库
- dialog.css 弹出层样式
- toastr.css 消息框样式
- uiLoading.css 加载指示器样式
- select2.css 下拉框样式
```

公共组件库`qk.common.js`(依赖于 jquery) 

```
1. dialog 对话框
2. toastr 消息提示
3. uiLoading 加载提示
4. artTemplate 模板
5. bootstrap 框架基础组件
6. pagination 分页组件
7. select2 下拉组件
8. core.js 框架初始化相关
```

### 无线端

资源依赖

```
<link href="css/style.css" rel="stylesheet" type="text/css">
<link href="css/weui.css" rel="stylesheet" type="text/css">
<script src="http://static.qiakr.com/js/qk.mall.min.js"></script>
```
weui详情文档见[weui官方文档](https://github.com/weui/weui/wiki)

### CDN部分资源

```
{
	jquery: "http://static.qiakr.com/plugins/jquery2.0.min",
  jquery_1_9:'http://static.qiakr.com/js/jquery-1.9.1.min',
  cookie: "http://static.qiakr.com/plugins/jquery.cookie.min",
  avalon:"avalon",
  mmHistory:"http://static.qiakr.com/source/avalon/mmHistory",
  mmPromise:"http://static.qiakr.com/source/avalon/mmPromise",
  mmRouter:"http://static.qiakr.com/source/avalon/mmRouter",
  common:'http://static.qiakr.com/source/qk.common.min',
  utils:'qk.utils',

  moment:'http://static.qiakr.com/plugins/moment',
  maxlength:"http://static.qiakr.com/source/bootstrap_maxlength/bootstrap-maxlength.min",
  tagsinput:"http://static.qiakr.com/source/bootstrap_tagsinput/bootstrap-tagsinput.min",
  summernote:"http://static.qiakr.com/source/summernote/summernote.min",
  webuploader: "http://static.qiakr.com/js/webuploader.min",
  io: "http://static.qiakr.com/js/socket.io",
  daterangepicker: "http://static.qiakr.com/plugins/daterangepicker2",
  niceV:'http://static.qiakr.com/plugins/jquery.validator',
  validate:'http://static.qiakr.com/plugins/jquery.validate.min',
  location:'http://static.qiakr.com/js/location',

  swiper:'http://static.qiakr.com/plugins/swiper.min',
  charcount:'http://static.qiakr.com/plugins/jquery.charcount',
  qrcode:'http://static.qiakr.com/wx/qrcode',
  jqueryui:'http://static.qiakr.com/plugins/jquery-ui.min',

  xss:'http://static.qiakr.com/source/xss',
}
```