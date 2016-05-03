洽客前端规范 与 技术知识体系

## 规范

- [css编码规范](https://github.com/git-lt/qkfe/wiki/css-style-guid)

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