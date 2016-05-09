## 前言
HTML作为描述网页结构的超文本标记语言，一直有着广泛的应用。本文档助力于编写清晰的逻辑结构和布局，通过保持代码风格和传统的一致性，减少遗留系统维护的负担，提升代码的可读性，确保优化的页面加载、性能以及可维护的代码。

## 原则
1. **规范** 保证您的代码规范，趋html5，远xhtml，保证结构表现行为相互分离。
2. **简洁** 保证代码的最简化，避免多余的空格、空行，保持代码的语义化，尽量使用具有语义的元素，避免使用样式属性和行为属性。任何时候都要用尽量简单、尽量少的元素解决问题。
3. **实用** 遵循标准，但是不能以牺牲实用性为代价。
4. **忠诚** 选择一套规范，然后始终遵循。不管代码由多少人参与，都应该看起来像一个人写的一样。

## 基本模板

### PC端模板
```
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="renderer" content="webkit">
    <meta http-equiv="X-UA-Compatible" content="chrome=1;IE=edge">
    <link rel="dns-prefetch" href="//static.qiakr.com/">
    <title>洽客管理平台</title>
    <link rel="shortcut icon" href="http://static.qiakr.com/favicon.ico">
    <!-- 框架CSS -->
    <link href="http://static.qiakr.com/source/qk.common.min.css" rel="stylesheet" type="text/css">
    <link rel="stylesheet" href="css/base_new.css">
</head>
<body class="menubar-hoverable header-fixed menubar-pin">
    <!-- 页头 -->
    <div class="topbar ">
        <!-- LOGO -->
        <div class="topbar-left">
            <div class="text-center">
                <a href="main.htm" class="logo"><img src="images/logo@2x.png" alt="洽客管理平台" width="165"></a>
            </div>
        </div>

        <!-- 主菜单 -->
        <div class="navbar navbar-default" role="navigation">
            <div class="container">
                <div class="navbar-collapse collapse" aria-expanded="false" id="bs-navbar">
                    主菜单项...
                </div>
            </div>
        </div>
    </div>

    <!-- 内容 -->
    <div id="wrapper" class="enlarged">

        <!-- 边栏菜单 -->
        <div class="left side-menu" style="overflow: inherit;">
            <div class="sidebar-inner slimscrollleft" style="overflow: inherit;">
                <div id="sidebar-menu">
                    <ul data-menu="store ovh">
                       边框菜单项...
                    </ul>
                </div>
            </div>
        </div>
        
        <!-- 内容区域 -->
        <div class="content-page">
            <div class="content" id="mainContent">
                <div class="container" avalonctrl="rootCtr">
                    <!-- 面包屑 -->
                    <div class="row">
                        <div class="col-sm-12">
                            ...
                        </div>
                    </div>

                    <!-- 选项卡 -->
                    <div class="row mb20">
                        <div class="col-md-12">
                            <ul class="nav nav-tabs navtab-bg tabs tabs-top">
                            	...
                            </ul>
                        </div>
                    </div>

                    <!-- 查询表单 -->
                    <div class="row">
                        <div class="col-md-12">
                            <div class="card-box ovh">
                                <form class="form-inline ovh">
                                    ...
                                </form>
                            </div>
                        </div>
                    </div>

                    <!-- 列表 -->
                    <div class="row" id="wrap0">
                        <div class="col-md-12">
                            <div class="card-box ovh" id="tabContentWrap">
                                
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- 页尾 -->
    <div class="footer">
        杭州蚁国科技有限公司&nbsp;&nbsp;&nbsp;&nbsp;浙ICP备14041692号
    </div>

    <!-- 框架JS -->
    <script src="http://static.qiakr.com/source/jquery.min.js"></script>
    <script src="http://static.qiakr.com/source/qk.common.min.js"></script>
</body>
</html>
```

### 无线端模板
```
<!DOCTYPE html>
<html lang="zh-cn">
<head>
    <meta charset="utf-8">
    <title>发布任务</title>
    <meta name="viewport" content="initial-scale=1, width=device-width, maximum-scale=1, user-scalable=no">
    <link rel="dns-prefetch" href="//static.qiakr.com/">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name='apple-touch-fullscreen' content='yes'>
    <meta name="full-screen" content="yes">
    <meta name="format-detection" content="telephone=no">
    <meta name="format-detection" content="address=no">
    <link href="css/style.css" rel="stylesheet" type="text/css">
    <link href="css/weui.css" rel="stylesheet" type="text/css">
    <script>
    var _hmt = _hmt || [];
    var hm = document.createElement("script");
    hm.src = "//hm.baidu.com/hm.js?0ae38da02c36d427b45394d1982689c8";
    var s = document.getElementsByTagName("script")[0];
    s.parentNode.insertBefore(hm, s);
    (function(doc, win) {
        // 移动端REM自适应
        var docEl = doc.documentElement,
            resizeEvt = 'orientationchange' in window ? 'orientationchange' : 'resize',
            recalc = function() {
                var clientWidth = docEl.clientWidth || 320;
                var docCls = docEl.classList;
                var width = clientWidth < 320 ? 320 : clientWidth > 640 ? 640 : clientWidth;
                docEl.style.fontSize = 100 * (width / 320) + 'px';
                docEl.style.opacity = 1;

                // 添加屏幕标识，便于文字调整
                if (375 <= clientWidth && clientWidth < 414) {
                    docCls.add('view6');
                } else if (414 <= clientWidth) {
                    docCls.add('view6s');
                } else {
                    docCls.remove('view6');
                    docCls.remove('view6s');
                }
            };
        docEl.style.opacity = 0;
        win.addEventListener(resizeEvt, recalc, false);
        doc.addEventListener('DOMContentLoaded', recalc, false);
        // IOS8下1px线条改为0.5px
        if (/iP(hone|od|ad)/.test(navigator.userAgent)) {
            var v = (navigator.appVersion).match(/OS (\d+)_(\d+)_?(\d+)?/),
                version = parseInt(v[1], 10);
            if (version >= 8) {
                document.documentElement.classList.add('hairlines')
            }
        }
    })(document, window);
    </script>
    <script src="http://static.qiakr.com/js/qk.mall.min.js"></script>
</head>

<body>
    <div class="container">
       
    </div>
</body>

</html>

```

### 模板说明

#### 文档声明

使用 HTML5 的 `doctype` 来启用标准模式，建议使用大写的 `DOCTYPE`。**文档声明必须置于页面顶端，前面不能有任何字符。**

#### lang属性

设置为zh-CN, 有助于提高页面的可访问性，如：让语音合成工具确定其所应该采用的发音，令翻译工具确定其翻译语言等。

#### 文档编码

添加meta标签，设置 `charset="UTF-8"`，必须随后于`head`标签。文件编码使用无 `BOM` 的 `UTF-8` 编码。

#### 资源引入

- 引入css与js时无须指定`type`属性，`text/css` 和 `text/javascript` 是 `type` 的默认值，css必须指定 `rel="stylesheet"`。
- url以 `//` 开头，省略协议前缀，以兼容 `http:`或`https:` 的地址资源。
- CSS 资源在头部一次性引入
- JavaScript资源应放到页尾，body之前，或采用异步加载，如果放在页头，容易阻断页面渲染。

#### title声明

页面必须有 `title` 标签声明，紧随 `charset` 声明之后

	title 中如果包含 ascii 之外的字符，浏览器需要知道字符编码类型才能进行解码，否则可能导致乱码。

示例

```html
<head>
    <meta charset="UTF-8">
    <title>页面标题</title>
</head>
```

#### favicon：
	
必须保证 `favicon` 可访问，如果未指定 `favicon` 时，默认访问 `Web Server` 根目录下的 `favicon.ico`。

示例

```
<link rel="shortcut icon" href="http://static.qiakr.com/favicon.ico">
```

#### 兼容性模式

PC端必须指定兼容性模式

示例

```
<meta http-equiv="X-UA-Compatible" content="chrome=1;IE=edge">
```
以上代码告诉浏览器，如果有chrome内核，则使用chrome引擎渲染，如果没有，则使用IE最新引擎渲染.

#### meta设置

有SEO需要的页面，必须添加 `description` 与 `keyword`，便于搜索引擎收录。

示例

```
<meta name="Keywords" content="洽客,全渠道零售,实体零售,O2O,导购,门店管理">
<meta name="description" content="结合实体店铺，给导购用的移动零售会员系统。建立导购与顾客的即时链接，有效管理门店的商品、订单、会员。让你的零售与消费者贴身而行，免费下载APP即刻感受。">
```

移动端禁止手机号与地址探测，设置全屏标识

示例

```html
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name='apple-touch-fullscreen' content='yes'>
<meta name="full-screen" content="yes">
<meta name="format-detection" content="telephone=no">
<meta name="format-detection" content="address=no">
```

#### viewport

若页面欲对移动设备友好，需指定页面的 `viewport`。

#### DNS预解析

添加DNS预解析标识可以提前解析主机地址，以减少 DNS 延迟 TCP 预连接(pre-connect) 提前连接到目标服务器，以减少 TCP 握手延迟资源预加载(prefetching) 提前加载页面的核心资源，以加载页面显示页面预渲染(prerendering)。

示例

```
<link rel="dns-prefetch" href="//static.qiakr.com/">
```


## 代码风格

### 语义化标签

根据元素（有时被错误地称作“标签”）其被创造出来时的初始意义来使用它。

有根据有目的地使用 HTML 元素，对于可访问性、代码重用、代码效率来说意义重大。


下面是常见标签语义

- p - 段落
- h1,h2,h3,h4,h5,h6 - 层级标题
- strong,em - 强调
- ins - 插入
- del - 删除
- abbr - 缩写
- code - 代码标识
- cite - 引述来源作品的标题
- q - 引用
- blockquote - 一段或长篇引用
- ul - 无序列表
- ol - 有序列表
- dl,dt,dd - 定义列表

示例

```html
<!-- The page header should go into a header element -->
<header>
  <!-- As this title belongs to the page structure it's a heading and h1 should be used -->
  <h1>My page title</h1>
</header>
 
<!-- All navigation should go into a nav element -->
<nav class="top-navigation">
  <!-- A listing of elements should always go to UL (OL for ordered listings) -->
  <ul>
    <li class="nav-item"><a href="#home">Home</a></li>
    <li class="nav-item"><a href="#news">News</a></li>
    <li class="nav-item"><a href="#about">About</a></li>
  </ul>
</nav>
 
<!-- The main part of the page should go into a main element (also use role="main" for accessibility) -->
<main class="news-page" role="main">
  <!-- A section of a page should go into a section element. Divide a page into sections with semantic elements. -->
  <section class="page-section news">
    <!-- A section header should go into a section element -->
    <header>
      <!-- As a page section belongs to the page structure heading elements should be used (in this case h2) -->
      <h2 class="title">All news articles</h2>
    </header>
 
    <!-- If a section / module can be seen as an article (news article, blog entry, products teaser, any other
     re-usable module / section that can occur multiple times on a page) a article element should be used -->
    <article class="news-article">
      <!-- An article can contain a header that contains the summary / introduction information of the article -->
      <header>
        <!-- As a article title does not belong to the overall page structure there should not be any heading tag! -->
        <div class="article-title">Good article</div>
        <!-- Small can optionally be used to reduce importance -->
        <small class="intro">Introduction sub-title</small>
      </header>
 
      <!-- For the main content in a section or article there is no semantic element -->
      <div class="content">
        <p>This is a good example for HTML semantics</p>
      </div>
      <!-- For content that is represented as side note or less important information in a given context use aside -->
      <aside class="article-side-notes">
        <p>I think I'm more on the side and should not receive the main credits</p>
      </aside>
      <!-- Articles can also contain footers. If you have footnotes for an article place them into a footer element -->
      <footer class="article-foot-notes">
        <!-- The time element can be used to annotate a timestamp. Use the datetime attribute to specify ISO time
         while the actual text in the time element can also be more human readable / relative -->
        <p>This article was created by David <time datetime="2014-01-01 00:00" class="time">1 month ago</time></p>
      </footer>
    </article>
 
    <!-- In a section, footnotes or similar information can also go into a footer element -->
    <footer class="section-footer">
      <p>Related sections: Events, Public holidays</p>
    </footer>
  </section>
</main>
 
<!-- Your page footer should go into a global footer element -->
<footer class="page-footer">
  Copyright 2014
</footer>
```

### 大小写

- 标签和属性全部小写，文档声明大写

### 缩进与换行

- 使用4个空格代替tab

- 模块与模块之间添加空行

### 命名

- class 必须单词全字母小写，单词间以 - 分隔。
- class 必须代表相应模块或部件的内容或功能，不得以样式信息进行命名。
- 元素 id 必须保证页面唯一
- 同一页面，应避免使用相同的 name 与 id

### 属性

属性名必须使用小写字母

标签属性书写顺序

- class
- id, name
- data-*
- src, for, type, href
- title, alt
- aria-*, role

class 用于标识高度可复用组件，因此应该排在首位。id 用于标识具体组件，应当谨慎使用

className 越少越好

布尔类型的属性，建议不添加属性值

```html
<input type="text" disabled>
<input type="checkbox" value="1" checked>
```

自定义属性以 `data-` 开头

### 按钮

`button` 必须指定 `type` 属性


### 引号

- 使用 `""` , 而不使用 `''`.

```html
// good 
<div class="news-article"></div>

//bad
<div class='news-article'></div>
```

### 注释

- 单个模块添加注释
- 大的模块必须有开始和结尾注释，模块内部子项允许只有结束注释
- 多行注释时，开始和结尾另起一行并左缩进对齐
