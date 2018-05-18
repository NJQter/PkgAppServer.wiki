### 基本语法 [https://ejs.bootcss.com](https://ejs.bootcss.com)

* <% '脚本' 标签，用于流程控制，无输出。
* <%_ 删除其前面的空格符
* <%= 输出数据到模板（输出是转义 HTML 标签）
* <%- 输出非转义的数据到模板
* <%# 注释标签，不执行、不输出内容
* <%% 输出字符串 '<%'
* %> 一般结束标签
* -%> 删除紧随其后的换行符
* _%> 将结束标签后面的空格符删除

引入模版

```
<%- include('./template',{data:data}) %>
```

### 服务端渲染
// server app.js

```
let express = require('express'); 
let app = express();
app.set('view engine', 'ejs');
```
// 路由

```
...
```

// server page.ejs

```
<html>
 <head>
  <script>
  // 这里可以对数据进行预处理
  let dataStr = '<%- JSON.stringify(data) %>';
  let tabs = JSON.parser(dataStr).tabs;
  ...
  </script>
 </head>
 <body>
  // 引入模版
  <%- include('../template/base/header',{data:data}) %>
 </body>
</html>
```
// template header.ejs

```
<div class="header" id="header">
    <% tabs.forEach(function (tab) { %>
    <div class="tabBarItem" onclick="onTabItemClicked()">
        <div>
            <%= tab.name %>
        </div>
    </div>
    <% }) %>
</div>
```

// header.js 处理交互

```
function onTabItemClicked() {
    let template =
        ' <% data.tabs.forEach(function (tab) { %>\n' +
        '    <div class="tabBarItem" onclick="onTabItemClicked()">\n' +
        '        <div>\n' +
        '            <%= tab.name %>\n' +
        '        </div>\n' +
        '    </div>\n' +
        '  <% }) %>';

    _tabs = _tabs.concat([{name:'NJQter'}]);
    let html = ejs.render(template,{tabs:_tabs});
    document.getElementById('header').innerHTML = html;
}
```
