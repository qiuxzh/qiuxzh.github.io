---
title: Java Web 期末复习资料
date: 2026-11-26
updated: 2026-11-30
categories:
  - QUT
cover:
reprint: false
---

2026年期末javaweb考试资料 v1版本

资料来源：
- 教材（9787302661696）
- PPT
- https://www.bilibili.com/opus/867461786095321104 2023年java web资料
- 长江长江雨课堂 java web作业1和作业2

内容由 deepseek v4.1 falsh 生成，可能有幻觉

# Java Web 期末复习：从零到考试

## 目录与重要程度

| 章 | 内容 | 重要程度 |
| --- | --- | --- |
| 第 0 章 | Web 基础、环境、第一个 JSP | 次要 |
| 第 1 章 | HTTP、Tomcat | 次重点 |
| 第 2 章 | JSP 语法 | 次重点 |
| 第 3 章 | 内置对象 | 不单独讲 |
| 第 4 章 | JavaBean | 次重点 |
| 第 5 章 | Servlet、Cookie/Session、MVC | 重点 |
| 第 6 章 | Filter | 次要 |
| 第 7 章 | Ajax | 次要 |
| 第 8 章 | 设计题：用户模块 | 重点 |
| 第 9 章 | 题库 | 工具 |
| 第 10 章 | 简答背诵 | 工具 |

题型与分值：单选 10 题 10 分、简答 5 题 30 分、程序分析 4 题 20 分、程序设计 3 题 40 分。

全书的顺序是：第 0 章补 Web 基础，第 1–6 章讲 HTTP、JSP、内置对象、JavaBean、Servlet、Filter，第 7 章 Ajax，第 8–10 章是设计题、题库和简答。前七章按知识依赖排，不是按课时排。

## 不在范围的内容

本次范围是 Web 基础、HTTP、JSP、内置对象、JavaBean、Servlet、Filter、Ajax。下面这些正文会出现，属于背景内容：

- SQL 语法。建表语句看懂字段和主键即可；SQL 与 JDBC 不在本次范围。
- JDBC 的 API。DriverManager、PreparedStatement、ResultSet 是环境代码，设计题写 DAO 时写清方法名和 SQL 思路即可。
- 项目目录、Maven 依赖、Tomcat 安装步骤。这些属于环境搭建内容。
- XML 语法。XML 不在本次范围，但 2023 年那张卷子考过；看到题按四条规则做即可。

## 阅读约定

- 目录里的重要程度是资料自己排的阅读顺序，不是官方评定，也不对应题型或分值：**重点** 会反复用到、先看；**次重点** 需要通读；**次要** 知道结论即可；**不单独讲** 表示嵌在别的内容里；**工具** 是题库和背诵。
- 节标题后的【选择】【简答】【分析】【设计】是资料自己标的阅读标签，不是官方题型分布。
- 代码统一用 Jakarta 命名空间（`jakarta.servlet.*`），对应 Tomcat 10 及以上；Tomcat 9 及以前把包名换成 `javax.servlet.*`，写法一样。
- 代码里的 import 有时省略。
- 例号中间有跳号，因为只挑了部分例子，没出现的编号不用管。
- “容器”指 Tomcat，“请求”指 HttpServletRequest，“响应”指 HttpServletResponse。

---

## 第 0 章 从零开始【基础｜次要】

本章是后面每一章的基础。看不懂 Servlet 和 JSP 的人，多半是这里缺了几块：不知道浏览器和服务器怎么说话，不知道表单提交后参数去了哪，不知道项目怎么跑起来。

### 0.1 输入网址之后发生了什么

在地址栏输入 `http://localhost:8080/demo/login.html` 回车，浏览器做了四件事：

1. 把地址拆成协议、主机、端口、路径四段；
2. 按主机和端口找到服务器，建立连接；
3. 发一条 HTTP 请求，说“我要 /demo/login.html”；
4. 收到服务器返回的 HTML，解析标签，画出页面。

服务器那边也做四件事：找到这个资源，如果是静态文件就原样返回，如果是 JSP 或 Servlet 就先执行、把结果拼成 HTML，再返回（Servlet 是写在服务器端的 Java 程序，第 5 章讲，这里只要知道它和 JSP 一样由服务器执行）。

地址四段的含义：

| 部分 | 例子 | 含义 |
| --- | --- | --- |
| 协议 | `http` | 浏览器和服务器之间说话的格式 |
| 主机 | `localhost` | 哪台机器，localhost 就是本机，等于 127.0.0.1 |
| 端口 | `8080` | 机器上的哪个程序在听，Tomcat 默认 8080 |
| 路径 | `/demo/login.html` | 要哪个资源，demo 是应用名，后面是应用内的文件 |

在讲资源之前，先分清两种应用形态。B/S 是浏览器/服务器：客户端就是浏览器，不用装软件，升级只改服务器，跨平台，但界面和本地计算能力受浏览器限制。C/S 是客户端/服务器：要装专门的客户端程序，界面和运算能力强，代价是每台机器都要安装和升级。Java Web 属于 B/S，浏览器只负责显示，业务都在服务器。

**静态资源和动态资源**的区别就在这里：HTML、图片、CSS 是静态资源，服务器找到就返回，内容不变；JSP、Servlet 是动态资源，服务器要先执行 Java 代码，可能查数据库，再把结果写成 HTML 返回。浏览器只认 HTML、CSS、JavaScript，它不会执行 Servlet，也看不懂 JSP 源码。

### 0.2 第一个 HTML 页面

新建一个文本文件，改名 `hello.html`，写：

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>第一个页面</title>
</head>
<body>
    <h1>你好，Web</h1>
    <p>这是一个静态页面。</p>
</body>
</html>
```

`<!DOCTYPE html>` 告诉浏览器这是 HTML5；`<head>` 里放页面信息，`<title>` 是标签页上的字；`<body>` 里放看得见的内容；`<h1>` 是一级标题，`<p>` 是段落。`meta charset="UTF-8"` 管中文编码，不写可能乱码。

把这个文件放进 Tomcat 的 `webapps` 下某个应用目录，浏览器访问 `http://localhost:8080/应用名/hello.html` 就能看到。这一步跑通，说明服务器和浏览器已经能通信了。

### 0.3 表单：把数据交给服务器

静态页面只能看，不能收数据。要收数据，用表单：

```html
<form action="login" method="post">
    用户名：<input type="text" name="username"/>
    密码：<input type="password" name="password"/>
    <input type="submit" value="登录"/>
</form>
```

`action` 是提交给谁，`method` 是怎么提交，`name` 是这份数据的名字。点“登录”后，浏览器把两个输入框的值按 `name=value` 拼起来，发给 action 指定的地址。

action 写的是相对路径时，以当前页面 URL 所在目录为基准。当前页是 `/demo/login.html`，写 `action="login"` 就提交到 `/demo/login`。以 `/` 开头则从站点根算，必须带应用名：写 `/login` 会到 `localhost:8080/login`，多半 404；写 `/demo/login` 才对。拿不准就写 `action="<%=request.getContextPath()%>/login"`，从哪个页面进来都不会错。

`method` 只有两个常用值：

- `get`（不写时的默认值）：参数拼在地址后面，变成 `login?username=admin&password=123`，地址栏能看见；
- `post`：参数放在请求体里，地址栏看不见。

服务器端要拿到这两个值，用 `request.getParameter("username")` 和 `getParameter("password")`，括号里的名字必须和 input 的 `name` 一模一样。这是后面所有登录、注册功能的起点。

### 0.4 环境三件套

**JDK**：Java 运行和编译的前提。装完配置 `JAVA_HOME`，指向 JDK 安装目录。

**Tomcat**：Web 服务器，也是 Servlet 容器，也叫 JSP 引擎。三个说法指的是同一个东西：它负责接收 HTTP 请求、把 JSP 翻译成 Servlet、创建和管理 Servlet 对象、把响应发回浏览器。同类软件还有 Resin、WebLogic、WebSphere，Tomcat 免费、轻量，课程用它。安装顺序是 JDK → Tomcat → IDEA，Tomcat 启动时要能找到 JDK。

Tomcat 解压即安装，`bin/startup.bat` 启动，`bin/shutdown.bat` 停止。startup.bat 是前台进程，会占住一个命令行窗口，窗口一关服务就停；所以“刚才还能访问、现在连接被拒绝”，先看那个窗口还在不在。要它后台跑，可以注册成 Windows 服务，或者在 IDEA 里启动。启动成功的标志是日志最后一行出现 Server startup in ... ms。默认端口 8080，改端口动 `conf/server.xml` 里的 Connector。启动闪退，先查两件事：8080 被占用、`JAVA_HOME` 没配。

**IDEA**：写代码、调试、部署。建一个能跑的 Web 项目要走四步：建项目；给项目加 Tomcat 的 jar 依赖（Project Structure → Libraries，否则 Servlet、JSP 的类都找不到）；确认 Web 模块的资源目录和 web.xml 位置（Web Facet 里的 Web Resource Directory 和 Deployment Descriptor）；配 Artifact，再在 Run Configuration 的 Deployment 里把它加到 Tomcat 下。

Deployment 里有个 Application context，决定访问前缀，默认常是 `/项目名_war_exploded`。这个前缀就是 URL 里的“应用名”，改它等于改访问地址。部署完看 IDEA 输出的 Artifact 路径和这个前缀对不对，对不上就 404。

装好之后先搭一个能跑的最小项目，后面所有例子都往里放：

```
demo/
├── hello.html
├── hello.jsp
└── WEB-INF/
    ├── web.xml
    └── classes/
```

`WEB-INF/web.xml` 的最小骨架：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee
                             https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
         version="6.0">
</web-app>
```

把整个 demo 目录放进 `webapps`，启动 Tomcat，访问 `http://localhost:8080/demo/hello.html`。能看到页面，说明环境通了；404 就查目录名、端口和文件名。IDEA 里目录结构不一样：页面在 `src/main/webapp`，web.xml 在 `src/main/webapp/WEB-INF`，部署时由 Artifact 映射成上面的结构。

### 0.5 第一个 JSP

JSP 就是在 HTML 里嵌 Java。文件名有规则：扩展名是 .jsp，名字由字母、下划线、美元符号和数字组成，不能以数字开头，不要用中文、空格、连字符。因为 Tomcat 会用文件名生成类名（文件名_jsp），名字不合法，翻译阶段就报错。

新建 `hello.jsp`：

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>第一个 JSP</title></head>
<body>
<%
    String name = "Web";
    out.print("你好，" + name);
%>
</body>
</html>
```

`<%@ page ... %>` 是页面指令，管编码和语言；`<% ... %>` 里写 Java 代码，`out.print` 把内容写进页面。访问 `http://localhost:8080/应用名/hello.jsp`，看到“你好，Web”。

第一次访问 JSP 会慢一点，因为 Tomcat 要先把它翻译成 Java、编译成 class，再执行。翻译出来的文件放在 `work` 目录，这也是 work 目录存在的原因。

**访问不到时按顺序查**：Tomcat 起了没有；应用名对不对；文件是不是放在 `webapps` 对应目录下；端口是不是 8080；路径大小写。404 是找不到资源，500 是代码执行时抛了异常，两者的排查方向完全不同。

### 0.6 本章要点

本章涉及：B/S 与 C/S 的区别、URL 四段、静态资源与动态资源的区别、localhost 是什么、Tomcat 默认端口、work 目录放什么、JSP 第一次访问为什么慢。

一个网页从输入地址到显示中间发生了什么，0.1 已按四步说明。

---

## 第 1 章 HTTP 与 Tomcat【选择·简答｜次重点】

第 1 章名词多：报文结构、状态码、头字段、Tomcat 目录，每一部分的名字都要分清。

### 1.1 请求报文长什么样

浏览器发给服务器的这段文本叫 HTTP 请求消息，由四部分组成：请求行、消息头、空行、请求体。

```http
POST /demo/login HTTP/1.1
Host: localhost:8080
User-Agent: Mozilla/5.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 27

username=admin&password=123
```

**请求行**在第一行，三部分用空格隔开：

- 请求方式：GET、POST、PUT、DELETE 等，最常用前两个；
- 请求资源：`/demo/login`，注意不含协议、主机、端口；
- HTTP 版本：`HTTP/1.1`。

**消息头**从第二行开始，一行一个，格式是“名称: 值”。常见的有 Host（访问的主机）、User-Agent（浏览器信息）、Content-Type（请求体的类型）、Content-Length（请求体的字节数）、Referer（从哪个页面跳过来的）、Cookie（浏览器带回来的 Cookie）。

**空行**只有回车换行，用来分隔消息头和请求体。

**请求体**放真正要提交的数据，POST 的表单参数就在这里。GET 请求通常没有请求体，参数拼在请求行的资源路径后面，用 ? 和 & 连接：

```http
GET /demo/login?username=admin&password=123 HTTP/1.1
Host: localhost:8080
```

问号前面是资源路径，后面是查询串。值里有中文、空格、& 等特殊字符时要做 URL 编码，中文会变成 %E4%B8%AD 这样的百分号串，所以地址栏看起来很长。GET 的参数属于请求行，不属于请求体。

### 1.2 响应报文长什么样

服务器返回的文本叫 HTTP 响应消息，同样是四部分：状态行、消息头、空行、响应体。

```http
HTTP/1.1 200 OK
Content-Type: text/html;charset=UTF-8
Content-Length: 38
Set-Cookie: rememberUser=zhangsan; Max-Age=604800

<html><body>登录成功</body></html>
```

**状态行**三部分：HTTP 版本、状态码、状态描述。状态描述只是给人看的，程序只认状态码。

**状态码**按第一位分五类：

| 开头 | 含义 | 常见值 |
| --- | --- | --- |
| 1xx | 请求已收到，继续处理 | 100 |
| 2xx | 成功 | 200 |
| 3xx | 重定向，客户端要再走一步 | 301 永久、302 临时 |
| 4xx | 客户端请求有错 | 404 资源不存在、405 方法不允许 |
| 5xx | 服务器端出错 | 500 代码异常 |

404 和 500 的排查方向相反：404 先查路径和部署，500 去翻异常栈。

**响应头**常见的有 Content-Type（响应体类型和编码）、Content-Length（响应体字节数）、Set-Cookie（让浏览器存 Cookie）、Location（重定向到哪）、Refresh（定时刷新或跳转）。

**响应体**是浏览器真正要解析的内容：HTML、图片、JSON 都行。

### 1.3 几个常用的头字段

**Referer**：告诉服务器“用户是从哪个页面点过来的”。网站用它做防盗链：图片只允许本站页面引用，别的站点直接贴链接，Referer 不是本站就拒绝。

**Content-Type**：说明消息体的类型。请求里常见 `application/x-www-form-urlencoded`，表示表单编码；响应里常见 `text/html;charset=UTF-8`，表示 HTML 加 UTF-8 编码。上传文件时是 `multipart/form-data`。

**Set-Cookie / Cookie**：服务器用响应头 `Set-Cookie` 下发，浏览器之后用请求头 `Cookie` 回传。方向不能反。

**Location**：配合 302 使用，告诉浏览器“去这个新地址”。重定向的底层就是它。

### 1.4 GET 与 POST 的区别

| 对比项 | GET | POST |
| --- | --- | --- |
| 参数位置 | 拼在 URL 后面，地址栏可见 | 放在请求体里，地址栏不可见 |
| 数据量 | 有限制，约 1KB | 基本没有限制 |
| 安全性 | 明文显示，不能传密码 | 相对隐蔽，但仍要 HTTPS |
| 缓存 | 可以被浏览器缓存 | 一般不缓存 |
| 触发方式 | 地址栏回车、超链接、表单默认 | 表单写 `method="post"` |

浏览器什么时候发 GET：地址栏输入地址回车、点普通超链接、表单不写 method 或写 `get`。什么时候发 POST：表单明确写 `method="post"`。

HTTP 的请求方式不止这两种，还有 PUT、DELETE、HEAD、OPTIONS。“请求方式只有 GET 和 POST”这句话是错的。

### 1.5 Tomcat 的目录与部署

Tomcat 是 Servlet 容器，负责接收请求、运行 Servlet 和 JSP、返回响应。它的安装目录：

| 目录 | 放什么 |
| --- | --- |
| `bin` | 启动、停止脚本，startup.bat、shutdown.bat |
| `conf` | 配置，server.xml 改端口，web.xml 是全局配置 |
| `lib` | Tomcat 和所有应用共用的 jar |
| `webapps` | 默认发布目录，应用放这里就能访问 |
| `work` | JSP 翻译出的 .java 和编译出的 .class |
| `logs` | 日志，启动失败先看这里 |

把应用发布到 Tomcat，常见三种方式：把整个应用目录复制进 `webapps`；把项目打成 war 包放进 `webapps`，启动时自动解压；在 IDEA 里配 Artifact 和 Deployment，由 IDEA 把产物放到 Tomcat 的运行目录。

改端口的文件是 `conf/server.xml`，找到 `<Connector port="8080" .../>` 改数字。改完要重启 Tomcat。

访问 `http://localhost:8080` 看到的是 Tomcat 自带页面，不是你的应用。`webapps/ROOT` 是默认应用，访问根路径就是访问它；自己的应用必须带应用名，`http://localhost:8080/demo/hello.jsp`。不带文件名时，容器按欢迎页列表找 index.html、index.jsp 等，找到就显示，找不到就 404。所以“8080 能打开”只说明 Tomcat 起来了，不代表应用部署成功。

### 1.6 问答示例

**HTTP 请求与响应的交互过程**：浏览器和服务器建立 TCP 连接；浏览器发送请求消息；服务器解析请求、找到资源或执行程序；服务器返回响应消息；浏览器解析响应、加载图片 CSS JS、渲染页面；HTTP/1.0 关闭连接，HTTP/1.1 默认保持连接。

**“请求消息由哪几部分组成”**：请求行、消息头、空行、请求体。请求行写方式、资源、版本；消息头传附加信息；空行分隔；请求体放 POST 数据。

**“响应消息由哪几部分组成”**：状态行、消息头、空行、响应体。状态行写版本、状态码、描述；消息头传附加信息；响应体是真正的 HTML 或数据。

**“Tomcat 各目录的作用”**：按 1.5 的表答，至少写出 bin、conf、lib、webapps、work 五个。

### 1.7 易错点

- 请求行在第一行，不是请求体；请求行只有方式、资源、版本三部分。
- 一个页面里嵌两张图片，浏览器要发 3 次请求：HTML 一次，两张图各一次。
- 表单不写 method 默认 GET，不是 POST。
- 404 是资源找不到，500 是代码出错。
- 改端口动 conf/server.xml，不是 web.xml。
- work 放 JSP 编译产物，不是源码。
- 启动闪退先查 JAVA_HOME 和 8080 占用。

---

## 第 2 章 JSP 语法【选择·分析｜次重点】

本章内容是选择题和程序分析题的基础。分析 JSP 代码，要能说出一段页面在多次访问下的输出和原因。JSP 会被翻译成一个 Servlet，声明在方法外，程序片在方法里，分析都要从这里入手。

### 2.1 为什么会有 JSP

最早写动态页面只能用 Servlet，在 Java 代码里一行行拼 HTML：

```java
out.println("<html><body>");
out.println("<h1>你好</h1>");
out.println("</body></html>");
```

页面一复杂，引号、转义、标签全混在一起，改一个表格要翻几十行 Java。JSP 把这件事反过来：页面主体还是 HTML，需要动态的地方嵌一小段 Java。

```jsp
<h1>你好</h1>
<%
    String name = request.getParameter("name");
    out.print("欢迎，" + name);
%>
```

JSP 的全称是 Java Server Pages，中文叫 Java 服务器页面，是一种基于 Java 的动态网页技术标准。所谓动态，指页面内容由程序生成，不是写死的 HTML。

它的本质是“带 Java 代码的 HTML”，建立在 Servlet 规范之上，最终会变成 Servlet 执行。学它之前只要有 Java 和 HTML 基础就够了，不需要先学别的 Web 框架。

### 2.2 JSP 是怎么跑起来的

第一次访问一个 JSP 时，Tomcat 做三步：

1. 把 `.jsp` 翻译成 `.java`，放在 `work` 目录；
2. 用 javac 把 `.java` 编译成 `.class`；
3. 加载这个类，创建对象，执行它的 `_jspService()` 方法。

翻译出来的类继承 `HttpJspBase`，而 `HttpJspBase` 继承 `HttpServlet`，所以“JSP 就是一个 Servlet”。页面里的 HTML 被翻译成 `out.write("...")`，Java 代码被原样搬进 `_jspService()` 方法。

第二次访问不再翻译和编译，直接执行已有的 class，所以第一次慢、后面快。改了 JSP 文件，Tomcat 会比对时间戳，发现变了就重新翻译。

翻译出来的文件放在 `work/Catalina/localhost/应用名/org/apache/jsp/` 下，文件名是“页面名_jsp.java”。打开它能直接看到对应关系：HTML 变成 `out.write("...")`，程序片原样搬进 `_jspService`，声明搬到类体里，表达式变成 `out.print(...)`。看懂这个文件，程序分析题基本就不会错。

页面里的内容分两类，处理方式不同：静态元素（HTML 标记、文字）原样写进响应，翻译成 `out.write("...")`；动态元素（Java 程序、JSP 标记）翻译成 Java 语句，服务器执行后把结果写进响应。所以浏览器拿到的永远是 HTML，查看源代码看不到 `<% %>`。

负责翻译的不是 Tomcat 的普通 Servlet，而是一个叫 JspServlet 的 Servlet，它拦截 `*.jsp` 请求。第一次请求由它翻译、编译，之后把请求转给生成的 Servlet。生成的类里有三个方法：`_jspInit`、`_jspDestroy`、`_jspService`，其中 `_jspService` 相当于 service，由容器调用，开发者不能重写。

九个内置对象都能在 `_jspService` 里找到来源：request 和 response 是方法参数；session 由 `request.getSession()` 得到；application 是 `getServletContext()`；page 就是 `this`；config 是 ServletConfig；out 是 JspWriter；pageContext 是页面上下文；exception 只在错误页出现。

### 2.3 一个 JSP 页面由什么组成

一个 JSP 页面通常由四种基本元素组成：

1. 普通的 HTML 标记（也叫模板元素），负责页面结构和静态内容；
2. JSP 注释；
3. Java 脚本元素，包括声明、程序片、表达式；
4. JSP 标记，包括指令标记、动作标记、自定义标记。

答“四种元素”时写这四条，再各补一句作用。“脚本元素”是一种，里面才分三种，别答成六种。

拿一段代码来认：

```jsp
<%@ page contentType="text/html;charset=UTF-8" %>
<html>
<%! int count = 0; %>
<body>
<% count++; %>
第 <%= count %> 次访问
<jsp:include page="foot.jsp"/>
</body>
</html>
```

`<%@ page %>` 是指令标记，属于 JSP 标记；`<html>`、`<body>` 是 HTML 标记，属于模板元素；`<%! %>` 是声明；`<% %>` 是程序片；`<%= %>` 是表达式；`<jsp:include>` 是动作标记。指令和动作都归到 JSP 标记，不要把它们说成脚本元素。

### 2.4 两种注释

HTML 注释：`<!-- 注释内容 -->`。JSP 引擎照常处理它，注释里有 JSP 代码也会执行；处理完发给浏览器，查看源代码能看到。

JSP 注释：`<%-- 注释内容 --%>`。JSP 引擎把它当真正的注释，翻译时直接丢掉，浏览器里看不到，翻译出的 Servlet 里也没有。

浏览器源代码里能看到的是 HTML 注释。

### 2.5 程序片：写在方法里的 Java【分析｜重点】

格式 `<% Java 代码 %>`。一个页面可以有多段，按顺序执行。程序片里声明的变量是局部变量，作用域是本次请求的 `_jspService` 方法体：它后面的所有程序片和表达式都能用这个变量，但下一次请求会重新声明，值不累积。

比如第一段写 `int n = 0;`，第二段写 `<% n++; %>`，第三段写 `<%= n %>`，能编译也能输出 1。反过来，变量在后一段声明、前一段使用，编译就报找不到符号，不是输出 0。

例 2-2：

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>example2_2.jsp</title>
</head>
<body>
<%
int n = 0;
n++;
out.print("n = " + n);
%>
</body>
</html>
```

这段代码翻译到 `_jspService()` 里，大致变成：

```java
public void _jspService(HttpServletRequest request, HttpServletResponse response) {
    out.write("<html>...");
    int n = 0;
    n++;
    out.print("n = " + n);
    out.write("</body></html>");
}
```

每次请求都调用一次这个方法，`n` 是方法里的局部变量，每次重新从 0 开始，所以 5 个用户看到的都是 `n = 1`。一个用户的自加不会影响另一个用户，因为两人在两个不同的线程里，各自有一份 `n`。

（代码里的 `out` 是 JSP 内置对象，负责往页面写内容，第三章细讲。）

### 2.6 声明：写在类里的成员【分析｜重点】

格式 `<%! 变量或方法的定义 %>`。声明里的变量是 JSP 页面对应 Servlet 类的成员变量，方法是成员方法。

声明写在页面哪个位置都一样：写在 `<body>` 里、夹在两个 div 之间，翻译后都会被搬到类体，和 HTML 的先后顺序无关。因为搬到了类体，成员变量被所有请求共享，生命周期到服务器关闭。成员方法里定义的变量是方法自己的局部变量，只在方法内有效，别和成员变量混。

声明最常见的用途是计数器：

```jsp
<%! int count = 0; %>
<%
    count++;
%>
你是第 <%= count %> 个访问者
```

count 是成员变量，所有用户共用，所以能累加；写成程序片里的局部变量，每次请求都从 0 开始，永远显示 1。这个计数器重启服务器会归零，多台服务器也不共享，真要统计得存数据库或 application。

例 2-3：

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>example2_3.jsp</title>
</head>
<%!
int n = 0;
int add(int x, int y) {
    return x + y;
}
%>
<body>
<%
int m = 0;
n++;
m++;
int result = add(1, 2);
out.print("成员变量 n 的值为:" + n + "<br>");
out.print("局部变量 m 的值为:" + m + "<br>");
out.print("1 + 2 = " + result + "<br>" + "<br>");
out.print("第" + n + "个用户");
%>
</body>
</html>
```

翻译后，`n` 和 `add()` 在 `_jspService()` 外面，成为类的成员；`m` 在方法里面，是局部变量：

```java
public class example2_3_jsp extends HttpJspBase {
    int n = 0;                       // 声明：成员变量
    int add(int x, int y) { return x + y; }

    public void _jspService(...) {
        int m = 0;                   // 程序片：局部变量
        n++;
        m++;
        ...
    }
}
```

3 个用户依次访问：

| 用户 | n（成员，共享） | m（局部，独享） | 1 + 2 | 末尾一句 |
| --- | --- | --- | --- | --- |
| 第 1 个 | 1 | 1 | 3 | 第 1 个用户 |
| 第 2 个 | 2 | 1 | 3 | 第 2 个用户 |
| 第 3 个 | 3 | 1 | 3 | 第 3 个用户 |

n 的内存空间属于 Servlet 对象，而 Servlet 对象只有一个，所有请求的线程共用它，所以 n 一直累加；n 的释放要等服务器关闭。m 属于每次请求的线程，方法执行完就没了。

分析这类代码的答法是：先说 n 是成员变量、m 是局部变量；再说成员变量属于对象、被所有线程共享，局部变量属于线程、每次请求重建；最后按访问顺序写出每人的结果。

### 2.7 表达式：直接输出一个值

格式 `<%= 表达式 %>`。服务器算出表达式的值，转成字符串写进页面。

```jsp
<%= 1 + 2 %>
<%= request.getParameter("name") %>
```

两条限制：里面不能写语句，末尾不能加分号；`<%=` 是一个整体，`<%` 和 `=` 之间不能有空格。

能放的是“能算出一个值”的表达式：算术表达式 `<%= a + b %>`、逻辑表达式 `<%= a > b %>`、条件表达式 `<%= a > 0 ? "正" : "负" %>`、方法调用 `<%= user.getName() %>` 都行。`if`、`for`、`return`、变量声明是语句，不能放。自检方法：去掉 `<%=` 和 `%>`，剩下那段必须能算出一个值。

表达式和程序片的区别：程序片用来写逻辑（声明变量、循环、判断），表达式用来输出值。输出一句话用表达式更短，写循环必须用程序片。

### 2.8 page 指令：给整个页面定规矩

格式 `<%@ page 属性="值" %>`，可以一条写多个属性，也可以分多条写。六个常用属性：

| 属性 | 作用 |
| --- | --- |
| `contentType` | 响应给浏览器的类型和字符集，如 `text/html;charset=UTF-8` |
| `import` | 引入包中的类，可以出现多次 |
| `language` | 脚本语言，只能是 java |
| `pageEncoding` | JSP 文件本身存盘时用的编码 |
| `errorPage` | 本页出错时转到哪个页面处理 |
| `isErrorPage` | 本页是不是错误处理页，true 才能用 exception |

exception 对象只有在本页写了 `isErrorPage="true"` 时才存在，普通页面里用它，翻译阶段就会报找不到符号。

`contentType` 的第一段是 MIME 类型，告诉浏览器“这段响应用什么方式打开”：

| MIME 类型 | 打开方式 |
| --- | --- |
| `text/html` | 当网页显示 |
| `text/plain` | 当纯文本显示 |
| `application/pdf` | 用 PDF 阅读器打开 |
| `application/msword` | 用 Word 打开 |
| `application/vnd.ms-excel` | 用 Excel 打开 |
| `image/jpeg`、`image/png`、`image/gif` | 当图片显示 |

一个页面只能指定一个 contentType。设成 `application/msword`，浏览器会下载或调 Word 打开，而不是显示网页。

`contentType` 里的 charset 是“发给浏览器的内容用什么编码”，`pageEncoding` 是“这个文件在硬盘上用什么编码”。两个都写 UTF-8 最稳。两者都存在时，JSP 源文件的编码由 pageEncoding 决定；pageEncoding 不写才看 charset；都不写默认 ISO-8859-1，中文会乱。

page 指令还有几个属性：

| 属性 | 作用 |
| --- | --- |
| `session="true|false"` | 本页是否创建 session 对象，默认 true；设 false 后页面里不能用 session |
| `buffer="8kb"` | 输出缓冲区大小，默认 8KB |
| `autoFlush="true|false"` | 缓冲区满时是否自动输出，默认 true；设 false 满了会抛异常 |
| `isThreadSafe="true|false"` | 是否允许多线程同时访问，默认 true；设 false 后容器串行处理请求 |
| `info="文本"` | 页面的说明信息，`getServletInfo()` 能取到 |
| `extends="类名"` | 指定生成的 Servlet 继承哪个类，一般不用 |
| `isELIgnored="true|false"` | 是否忽略 EL 表达式 |

`import` 是唯一可以写多次的属性，其它属性重复写会报错。`session`、`buffer`、`autoFlush` 三个在选择题里出现过，记它们的默认值：true、8kb、true。

### 2.9 include 指令：编译时把文件拼进来

格式 `<%@ include file="文件的URL" %>`。作用是把另一个 JSP、HTML 或文本文件静态嵌入当前页面。

“静态”的意思是先包含、后处理：编译阶段就把两个文件合成一个 JSP，再整体翻译成一个 Servlet。所以合并后必须语法合法，两个页面的 page 指令不能给 contentType 指定不同的值，否则合并后同一个属性出现两个值，直接报错。

例 2-4 的两个文件：

```jsp
<%-- example2_4.jsp --%>
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>example2_4.jsp</title>
</head>
<body>
静态嵌入 example2_4_1.jsp 之前
<br>
<%@ include file="example2_4_1.jsp" %>
<br>
静态嵌入 example2_4_1.jsp 之后
</body>
</html>
```

```jsp
<%-- example2_4_1.jsp --%>
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>example2_4_1.jsp</title>
</head>
<body>
<font color="red" size=4>example2_4_1.jsp 文件的内容</font>
</body>
</html>
```

浏览器里看到的顺序是：静态嵌入 example2_4_1.jsp 之前，然后是一行红色的“example2_4_1.jsp 文件的内容”，最后是“静态嵌入 example2_4_1.jsp 之后”。两个文件在编译时合成一个 Servlet，所以改被包含的文件，所有引用它的页面一起变。实际项目里被包含的通常是片段（页头、导航、页脚），不会像这里一样带整份 html 文档；带了浏览器也能容错显示，但嵌套的 html 标签不合规范。

include 指令有几条硬规则：file 写的是相对 URL，不能用变量，不能写成 `<%= ... %>`；被包含的文件必须和当前页面在同一个应用里；合并发生在翻译之前，所以被包含文件里的变量、方法，当前页面可以直接用，反过来也一样；两个文件不能形成循环包含，否则翻译时死循环。

### 2.10 include 动作：运行时把结果插进来

格式有两种：

```jsp
<jsp:include page="文件的URL"/>
<jsp:include page="文件的URL">
    子标记
</jsp:include>
```

不需要传参数时用第一种，自闭合；要带 `<jsp:param>` 时必须用第二种，成对写。自闭合标签里塞 param 是语法错误。

它和指令的区别是“先处理后包含”：两个 JSP 各自翻译、各自编译，运行到这一行时，才去执行被包含的页面，把它的输出插进来。

所以两个页面的 contentType 可以不同，灵活性高，代价是慢一点。

例 2-7：

```jsp
<%-- example2_7.jsp --%>
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>example2_7.jsp</title>
</head>
<body>
加载 computer.jsp 页面计算矩形的面积<br><br>
<jsp:include page="computer.jsp">
    <jsp:param value="10" name="length"/>
    <jsp:param value="6" name="width"/>
</jsp:include>
</body>
</html>
```

```jsp
<%-- computer.jsp --%>
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>computer.jsp</title>
</head>
<body>
<%
String m = request.getParameter("length");
String n = request.getParameter("width");
double a = Double.parseDouble(m);
double b = Double.parseDouble(n);
out.print("我是被加载的页面，负责计算矩形的面积" + "<br>");
out.print("给我传递的矩形的长度是:" + a + ",宽度是:" + b + "<br>");
out.print("矩形的面积是:" + a * b);
%>
</body>
</html>
```

`<jsp:param>` 是 include 的子标记，用“名字-值”对传参数。接收方用 `request.getParameter("length")` 取，取到的永远是字符串，要自己 `Double.parseDouble` 转数字。

页面显示的顺序是：外层页面那句“加载 computer.jsp 页面计算矩形的面积”，接着是 computer.jsp 的三行输出（我是被加载的页面、传进来的长和宽、面积 60）。

对比记忆：

| 对比项 | include 指令 | include 动作 |
| --- | --- | --- |
| 写法 | `<%@ include file="..." %>` | `<jsp:include page="..." />` |
| 时机 | 编译时合并，先包含后处理 | 运行时调用，先处理后包含 |
| 源文件 | 合成一个 JSP | 各自独立 |
| contentType | 必须一致 | 可以不同 |
| 速度 | 快 | 稍慢 |

### 2.11 forward 与 param

`<jsp:forward page="目标页面"/>`：从这一行停止当前页面，转去执行目标页面。转发在服务器内部完成，浏览器地址栏不变，还是同一个请求，request 里的数据能带过去。

`<jsp:param>` 也可以挂在 forward 下面，给目标页面传参数。

forward 和后面的 Servlet 转发是同一件事，只是写法不同：JSP 用动作标记，Servlet 用 `RequestDispatcher`。

转发的细节：执行到 forward 时，当前页面剩下的内容不再输出，容器清空缓冲区，把请求交给目标页面；所以 forward 之前不能已经把响应提交给浏览器，否则会抛 IllegalStateException。目标页面拿到的还是同一个 request，原来的参数都在，`<jsp:param>` 又追加了几个，同名参数会变成数组。

forward 只能转到本应用内的资源，不能转到站外；要跳站外只能用重定向。

forward 可以写在 if/else 的两个分支里，一次请求只会走其中一条。比如取 0 到 10 的随机数，偶数 forward 到 evenNumbers.jsp，奇数 forward 到 oddNumber.jsp：

```jsp
<%
    int n = (int) (Math.random() * 11);
    if (n % 2 == 0) {
%>
<jsp:forward page="evenNumbers.jsp"/>
<%
    } else {
%>
<jsp:forward page="oddNumber.jsp"/>
<%
    }
    System.out.println("这句话在浏览器里看不到");
%>
```

转发之后，当前页面剩下的代码不再执行，所以那行 System.out 不会打印；就算打印，它去的是服务器控制台，不是浏览器。分析题问“页面上能看到什么”，答目标页面的内容，地址栏仍然是原来的页面。

### 2.12 分析 JSP 输出的思路

分析一段 JSP 的输出时，按三步走：

1. 分清变量在哪：`<%! %>` 里是成员变量，所有用户共享；`<% %>` 里是局部变量，每个用户一份。
2. 按执行顺序算：程序片从上到下执行，表达式在出现的位置输出。
3. 写出每个用户的结果，再补一句原因。

只写“n 是共享的”不够，要把第 1、2、3 个用户分别看到什么写出来。

### 2.13 易错点

- 声明里的变量是成员变量，不是“全局变量”；生命周期到服务器关闭。
- 程序片和表达式都在 `_jspService()` 里，不能再定义方法。
- 表达式末尾不能加分号，`<%=` 中间不能有空格。
- include 指令是编译期合并，include 动作是运行期调用，别写反。
- forward 之后当前页面剩下的代码不再执行。

---

## 第 3 章 JSP 内置对象【不单独讲】

按老师给的范围，本章不单独出题。request 和 session 在转发、会话这些内容里反复用到；其余七个对象知道名字和作用即可。

### 3.1 九个对象，四类

不需要声明、不需要 new，在 JSP 页面里直接就能用的对象，叫内置对象。一共九个，分四类：

| 类别 | 对象 | 作用 |
| --- | --- | --- |
| 输入输出 | request | 封装客户端发来的请求 |
| | response | 封装服务器返回的响应 |
| | out | 往页面写内容 |
| 上下文 | session | 一次会话的上下文 |
| | application | 整个 Web 应用的上下文 |
| | pageContext | 当前页面的上下文 |
| Servlet | page | 当前 JSP 翻译成的 Servlet 对象 |
| | config | 该 Servlet 的 ServletConfig |
| 错误 | exception | 页面抛出的异常 |

记法：输入输出三个（request、response、out），上下文三个（session、application、pageContext），Servlet 两个（page、config），错误一个（exception）。

常用方法至少要记住这几个：

| 对象 | 常用方法 |
| --- | --- |
| application | `getInitParameter`、`getRealPath`、`setAttribute` |
| config | `getServletName`、`getServletContext`、`getInitParameter` |
| pageContext | `findAttribute`、`getRequest`、`getSession` |
| out | `print`、`println`、`write`，和 response.getWriter() 写的是同一个响应 |

九个对象各自管什么，展开说：

- request：一次请求的全部信息。参数、请求头、请求方式、客户端 IP、访问的路径，都从它取。生命周期只到这次请求结束。
- response：这次请求的响应。设状态码、设响应头、拿输出流、发 Cookie、重定向，都靠它。
- out：JspWriter，往响应里写字符。JSP 里的 HTML 最终都变成 out.write。
- session：一次会话。用户第一次访问时创建，之后靠 JSESSIONID 找回，存登录用户、购物车。
- application：整个应用一个，类型 ServletContext。所有用户共享，存全局配置、访问计数。
- pageContext：当前页面的上下文，能取其它八个对象，也能往四个域存取数据（`setAttribute` 带 scope 参数）。
- page：当前 JSP 翻译成的 Servlet 对象，就是 this，等价于在程序片里写 this。
- config：当前 Servlet 的 ServletConfig，能取 `<init-param>`、取 ServletContext、取 Servlet 名字。
- exception：当前页面的异常对象，只有 `isErrorPage="true"` 的页面才有。

application 的类型是 `jakarta.servlet.ServletContext`。服务器启动时创建，服务器关闭才销毁，所有用户、所有页面共用一个。一个典型例子是成语接龙：把 StringBuffer 存进 application，方法写成 synchronized，原因是多个用户同时 append 同一个对象，不加锁会乱序或丢字符。访客计数器也是这个套路：取旧值、判空、加一、存回。计数器在服务器重启后归零，因为 application 只是内存里的对象。

page 的类型是 `HttpJspPage`，就是 this，能调 Servlet 的方法；config 是 ServletConfig，能取 `getServletName()`、`getInitParameter()`、`getServletContext()`；exception 是 Throwable，只有 `isErrorPage="true"` 的页面才有，能 `getMessage()`、`printStackTrace()`。

pageContext 是九个里最特殊的一个：它既能当域用（默认 page 域），又能 `getRequest()`、`getResponse()`、`getSession()`、`getServletContext()` 拿到别的对象，`findAttribute(name)` 会按 page→request→session→application 的顺序找同名属性。它的 `getAttribute(String, int scope)` 可以指定去哪个域取，scope 取四个常量：1 是 page，2 是 request，3 是 session，4 是 application；比如 `pageContext.getAttribute("requestKey", 2)` 就是去 request 域取。

已经学完 request 和 session，response 和 out 也要单独说，它们能做的事不比前两个少。

**response** 的类型是 `jakarta.servlet.http.HttpServletResponse`，代表服务器返回给浏览器的响应。它主要做三件事：

1. 设响应类型，`setContentType("text/html;charset=UTF-8")`。类型可以动态改：设成 `application/msword` 浏览器会用 Word 打开，设成 `application/vnd.ms-excel` 会用 Excel 打开。典型例子是两个按钮，点了把当前页面的 contentType 改成 Word 或 Excel。
2. 设响应头，`setHeader("refresh", "3")` 让页面每 3 秒刷新一次；`setHeader("refresh", "3;url=another.jsp")` 表示 3 秒后跳到另一个页面。例 3-5 用刷新显示当前秒数。
3. 重定向，`sendRedirect("login.jsp")`。例 3-6 是密码错就回登录页。这个方法第五章 5.8 会和转发一起细讲。

`setContentType` 必须在 `getWriter()` 之前调用；已经往响应里写了内容再改，不生效。

**out** 的类型是 `jakarta.servlet.jsp.JspWriter`，是带缓冲的字符输出流，默认缓冲区 8KB。缓冲区没满时，写进去的内容不会立刻发给浏览器；满了或者页面结束才真正发出。out 常用的九个方法：

| 方法 | 作用 |
| --- | --- |
| `print(...)` / `println(...)` | 输出，参数可以是各种类型，自动转字符串 |
| `newLine()` | 输出一个换行符 |
| `flush()` | 把缓冲区内容强制发给浏览器 |
| `clear()` | 清空缓冲区，已经 flush 过会抛异常 |
| `clearBuffer()` | 清空缓冲区，已经 flush 过也不抛异常 |
| `getBufferSize()` | 缓冲区大小，字节 |
| `getRemaining()` | 缓冲区还剩多少 |
| `isAutoFlush()` | 满了是否自动输出 |
| `close()` | 关闭输出流 |

out 和 `response.getWriter()` 写的是同一个响应，但不要混用：一个用 JspWriter，一个用 PrintWriter，混着写顺序会乱，严重时抛 IllegalStateException。JSP 里统一用 out。

### 3.2 request：拿参数、存数据

request 的类型是 `jakarta.servlet.http.HttpServletRequest`。客户端发来的所有信息都封在它里面。

**拿参数**，两个方法：

```java
String getParameter(String name)        // 取一个值
String[] getParameterValues(String name) // 取多个值，比如复选框
```

例 3-1，提交页和接收页：

```jsp
<%-- example3_1.jsp --%>
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>example3_1.jsp</title></head>
<body>
<form action="getValue.jsp">
    <input type="text" name="userName"/>
    <input type="submit" value="提交"/>
</form>
</body>
</html>
```

```jsp
<%-- getValue.jsp --%>
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>getValue.jsp</title></head>
<body>
<%
String name = request.getParameter("userName");
out.println(name);
%>
</body>
</html>
```

表单的 action 决定提交给谁，input 的 name 决定参数叫什么。`getParameter("userName")` 里的名字必须和 name 属性一字不差，写错了拿到 null。

例 3-2，同名复选框：

```jsp
<form action="getValues.jsp">
    选择你去过的城市: <br/>
    <input type="checkbox" name="cities" value="北京"/>北京
    <input type="checkbox" name="cities" value="上海"/>上海
    <input type="checkbox" name="cities" value="西安"/>西安
    <input type="submit" value="提交"/>
</form>
```

```jsp
<%
String[] yourCities = request.getParameterValues("cities");
if (yourCities != null) {
    for (int i = 0; i < yourCities.length; i++) {
        out.println(yourCities[i] + "<br>");
    }
}
%>
```

三个复选框同名，提交后是一个数组。一个都不勾时返回 null，直接取 `.length` 会抛 NullPointerException，所以要先判空。这是最常见的空指针来源。

域就是一组键值对的存放范围，一共四个，3.5 逐个讲。

**存数据**，两个方法：

```java
void setAttribute(String key, Object obj)  // 存
Object getAttribute(String key)            // 取，没有返回 null
```

request 域的生命周期是一次请求，转发和包含都还算同一次请求。典型用法是 Servlet 处理完，把结果 `setAttribute` 进 request，再 forward 到 JSP，JSP 用 `getAttribute` 取出来显示。重定向不行，因为重定向是两次请求，request 已经换了。

request 常用的方法分几组：

| 方法 | 作用 |
| --- | --- |
| `getParameter(String)` | 取一个参数值，没有返回 null |
| `getParameterValues(String)` | 取同名参数数组，复选框用 |
| `getParameterNames()` | 取所有参数名，返回 Enumeration |
| `getParameterMap()` | 取所有参数，返回 Map |
| `getHeader(String)` | 取一个请求头 |
| `getHeaders(String)` | 取同名请求头，返回 Enumeration |
| `getMethod()` | 取请求方式，GET 或 POST |
| `getRequestURI()` | 取请求的 URI，不含协议和主机 |
| `getQueryString()` | 取 URL 里 ? 后面的查询串，没有返回 null |
| `getContextPath()` | 取应用上下文路径，如 /demo |
| `getRemoteAddr()` | 取客户端 IP |
| `getServerName()` / `getServerPort()` | 取服务器主机名和端口 |
| `setCharacterEncoding(String)` | 设请求体编码，要在取参数前调用 |

参数来源有三处：URL 查询串、表单请求体、`<jsp:param>`。三处的参数会合并到同一个参数表里，同名时 `getParameterValues` 能一次取到多个。

### 3.3 中文乱码

乱码的根源是编码和解码用了不同的码表。三种场景，三种解法：

- POST 参数：在取参数之前调用 `request.setCharacterEncoding("UTF-8")`。必须在第一次 `getParameter` 之前，取过参数再设无效。
- GET 参数：老版本 Tomcat 在 `conf/server.xml` 的 Connector 上加 `URIEncoding="UTF-8"`；Tomcat 8 以后默认就是 UTF-8。
- 响应内容：`response.setContentType("text/html;charset=UTF-8")`。

例 3-1 的表单没写 method，默认是 GET；GET 的参数在 URL 上，容器先按 URIEncoding 解码，再交给 `getParameter`，所以这时候再调 `setCharacterEncoding` 已经晚了，设了也没用。要验证 POST 的编码，得把表单改成 `method="post"`，再在接收页取参数之前设编码。默认 GET 的表单照着抄一定乱码，原因就在这里。

GET 的乱码要靠容器的 URIEncoding 解决，不是靠 `setCharacterEncoding`。两个方法管的是两条路：一个管请求体，一个管 URL。

每个 Servlet 都写一遍太烦，可以写一个编码过滤器，在第六章。

### 3.4 session：记住这个用户

HTTP 是无状态协议：请求完、响应完，服务器就不记得刚才来的是谁。要“记住用户登录过”，只能靠会话。

session 对象代表客户端与服务器的一次会话，类型 `jakarta.servlet.http.HttpSession`。服务器为每个用户创建一个，分配一个唯一 ID，`getId()` 能取到。

```java
session.setAttribute("user", user);   // 存
Object o = session.getAttribute("user"); // 取
session.removeAttribute("user");      // 删
session.invalidate();                 // 让会话立即失效，注销用
```

同一个用户在同一个应用里只有一个 session，换页面不会重新分配；关掉浏览器再打开，浏览器不再带原来的 JSESSIONID，用户看到的效果就是重新登录。不同 Web 应用各有各的 session，同一个用户在两个应用里拿到的是两个对象。

`isNew()` 判断这个会话是不是刚建的、客户端还没确认过，常用来显示“欢迎第一次访问”。`getCreationTime()` 返回创建时间的毫秒数，要 `new Date(session.getCreationTime())` 再格式化才能看。`getLastAccessedTime()` 是最后一次访问时间，`getMaxInactiveInterval()` 是最大空闲秒数。

超时：用户一段时间不请求，session 自动失效。Tomcat 默认 30 分钟，改 `conf/web.xml` 的 `<session-timeout>`，单位是分钟；也可以用 `session.setMaxInactiveInterval(秒)` 单独设，单位是秒。设成 0 或负数表示永不过期。

（session 的底层靠 Cookie 传一个叫 JSESSIONID 的编号，第五章 5.9 细讲。）

### 3.5 四种作用域

对象的作用域，说的是两件事：它能活多久，谁能访问它。

| 作用域 | 对象 | 范围 | 典型用途 |
| --- | --- | --- | --- |
| page | pageContext | 当前页面 | 页面内临时变量 |
| request | request | 一次请求 | Servlet 把结果交给 JSP |
| session | session | 一次会话 | 保存登录用户 |
| application | application | 整个应用 | 全局配置、访问计数 |

范围从小到大：page < request < session < application。判断用哪个：只给本次请求用 request；要跨请求记住“谁登录了”用 session；所有用户共享用 application。

同名属性放在不同域里，取值顺序是 page → request → session → application，找到就停。`pageContext.findAttribute("user")` 就是按这个顺序找；`request.getAttribute("user")` 只看 request 域，不会往上找。

举一个同一份数据放不同域的例子：Servlet 查出一条图书信息，只给当前页面显示，放 request；用户登录后的用户名，每个页面都要显示，放 session；全站访问次数，放 application。放错域的现象很典型：放 request 却重定向，下一页取到 null；放 application 存登录用户，所有人看到同一个名字。

### 3.6 易错点

- request 只活一次请求，forward 能带走数据，sendRedirect 带不走。
- session 取出来是 Object，要强转。
- session 超时单位：web.xml 是分钟，setMaxInactiveInterval 是秒。
- 复选框用 getParameterValues，不是 getParameter。
- 乱码设置必须在 getParameter 之前。

---

## 第 4 章 JSP 与 JavaBean【选择·分析｜次重点】

本章围绕四个动作：useBean 创建或查找对象，setProperty 设属性，getProperty 取属性，外加 JavaBean 的编写规范。

### 4.1 为什么要把 Java 代码挪出去

JSP 里可以直接写程序片，但业务一复杂，页面里全是查库、判断、循环，HTML 被冲得七零八落。JavaBean 的思路是把数据和业务封装成一个普通 Java 类，JSP 只负责显示，逻辑交给类。

比如计算矩形面积，不要在 JSP 里写公式，而是写一个 Rectangle 类，JSP 创建它、设置长宽、取面积。这样类可以被别的页面复用，页面也干净。

### 4.2 JavaBean 的编写规范

JavaBean 是一个可重复使用的软件组件，是遵循一定标准、用 Java 写的一个类，类的一个实例就叫一个 bean。它的特点是可重用、升级方便、不依赖平台，分两类：业务 bean 封装业务逻辑和数据库操作，数据 bean 只封装数据。例 4-1 的 Rectangle 会算面积周长，是业务 bean；例 4-4 的 Car 只有品牌和牌号，是数据 bean。

编写规范是四条：

1. 成员变量要有配套的 getXxx 和 setXxx，方法名是 get/set 加上首字母大写的变量名，比如 length 对应 getLength、setLength。
2. boolean 类型的成员变量，允许用 isXxx 代替 getXxx 和 setXxx。
3. 这些方法的访问权限必须是 public。
4. 如果写了构造方法，就必须再提供一个无参构造。

另外，编写 JavaBean 的类要带包名。属性写成 private 是好习惯，但不是硬性要求：容器找属性看的是方法名，不是字段的访问修饰符，所以例 4-3、例 4-4 里包级字段的类，仍然算 bean。

第 4 条最容易漏。JSP 引擎用 `class` 指定的类创建对象时调的是无参构造，只写了带参构造、没写无参的，运行时报错。

方法名的规则：属性叫 `length`，读方法叫 `getLength()`，写方法叫 `setLength(...)`，get/set 后面跟首字母大写的属性名。容器就是按这个名字找属性的。

### 4.3 例 4-1：一个标准 JavaBean

```java
package com.bean;

public class Rectangle {
    private double length;
    private double width;

    public Rectangle() {
        length = 20;
        width = 10;
    }

    public double getLength() {
        return length;
    }

    public void setLength(double length) {
        this.length = length;
    }

    public double getWidth() {
        return width;
    }

    public void setWidth(double width) {
        this.width = width;
    }

    public double computerArea() {
        return length * width;
    }

    public double computerLength() {
        return (length + width) * 2;
    }
}
```

逐块看：包名 `com.bean` 是规范第一条；两个属性 private；无参构造把长宽默认成 20 和 10；四个 getter/setter 对应两个属性；`computerArea` 和 `computerLength` 是业务方法，算面积和周长。

注意业务方法不算“属性”，`getProperty` 取不到它，只能在程序片里直接调用。

### 4.4 useBean：创建或查找对象

语法两种：

```jsp
<jsp:useBean id="bean的名字" class="创建bean的类" scope="有效范围"/>
<jsp:useBean id="bean的名字" type="对象的类型" scope="有效范围"/>
```

四个属性：

| 属性 | 含义 |
| --- | --- |
| id | 对象的名字，也是它在作用域里的 key |
| class | 要实例化的类，需要新建时用 |
| type | 对象的类型，查找已有对象时用，不会新建；只写 type 又找不到对象时直接抛异常 |
| scope | 存在哪个域：page（默认）、request、session、application |

执行流程：容器先按 id 和 scope 到对应域里找；找到就直接用；找不到才用 class 新建一个，放进域里再用。

用 useBean 之前，页面要先导入类：

```jsp
<%@ page import="com.bean.*" %>
```

不导入时，后面的 `<%= rectangle.getLength() %>` 里 rectangle 的类型对编译器不可见，报 cannot find symbol。只写 class 的全限定名也不够，因为表达式里还要用简单类名。

class 和 type 的分工：class 用来新建，值必须是具体类；type 只用来查找，值可以是类、父类或者接口。确定对象已经存在时，可以只写 type、省略 class。视图里取 Servlet 放好的对象，要用 type 不用 class，否则域里没有时容器会新建一个空对象，页面显示 null，问题被藏起来。

例 4-2 用 Rectangle：

```jsp
<jsp:useBean id="rectangle" class="com.bean.Rectangle" scope="page"/>
<p>矩形的长是：<%= rectangle.getLength() %>
<p>矩形的宽是：<%= rectangle.getWidth() %>
<p>矩形的面积是：<%= rectangle.computerArea() %>
<p>矩形的周长是：<%= rectangle.computerLength() %>
```

因为没有同名对象，容器新建了一个，构造方法把长宽设成 20 和 10，所以页面显示 20、10、200、60。

### 4.5 getProperty：取属性并输出

语法 `<jsp:getProperty name="bean的名字" property="属性名"/>`。name 对应 useBean 的 id，property 对应属性名。

它等价于调用 getXxx()，所以只能取有 getter 的属性。例 4-3 把面积和周长也做成了 getter：

```java
package com.bean;

public class NewRectangle {
    double length;
    double width;
    double rectangleArea;
    double rectangleLength;

    public NewRectangle() {
        length = 20;
        width = 10;
    }

    public double getLength() { return length; }
    public void setLength(double length) { this.length = length; }
    public double getWidth() { return width; }
    public void setWidth(double width) { this.width = width; }
    public double getRectangleArea() { return length * width; }
    public double getRectangleLength() { return 2 * (width + length); }
}
```

```jsp
<jsp:useBean id="pig" class="com.bean.NewRectangle" scope="page"/>
<% pig.setLength(30); %>
<% pig.setWidth(20); %>
<p>矩形的长是:<jsp:getProperty property="length" name="pig"/>
<p>矩形的宽是:<jsp:getProperty property="width" name="pig"/>
<p>矩形的面积是:<jsp:getProperty property="rectangleArea" name="pig"/>
<p>矩形的周长是:<jsp:getProperty property="rectangleLength" name="pig"/>
```

页面显示：长 30、宽 20、面积 600、周长 100。

property 的名字是从 getter 反推出来的：`getRectangleArea()` 对应 `rectangleArea`，去掉 get，首字母小写。字段名和方法名不一致时，以方法名为准，因为容器找的是方法。没有对应的 getter，getProperty 会抛 JspException，不是输出空。输出永远是字符串，值为 null 时页面显示 null。

想让某个值能被 getProperty 读出来，就得给它配一个 get 方法。

### 4.6 setProperty：给属性赋值

三种写法：

**一、用字符串或表达式赋值**

```jsp
<jsp:setProperty name="smallCar" property="tradeMark" value="宝马X6"/>
<jsp:setProperty name="smallCar" property="number" value="<%= carNo %>"/>
```

字符串会自动转成属性的类型，转不了抛 NumberFormatException。

**二、用表单参数批量赋值**

```jsp
<jsp:setProperty name="smallCar" property="*"/>
```

要求表单的 name 和 bean 的属性名完全相同，服务器自动匹配、自动转换类型。不一致就赋不上，而且不报错，页面显示 null，很难查。`*` 只匹配有 setter 的属性，多余的表单字段会被忽略。

完整的表单流程要两个页面。提交页：

```jsp
<%-- inputCar.jsp --%>
<form action="showCar.jsp" method="post">
    品牌：<input type="text" name="tradeMark"/>
    牌号：<input type="text" name="number"/>
    <input type="submit" value="提交"/>
</form>
```

接收页：

```jsp
<%-- showCar.jsp --%>
<%@ page contentType="text/html;charset=UTF-8" pageEncoding="UTF-8" %>
<%@ page import="com.bean.Car" %>
<%
    request.setCharacterEncoding("UTF-8");
%>
<jsp:useBean id="smallCar" class="com.bean.Car" scope="page"/>
<jsp:setProperty name="smallCar" property="*"/>
品牌：<jsp:getProperty name="smallCar" property="tradeMark"/>
牌号：<jsp:getProperty name="smallCar" property="number"/>
```

编码要写在 setProperty 之前，因为 `property="*"` 在这一行就把所有参数读完了，之后再设编码无效。

**三、指定参数名赋值**

```jsp
<jsp:setProperty name="bean名" property="属性名" param="参数名"/>
```

参数名和属性名可以不同，适合表单字段名和类属性名对不上的情况。

例 4-4 把三个标记一起用：

```java
package com.bean;

public class Car {
    String tradeMark;
    String number;

    public String getTradeMark() { return tradeMark; }
    public void setTradeMark(String tradeMark) { this.tradeMark = tradeMark; }
    public String getNumber() { return number; }
    public void setNumber(String number) { this.number = number; }
}
```

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>car.jsp</title></head>
<body>
<jsp:useBean id="smallCar" class="com.bean.Car" scope="page"/>
<%
    String carNo = "京A8888";
%>
<%-- 用 setProperty 设置品牌 --%>
<jsp:setProperty property="tradeMark" name="smallCar" value="宝马X6"/>
<%-- 用表达式设置牌号 --%>
<jsp:setProperty property="number" name="smallCar" value="<%= carNo %>"/>
汽车的品牌是:<jsp:getProperty property="tradeMark" name="smallCar"/>
<br>汽车的牌号是:<jsp:getProperty property="number" name="smallCar"/>
</body>
</html>
```

运行结果是“宝马X6”和“京A8888”。注意 `value="<%= carNo %>"` 里的引号属于属性值，表达式本身不再加引号。

这两个类的字段是包级访问，原例如此，不影响它们作为 bean 使用。

### 4.7 易错点

- 漏写无参构造，运行时报错。
- getProperty 的 property 是属性名，不是方法名。
- `property="*"` 要求表单 name 和属性名完全一致。
- useBean 的 scope 要和 setAttribute 的域一致，否则取不到。
- 视图里取 Servlet 放好的对象，用 type 不用 class：用 class 会在找不到时偷偷新建一个，掩盖问题。

---

## 第 5 章 Servlet【简答·分析·设计｜重点】

这一章覆盖部署方式、生命周期、转发与重定向、Cookie 与 Session、MVC；第 8 章的用户模块就建立在这些内容上。

### 5.1 Servlet 是什么

Servlet 是运行在服务器端的 Java 小程序，负责接收请求、处理、返回响应。浏览器不执行它，是 Tomcat 执行它。

它和 JSP 的关系：JSP 最终也会被翻译成 Servlet，所以“JSP 是 Servlet 的一种写法”。区别是 JSP 以页面为主、适合展示，Servlet 以代码为主、适合控制流程。

写一个 Servlet 类，就是继承 `HttpServlet`，重写处理请求的方法。Tomcat 负责创建对象、调用方法，开发者只写业务。

Servlet 接口本身定义了 5 个方法：`init(ServletConfig)`、`getServletConfig()`、`getServletInfo()`、`service(ServletRequest, ServletResponse)`、`destroy()`。直接实现接口要把 5 个都写出来；GenericServlet 把除 service 外的四个都实现了；HttpServlet 又继承 GenericServlet，并实现 service，按请求方式分派到 doGet/doPost。所以日常开发继承 HttpServlet 就够了。

Servlet 对象不是开发者 new 的，是容器创建的。容器读配置或注解，知道类名，用反射调用无参构造创建对象，再调 init 完成初始化。一个 Servlet 类在容器里通常只有一个对象，所有请求共用它，成员变量因此不安全。

### 5.2 第一个 Servlet

```java
package servlet;

import java.io.IOException;
import java.io.PrintWriter;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

public class FirstServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    @Override
    protected void service(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();
        out.println("<html><body>");
        out.println("第一个Servlet类");
        out.println("</body></html>");
    }
}
```

逐段看：

- `package servlet;`：规范要求 Servlet 放在包里，不要用默认包；默认包里的类不能被别的包 import，容易冲突。
- `extends HttpServlet`：继承 HttpServlet，它已经实现了 Servlet 接口的大部分工作。
- `service(...)`：处理请求的方法，参数是请求对象和响应对象。
- `response.setContentType(...)`：告诉浏览器返回的是 HTML、编码是 UTF-8，不写中文会乱码。
- `response.getWriter()`：拿到输出流，往浏览器写内容。
- `setContentType` 要写在 `getWriter()` 之前，先拿流再设类型，编码可能不生效。
- 编译后的 class 要放在 `WEB-INF/classes`，依赖 jar 放在 `WEB-INF/lib`，容器才加载得到。

service 的签名里，request 和 response 是容器为这次请求创建的两个对象：request 封装浏览器发来的信息，response 封装要返回的内容。开发者不创建它们，只在方法里使用。

注解在 `jakarta.servlet.annotation` 包，RequestDispatcher 在 `jakarta.servlet` 包，URLEncoder 在 `java.net` 包，照抄代码时记得 import。

写完类还不能访问。Tomcat 不知道哪个 URL 对应这个类，必须先“部署”。

### 5.3 部署方式一：web.xml

web.xml 是 Web 应用的部署描述文件，放在 `web/WEB-INF/web.xml`。在 `<web-app>` 里加两组标记：

```xml
<servlet>
    <servlet-name>firstServlet</servlet-name>
    <servlet-class>servlet.FirstServlet</servlet-class>
</servlet>
<servlet-mapping>
    <servlet-name>firstServlet</servlet-name>
    <url-pattern>/firstServlet</url-pattern>
</servlet-mapping>
```

- `<servlet-name>` 是这个 Servlet 的名字，同一个 web.xml 里不能重名。
- `<servlet-class>` 是带包名的完整类名。
- `<servlet-mapping>` 把名字和 URL 对上，`<url-pattern>` 是浏览器访问的路径。
- 两处的 `<servlet-name>` 必须一模一样，写错一个就 404。

部署后访问 `http://localhost:8080/应用名/firstServlet`。

web.xml 里还能配这些：`<load-on-startup>1</load-on-startup>` 让容器启动时就创建并 init，而不是等第一次请求；`<init-param>` 给 init 方法读初始化参数；同一个 `<servlet>` 可以配多个 `<url-pattern>`，一个 Servlet 响应多个地址。`<url-pattern>` 支持四种写法：`/abc` 精确匹配，`/abc/*` 路径匹配，`*.do` 扩展名匹配，`/` 默认匹配。

`<url-pattern>` 的匹配有优先级：精确匹配（`/abc`）最高，其次是最长路径匹配（`/abc/*`），再次是扩展名匹配（`*.do`），最后是默认匹配（`/`）。一个请求命中多条时，按这个顺序取第一条。

### 5.4 部署方式二：@WebServlet

从 Servlet 3.0 开始可以用注解，不必写 web.xml：

```java
@WebServlet(name = "secondServlet", urlPatterns = {"/secondServlet"})
public class SecondServlet extends HttpServlet { ... }
```

常用属性：

| 属性 | 作用 | 等价于 |
| --- | --- | --- |
| name | Servlet 的名字 | `<servlet-name>` |
| value | URL 模式 | urlPatterns，二者不能同时用 |
| urlPatterns | URL 模式 | `<url-pattern>` |
| loadOnStartup | 加载顺序 | `<load-on-startup>` |
| initParams | 初始化参数 | `<init-param>` |

只给一个路径时可以简写成 `@WebServlet("/secondServlet")`。value 和 urlPatterns 给一个就行，同时给时忽略 value。

`initParams` 里的 `@WebInitParam` 是子注解，只有 name 和 value 两个属性，分别对应 web.xml 的 `<param-name>` 和 `<param-value>`，两个都必填。它不能单独标在类上，只能写在 `@WebServlet` 或 `@WebFilter` 的 `initParams` 数组里，取的时候用 `config.getInitParameter("名字")`。

注解还有 `asyncSupported`（是否支持异步）、`displayName`、`description` 等属性，平时用得最多的是 name、urlPatterns、loadOnStartup、initParams 四个。注解和 web.xml 同时存在时，如果 web.xml 的 `<web-app metadata-complete="true">`，容器会忽略所有注解；同名 Servlet 两处都配，启动时可能报冲突。

两种方式功能等价，选一种。同一个 Servlet 两处都配会冲突。

两者对比：web.xml 集中管理、改配置不用重新编译、能看全貌，但文件会越来越长；注解写在类上、开发快、就近维护，但分散，改完要重新编译。

### 5.5 生命周期【简答·分析｜重点】

Servlet 对象的生命周期分三个阶段：

1. 初始化：第一次被请求时，服务器创建对象，调用 `init()`，只一次。
2. 服务：每次请求，服务器开一个新线程，在该线程里调用 `service()`，每个请求一次。
3. 销毁：服务器关闭时调用 `destroy()`，只一次。

容器启动时先读 web.xml 和注解，建立“URL → Servlet 类”的映射表。第一次请求到来（或 load-on-startup 指定的启动时机），容器创建对象并调用 init；之后的每个请求，容器从线程池取一个线程，在该线程里调用 service，所以多个请求是并发的。destroy 之前，容器会等正在处理的请求结束，再让对象消亡。

init 只执行一次，但如果有多个请求同时到达，容器保证只有一个线程去创建和初始化，其余请求等待。这就是“init 只一次”的实现方式，不是靠开发者加锁。

例 5-3：

```java
@WebServlet(name = "thirdServlet", urlPatterns = {"/thirdServlet"},
        initParams = {@WebInitParam(name = "firstParam", value = "one"),
                      @WebInitParam(name = "secondParam", value = "two")})
public class ThirdServlet extends HttpServlet {

    private static final long serialVersionUID = 1L;
    private String first = null;
    private String second = null;
    private static int count = 0;

    public void init(ServletConfig config) throws ServletException {
        first = config.getInitParameter("firstParam");
        second = config.getInitParameter("secondParam");
        System.out.println("第一个参数值：" + first);
        System.out.println("第二个参数值：" + second);
    }

    protected void service(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        count++;
        System.out.println("您是第" + count + "个客户端请求该Servlet！");
    }

    public void destroy() {
    }
}
```

连续请求 3 次，控制台输出：

```
第一个参数值：one
第二个参数值：two
您是第1个客户端请求该Servlet！
您是第2个客户端请求该Servlet！
您是第3个客户端请求该Servlet！
```

前两行只出现一次，因为 init 只执行一次；后面三行每次请求都出现。count 是 static 成员变量，属于类、被所有线程共享，所以能累加。（这里只演示共享。真并发时 `count++` 会少记。）

回答生命周期的问题就按这个套路：init 一次、service 每次、destroy 一次；成员变量共享，局部变量独享。如果代码把 count 写成普通成员变量，结论一样，因为 Servlet 对象只有一个；写成方法里的局部变量，就不会累加。

（例 5-3 的 init 没有调用 `super.init(config)`，实际写的时候要补，否则后面 `getServletConfig()` 拿不到配置；或者干脆重写无参的 init。）

### 5.6 从页面访问 Servlet

两种入口：表单和超链接。

```html
<form action="loginServlet" method="post">
    用户名：<input type="text" name="user"/>
    密码：<input type="password" name="pwd"/>
    <input type="submit" value="提交"/>
</form>

<a href="loginServlet?user=zhangsan&pwd=123">查看用户名和密码</a>
```

表单的 action、超链接的 href 都要和 `<url-pattern>` 或 `@WebServlet` 的值对上。表单的 method 决定服务端收到 GET 还是 POST；超链接一定是 GET，参数直接拼在 URL 上。

例 5-4 是一个完整的登录页加 Servlet：

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>login.jsp</title></head>
<body>
<form action="loginServlet" method="post">
<table>
<tr>
<td>用户名：</td>
<td><input type="text" name="user"/></td>
</tr>
<tr>
<td>密码：</td>
<td><input type="password" name="pwd"/></td>
</tr>
<tr>
<td><input type="submit" value="提交"/></td>
<td><input type="reset" value="重置"/></td>
</tr>
</table>
</form>
</body>
</html>
```

```java
@WebServlet(name = "loginServlet", urlPatterns = {"/loginServlet"})
public class LoginServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    protected void service(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();
        String name = request.getParameter("user");
        String password = request.getParameter("pwd");
        out.println("<html><body>");
        if (name == null || name.length() == 0) {
            out.println("请输入用户名");
        } else if (password == null || password.length() == 0) {
            out.println("请输入密码");
        } else if (name.length() > 0 && password.length() > 0) {
            if (name.equals("zhangsan") && password.equals("lisi")) {
                out.println("信息输入正确");
            } else {
                out.println("信息输入错误");
            }
        }
        out.println("</body></html>");
    }
}
```

这段代码把登录的四个动作走全了：取参数、判空、比对、输出结果。第 8 章用户模块的登录逻辑就是它的扩展版，只是把“写死比对”换成“查数据库”。

### 5.7 doGet 与 doPost

服务器收到请求后，service() 先看请求方式：是 GET 就调用 doGet()，是 POST 就调用 doPost()。所以 Servlet 里不用重写 service，直接继承即可；要分别处理两种请求，就重写 doGet 和 doPost。

如果两种请求处理完全一样，可以只写一个，在另一个里调用它：

```java
protected void doGet(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {
    doPost(request, response);
}
```

例 5-5 用同一个 Servlet 处理两个表单：get 表单算周长，post 表单算面积。

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>inputLader.jsp</title></head>
<body>
<h2>输入矩形的长和宽，提交给Servlet(post方式)求面积：</h2>
<form action="getLengthOrAreaServlet" method="post">
长：<input type="text" name="length"/><br/>
宽：<input type="text" name="width"/><br/>
<input type="submit" value="提交"/>
</form>

<br/>

<h2>输入矩形的长和宽，提交给Servlet(get方式)求周长：</h2>
<form action="getLengthOrAreaServlet" method="get">
长：<input type="text" name="length"/><br/>
宽：<input type="text" name="width"/><br/>
<input type="submit" value="提交"/>
</form>
</body>
</html>
```

```java
@WebServlet(name = "getLengthOrAreaServlet", urlPatterns = {"/getLengthOrAreaServlet"})
public class GetLengthOrAreaServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();
        String l = request.getParameter("length");
        String w = request.getParameter("width");
        out.println("<html><body>");
        double m = 0, n = 0;
        try {
            m = Double.parseDouble(l);
            n = Double.parseDouble(w);
            out.println("矩形的周长是:" + (m + n) * 2);
        } catch (NumberFormatException e) {
            out.println("请输入数字字符！");
        }
        out.println("</body></html>");
    }

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();
        String l = request.getParameter("length");
        String w = request.getParameter("width");
        out.println("<html><body>");
        double m = 0, n = 0;
        try {
            m = Double.parseDouble(l);
            n = Double.parseDouble(w);
            out.println("矩形的面积是:" + m * n);
        } catch (NumberFormatException e) {
            out.println("请输入数字字符！");
        }
        out.println("</body></html>");
    }
}
```

两段结构一样，只是公式不同。try-catch 处理“用户输入的不是数字”，`Double.parseDouble` 遇到字母会抛 NumberFormatException。参数根本没传时 `l` 是 null，抛的是 NullPointerException，catch 接不住，要单独判空。

只重写了 doGet 的 Servlet，用 POST 提交会怎样？HttpServlet 默认的 doPost 返回 405（方法不允许）。反过来只写 doPost、用 GET 访问，也一样。

### 5.8 重定向与转发【简答·设计｜重点】

两者都是“从一个页面跳到另一个页面”，机制完全不同。

**重定向**：`response.sendRedirect(String location)`。服务器返回 302 和新的 Location，浏览器收到后自动再发一次请求。

**转发**：`request.getRequestDispatcher(String url).forward(request, response)`。服务器内部把同一个请求交给另一个资源，浏览器只发了一次请求。

例 5-6 把两者放在一个 Servlet 里：数据不完整就重定向回登录页，数据完整就转发给 ShowServlet 显示。

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>redirectForward.jsp</title></head>
<body>
<form action="redirectForwardServlet" method="post">
<table>
<tr>
<td>用户名:</td>
<td><input type="text" name="user"/></td>
</tr>
<tr>
<td>密码:</td>
<td><input type="password" name="pwd"/></td>
</tr>
<tr>
<td><input type="submit" value="提交"/></td>
<td><input type="reset" value="重置"/></td>
</tr>
</table>
</form>
</body>
</html>
```

```java
@WebServlet(name = "redirectForwardServlet", urlPatterns = {"/redirectForwardServlet"})
public class RedirectForwardServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        doPost(request, response);
    }

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        String name = request.getParameter("user");
        String password = request.getParameter("pwd");
        if (name == null || name.length() == 0) {
            response.sendRedirect("redirectForward.jsp");
        } else if (password == null || password.length() == 0) {
            response.sendRedirect("redirectForward.jsp");
        } else if (name.length() > 0 && password.length() > 0) {
            RequestDispatcher dis = request.getRequestDispatcher("showServlet");
            dis.forward(request, response);
        }
    }
}
```

```java
@WebServlet(name = "showServlet", urlPatterns = {"/showServlet"})
public class ShowServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        doPost(request, response);
    }

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html; charset=UTF-8");
        PrintWriter out = response.getWriter();
        out.println("您的用户名是:" + request.getParameter("user"));
        out.println("<br>您的密码是:" + request.getParameter("pwd"));
    }
}
```

为什么失败用重定向、成功用转发：失败要回到一个干净的登录页，地址栏也回到登录页；成功要让 ShowServlet 读到同一个请求里的 user 和 pwd，只能用转发。

| 对比项 | 重定向 | 转发 |
| --- | --- | --- |
| 请求次数 | 2 次 | 1 次 |
| 谁在跳 | 浏览器 | 服务器内部 |
| 地址栏 | 变成新地址 | 不变 |
| request 数据 | 丢失 | 保留 |
| 目标 | 任意 URL，可跨站 | 只能本应用内 |
| 写法 | `sendRedirect` | `getRequestDispatcher(...).forward(...)` |

底层区别：重定向是 302 加 Location，浏览器自己再发一次；转发是容器内部换一个资源处理，浏览器全程不知道。

`request.getContextPath()` 返回应用的上下文路径，通常就是 `/应用名`。路径写法有三种情况：

| 写在哪 | 以 / 开头 | 不以 / 开头 |
| --- | --- | --- |
| 转发 getRequestDispatcher | 从应用根算，`/userCenter` | 相对当前请求的目录 |
| 重定向 sendRedirect | 从站点根算，要自己拼 `request.getContextPath()` | 相对当前请求的目录 |
| 表单 action / 超链接 | 从站点根算，同样要拼 contextPath | 相对当前页面 |

拿不准就一律拼 `request.getContextPath()`，从哪个页面进来都不会错。

RequestDispatcher 除了 forward，还有 include：把另一个 Servlet 的输出插进当前响应，当前 Servlet 还能接着写。include 时 `getRequestURI()` 仍是原请求的 URI，查询串要到 `javax.servlet.include.query_string` 属性里取，`getQueryString()` 返回的还是原请求的查询串。

选择原则：要跳外部、要地址栏变化、要避免表单重复提交，用重定向；要带着数据走、要隐藏跳转过程，用转发。MVC 里 Servlet 把结果交给 JSP 显示，用转发。

### 5.9 Cookie：把信息存在浏览器【简答·设计｜重点】

HTTP 是无状态的，服务器不记得上一次请求是谁发的。要“记住用户”，只能让浏览器每次请求主动带上一段信息，这段信息就是 Cookie。

流程四步：服务器在响应头加 `Set-Cookie: name=value`；浏览器按域名和路径存下来；之后每次请求自动在请求头加 `Cookie: name=value`；服务器用 `request.getCookies()` 取出来按名字找。

Java 端：

```java
// 写
Cookie c = new Cookie("rememberUser", URLEncoder.encode("zhangsan", "utf-8"));
c.setMaxAge(7 * 24 * 60 * 60);   // 7 天，单位秒
c.setPath(request.getContextPath());
response.addCookie(c);

// 读
Cookie[] cookies = request.getCookies();
if (cookies != null) {
    for (Cookie item : cookies) {
        if ("rememberUser".equals(item.getName())) {
            String name = URLDecoder.decode(item.getValue(), "utf-8");
        }
    }
}

// 删
Cookie del = new Cookie("rememberUser", "");
del.setMaxAge(0);
del.setPath(request.getContextPath());
response.addCookie(del);
```

`setMaxAge` 是三档开关：正数表示多少秒后失效，存硬盘，关浏览器还在；负数只在内存，关浏览器就没（默认 -1）；0 表示立即删除，用来清 Cookie。

删除 Cookie 要三个条件同时满足：同名、同路径、MaxAge 为 0，少一个都删不掉。

URLEncoder.encode 和 URLDecoder.decode 会抛 UnsupportedEncodingException，放在 Servlet 方法里（已经声明 IOException）或自己 try-catch。

Cookie 存的是明文，不要放密码；单个 Cookie 约 4KB，数量也有限；中文要 URLEncoder，否则可能乱码或抛异常。

Cookie 类常用的方法：

| 方法 | 作用 |
| --- | --- |
| `getName()` | 取名字，名字创建后不能改 |
| `getValue()` / `setValue(String)` | 取/改值 |
| `setMaxAge(int)` | 有效期，秒 |
| `getMaxAge()` | 取有效期 |
| `setPath(String)` | 生效路径，默认是当前页面所在目录 |
| `setDomain(String)` | 生效域名 |
| `setHttpOnly(boolean)` | 禁止 JavaScript 读取，防 XSS 偷 Cookie |
| `setSecure(boolean)` | 只在 HTTPS 下发送 |

一个 Cookie 由名字、值、有效期、路径、域名几部分组成。浏览器判断“这个 Cookie 要不要带”时，同时看域名和路径：访问的地址在域名和路径范围内，才带。所以删除时只改 MaxAge 不够，路径或域名对不上，浏览器会当成另一个 Cookie，删不掉。

Cookie 的典型用途是“记住用户名”“购物车编号”“跟踪用户行为”。因为存在客户端、可以被查看和修改，只能放不敏感的数据；登录状态一般还是放 Session。

### 5.10 Session：把信息存在服务器【简答·设计｜重点】

Cookie 存在浏览器，Session 存在服务器。用户第一次访问，服务器创建 session 对象，分配唯一 ID，通过 Cookie 把 `JSESSIONID` 发给浏览器；之后浏览器每次带着这个 ID，服务器凭 ID 找回对应的 session。

拿 session 的两种写法：

```java
HttpSession session = request.getSession(true);  // 有就返回，没有就新建
HttpSession session = request.getSession(false); // 有就返回，没有返回 null
```

`true` 是默认值。判断用户是否登录要用 `getSession(false)`，否则每个访客都会被白建一个空会话，白占内存，判断前还要多做一次 null 检查。

常用方法：`setAttribute`、`getAttribute`、`removeAttribute`、`getId`、`invalidate`、`isNew`、`setMaxInactiveInterval`。

例 5-7 用两个 Servlet 演示存和取：

```jsp
<%-- useSession.jsp --%>
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"><title>useSession.jsp</title></head>
<body>
<form action="sendMyName" method="post">
<table>
<tr>
<td>用户名：</td>
<td><input type="text" name="user"/></td>
</tr>
<tr>
<td><input type="submit" value="提交"/></td>
</tr>
</table>
</form>
</body>
</html>
```

```java
@WebServlet(name = "useSession", urlPatterns = {"/sendMyName"})
public class UseSessionServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    public void init(ServletConfig config) throws ServletException {
        super.init(config);
    }

    public void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();
        String name = request.getParameter("user");
        if (null == name || name.trim().length() == 0) {
            response.sendRedirect("useSession.jsp");
        } else {
            HttpSession session = request.getSession(true);
            session.setAttribute("myName", name);
            out.println("<html><body>");
            out.println("您请求的 Servlet 对象是:" + getServletName());
            out.println("<br>您的会话 ID 是:" + session.getId());
            out.println("<br>请单击请求另一个 Servlet:");
            out.println("<br><a href='showMyName'>请求另一个 Servlet</a>");
            out.println("</body></html>");
        }
    }

    public void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        doPost(request, response);
    }
}
```

```java
@WebServlet(name = "showName", urlPatterns = {"/showMyName"})
public class ShowNameServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    public void init(ServletConfig config) throws ServletException {
        super.init(config);
    }

    public void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();
        HttpSession session = request.getSession(true);
        String name = (String) session.getAttribute("myName");
        out.println("<html><body>");
        out.println("您请求的 Servlet 对象是:" + getServletName());
        out.println("<br>您的会话 ID 是:" + session.getId());
        out.println("<br>您的会话中存储的用户名是:" + name);
        out.println("</body></html>");
    }

    public void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        doPost(request, response);
    }
}
```

两个 Servlet 打出的会话 ID 相同，说明拿到的是同一个 session。页面跳转时浏览器一直带着 JSESSIONID，服务器就能找回它。

代码里的 `getServletName()` 打出的是 `@WebServlet(name = "useSession")` 里的名字，不是类名，所以显示 useSession 而不是 UseSessionServlet。它来自 ServletConfig，而 config 是 `init(ServletConfig)` 传进来的，所以重写 init 必须调 `super.init(config)`，否则拿不到。例 5-7 里那个空的 init 就是为这个写的。

会话失效的三种情况：调用 `invalidate()`；超过最大空闲时间；浏览器关闭后不再带原来的 JSESSIONID（服务器端对象要等超时才回收，但用户看到的效果是重新登录）。

HttpSession 常用的方法：

| 方法 | 作用 |
| --- | --- |
| `setAttribute(String, Object)` | 存对象，值可以是任意 Java 对象 |
| `getAttribute(String)` | 取对象，没有返回 null，取出来要强转 |
| `removeAttribute(String)` | 删一个属性 |
| `getId()` | 取会话 ID，就是 JSESSIONID 的值 |
| `isNew()` | 是否是刚创建、还没被客户端确认的会话 |
| `getCreationTime()` | 创建时间，毫秒 |
| `getLastAccessedTime()` | 最后一次访问时间 |
| `setMaxInactiveInterval(int)` | 最大空闲时间，秒 |
| `invalidate()` | 让会话立即失效，里面的属性全清掉 |

session 不是一开始就有的。第一次调用 `request.getSession()` 时才创建，容器生成一个随机 ID，在响应头里加 `Set-Cookie: JSESSIONID=...`。浏览器之后每次请求都带这个 Cookie，容器按 ID 找到对应的 session 对象。所以“session 靠 Cookie 传 ID”这句话要说完整：session 数据在服务器，ID 在 Cookie 里。

如果浏览器禁用了 Cookie，ID 传不过去，可以改用 URL 重写：用 `response.encodeURL("目标地址")` 生成带 `;jsessionid=...` 的链接，容器从 URL 里取 ID。表单提交则用 `response.encodeURL` 或隐藏域。

session 的超时可以在三处设：`conf/web.xml` 的 `<session-timeout>` 是全局默认，单位分钟；项目的 web.xml 覆盖全局；`setMaxInactiveInterval` 只对当前会话生效，单位秒。

### 5.11 Cookie 与 Session 对比

| 对比项 | Cookie | Session |
| --- | --- | --- |
| 存储位置 | 浏览器 | 服务器 |
| 存什么 | 字符串键值对 | 任意对象 |
| 大小 | 单个约 4KB | 受服务器内存限制 |
| 安全 | 明文，可篡改 | 只暴露 ID |
| 生命周期 | 由 MaxAge 决定 | 会话超时或 invalidate |
| 跨应用 | 同域可共享 | 每个应用独立 |

会话跟踪不止这两种。四种常见方式：Cookie、Session、URL 重写（把 JSESSIONID 拼在链接上，`response.encodeURL("a.jsp")`）、隐藏表单域（`<input type="hidden" name="sid" value="...">`）。浏览器禁用 Cookie 时，URL 重写还能用。

### 5.12 MVC 模式【设计｜重点】

JSP Model 2 就是 JSP + Servlet + JavaBean 的 MVC 写法：JSP 只做视图，Servlet 做控制器，JavaBean 做模型。Model 1 则是把业务直接写在 JSP 里，页面一复杂就乱。

Model 1 和 Model 2 的区别，本质是“业务逻辑放哪”。Model 1 用 JSP 直接收参数、调业务、显示结果，页面里既有 HTML 又有 Java，小项目快，大项目没法维护。Model 2 把控制权交给 Servlet：Servlet 收参数、调模型、选视图，JSP 只负责显示。

MVC 把应用分成三块：

- 模型 Model：存数据、做业务，JavaBean 和普通 Java 类；
- 视图 View：提交数据、显示数据，JSP；
- 控制器 Controller：接请求、决定调用哪个模型、把结果交给哪个视图，Servlet。

| 角色 | 实现 | 职责 |
| --- | --- | --- |
| View | JSP | 表单收集数据；显示模型里的数据 |
| Controller | Servlet | 取参数、调用业务、把结果放进模型、转发给视图 |
| Model | JavaBean + 业务类 | 实体存数据；业务做校验、计算、查库 |

一次请求在 MVC 里的走向：浏览器提交表单 → 控制器 Servlet 取参数 → 控制器创建/调用模型，模型校验或查库 → 控制器把结果放进 request（或 session）→ 控制器 forward 到 JSP → JSP 取出数据渲染 HTML。整条链上，Servlet 不输出 HTML，JSP 不写业务逻辑，模型不碰 request 和 response。

模型的生命周期由存放的域决定：放 request，一次请求有效，转发能取、重定向不能；放 session，一次会话有效，跨请求都在；放 application，所有用户共享。登录用户一般放 session，一次性结果一般放 request。

三种周期的代码是同一个模板，只改两处：

1. 控制器里建模型、填数据；
2. 把模型 `setAttribute` 到某个域，再 `forward` 到 JSP；
3. 视图用 `<jsp:useBean id="user" type="dto.User" scope="request"/>` 加 `getProperty` 取值。

视图用 type 不用 class，是因为视图不负责创建对象；用 class 的话，域里找不到时容器会偷偷新建一个空对象，页面显示 null，bug 被藏起来。scope 必须和 setAttribute 的域一致，存在 request 却写 session，用 type 会直接抛异常。

request 周期只能 forward，不能 sendRedirect，因为重定向是第二次请求，request 已经换了。session 和 application 周期两种跳转都行，数据在服务器上，第二次请求还找得到。

例 5-8 是一个完整的登录 MVC：

```java
package dto;

public class User {
    private String name;
    private String pwd;

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getPwd() { return pwd; }
    public void setPwd(String pwd) { this.pwd = pwd; }
}
```

```java
package service;

import dto.User;

public class UserCheck {
    public boolean validate(User user) {
        if (user != null && "JSPMVC".equals(user.getName())) {
            return "MVC".equals(user.getPwd());
        }
        return false;
    }
}
```

```java
@WebServlet(name = "loginCheckServlet", urlPatterns = {"/loginCheckServlet"})
public class LoginCheckServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        doPost(request, response);
    }

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        String name = request.getParameter("name");
        String pwd = request.getParameter("pwd");

        User user = new User();
        user.setName(name);
        user.setPwd(pwd);

        UserCheck uc = new UserCheck();
        if (uc.validate(user)) {
            request.setAttribute("user", user);
            RequestDispatcher dis = request.getRequestDispatcher("loginSuccess.jsp");
            dis.forward(request, response);
        } else {
            response.sendRedirect("loginCheck.jsp");
        }
    }
}
```

```jsp
<%-- loginCheck.jsp --%>
<form action="loginCheckServlet" method="post">
    用户名：<input type="text" name="name"/>
    密码：<input type="password" name="pwd"/>
    <input type="submit" value="提交"/>
</form>
```

```jsp
<%-- loginSuccess.jsp --%>
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<jsp:useBean id="user" type="dto.User" scope="request"/>
恭喜<jsp:getProperty property="name" name="user"/>登录成功！
```

这段代码把 MVC 走了一遍：视图提交，控制器取参数、封装模型、调用业务，业务返回结果，控制器把模型放进 request 并转发，视图用 useBean 取出显示。这里的 User 只留了 name 和 pwd 两个字段，第 8 章的 User 是完整版；两处字段不同，写的时候别混。

模型的三种生命周期：放 request，一次请求有效，转发能取、重定向不能；放 session，一次会话有效，转发重定向都能取；放 application，所有用户共享。

setAttribute 的 key 必须和 useBean 的 id 一致；视图的 scope 必须和存放的域一致，存在 request 里却写 session，用 type 时直接抛异常；视图用 type 不用 class，class 会在找不到时新建，掩盖问题。

### 5.13 MVC 与三层架构

MVC 是表现层内部的划分，三层架构是更大的划分：controller 接请求、service 写业务、dao 访问数据库、entity 放实体。两者能叠在一起：Servlet 既是 MVC 的 Controller，也是三层里的 controller；JavaBean 实体既是 Model，也是 entity；业务类就是 service；查库的类就是 dao。

这里不要求把 service 层单独拆出来，但 Controller、Model、View 的职责要分清楚。

### 5.14 易错点

- 重定向后 request 数据没了，别在重定向后 getAttribute。
- forward 之后不能再写响应体。
- `getSession()` 默认新建会话，判断登录用 `getSession(false)`。
- Cookie 的 MaxAge 单位是秒；删除要同名、同路径、值为 0。
- Servlet 只有一个对象，成员变量被所有线程共享，不要拿它存每个用户的数据。
- 只重写 doGet 时，POST 请求返回 405。

---

## 第 6 章 过滤器 Filter【选择｜次要】

按老师给的范围，本章出 1 个选择题。需要知道它是什么、在哪一层、三个方法叫什么。编码过滤器可以在设计题里顺手写。

### 6.1 Filter 是干什么的

有些事每个 Servlet 都要做：设置编码、检查登录、记录日志。写在每个 Servlet 里重复，写在公共类里又没人调用。过滤器就是插在请求和 Servlet 之间的一道关卡。

正常流程是“请求 → Servlet → 响应”。加了过滤器变成“请求 → 过滤器 → Servlet → 过滤器 → 响应”。它可以在请求到达 Servlet 之前改参数、做校验、拦住不让过，也可以在响应发出之前改内容、加响应头。

典型用途：统一编码、登录校验、权限控制、访问日志、敏感词过滤。

### 6.2 Filter 接口的三个方法

写一个过滤器，实现 `jakarta.servlet.Filter` 接口：

| 方法 | 什么时候调用 | 作用 |
| --- | --- | --- |
| `init(FilterConfig)` | 过滤器初始化时，一次 | 读初始化参数 |
| `doFilter(request, response, chain)` | 每次请求匹配时 | 写过滤逻辑 |
| `destroy()` | 服务器关闭时，一次 | 释放资源 |

`doFilter` 里有一句关键代码：

```java
chain.doFilter(request, response);
```

调用了它，请求才继续往下走（下一个过滤器或目标 Servlet）；不调用，请求就停在这里，后面的 Servlet 收不到。这就是“拦截”和“放行”的唯一区别。

### 6.3 部署

web.xml 方式：

```xml
<filter>
    <filter-name>encodingFilter</filter-name>
    <filter-class>filter.EncodingFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>encodingFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

注解方式：

```java
@WebFilter(filterName = "encodingFilter", urlPatterns = "/*")
public class EncodingFilter implements Filter { ... }
```

`/*` 表示所有请求都过滤；也可以写 `/user/*`、`*.jsp`，只过滤一部分。

多个过滤器组成链。拦截路径相同时，先按 web.xml 里 `<filter-mapping>` 出现的顺序执行，再按注解过滤器类名的字典顺序执行。链是先进后出：请求按顺序进过滤器，响应按相反顺序回来。有严格要求顺序时用 web.xml，注解没法指定顺序。

过滤器除了按 URL 匹配，还能按 Servlet 名字匹配：`@WebFilter(servletNames = {"loginServlet"})`，web.xml 里对应 `<filter-mapping><servlet-name>loginServlet</servlet-name></filter-mapping>`。名字取的是 `@WebServlet(name=...)` 的 name，不是类名。几个 Servlet 的 URL 没有共同前缀、又想只过滤它们时，用这个。

### 6.4 例 6-1：最简单的过滤器

```java
package filter;

import java.io.IOException;
import java.io.PrintWriter;
import jakarta.servlet.*;
import jakarta.servlet.http.*;

public class FirstFilter implements Filter {
    public void init(FilterConfig fConfig) throws ServletException { }

    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();
        out.print("首先执行过滤器<br>");
        chain.doFilter(request, response);
    }

    public void destroy() { }
}
```

把 url-pattern 配成 `/firstFilter`，访问这个 Servlet 时会先看到“首先执行过滤器”，再看到它自己的内容。配成 `/*` 会把图片、CSS 也拦下来，都先塞一行文字、再把类型设成 text/html，页面就花了。编码过滤器可以挂 `/*`，因为它只设编码，不往响应里写内容。

### 6.5 编码过滤器

```java
@WebFilter("/*")
public class EncodingFilter implements Filter {
    private String encoding = "UTF-8";

    public void init(FilterConfig config) throws ServletException {
        String value = config.getInitParameter("encoding");
        if (value != null && !value.trim().isEmpty()) {
            encoding = value;
        }
    }

    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        request.setCharacterEncoding(encoding);
        response.setCharacterEncoding(encoding);
        chain.doFilter(request, response);
    }

    public void destroy() { }
}
```

它把“每个 Servlet 都要写 setCharacterEncoding”这件事集中到一处。contentType 交给各个 Servlet 自己设，否则返回 JSON 或图片的响应会被错标成 HTML。设计题里加上它，横切逻辑就集中到一处。

这段代码里的 `config.getInitParameter("encoding")` 读的是配置里声明过的参数，但上面的注解没写 `initParams`，所以实际读到 null，只是被后面的判空兜底成 UTF-8。要让它真正可配，得补上：

```java
@WebFilter(urlPatterns = "/*",
        initParams = {@WebInitParam(name = "encoding", value = "UTF-8")})
```

web.xml 里对应的写法是 `<filter>` 里加 `<init-param><param-name>encoding</param-name><param-value>UTF-8</param-value></init-param>`。init 只执行一次，参数读一次存成成员变量，doFilter 里不要再重复读。

### 6.6 登录验证过滤器

过滤器的另一个典型用途是登录校验：没登录的人访问任何页面，都先被拦回登录页。doFilter 的形参是 ServletRequest 和 ServletResponse，要用 session、getRequestURI、sendRedirect，得先强转成 Http 版：

```java
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
        throws IOException, ServletException {
    HttpServletRequest req = (HttpServletRequest) request;
    HttpServletResponse resp = (HttpServletResponse) response;

    String path = req.getRequestURI().substring(req.getContextPath().length());
    if (path.equals("/login.jsp") || path.equals("/login")) {
        chain.doFilter(request, response);
        return;
    }

    HttpSession session = req.getSession(false);
    if (session == null || session.getAttribute("user") == null) {
        resp.sendRedirect(req.getContextPath() + "/login.jsp");
        return;
    }

    chain.doFilter(request, response);
}
```

几个细节：getRequestURI 带应用名，减去 getContextPath 才是应用内路径，避免同名路径误判；登录页和登录 Servlet 要放行，否则永远登不进去；拦截时必须 return，不 return 后面的代码照样执行；放行才调 chain.doFilter。

### 6.7 监听器

第 6 章的标题是“过滤器与监听器”，除了 Filter，还有 Listener。监听器监听三大域对象的创建、销毁和属性变化，事件发生时容器自动回调，不需要谁去调用。

按监听对象分三类，每类两个方法：

| 接口 | 监听什么 | 方法 |
| --- | --- | --- |
| `ServletContextListener` | application 的创建和销毁 | `contextInitialized`、`contextDestroyed` |
| `HttpSessionListener` | session 的创建和销毁 | `sessionCreated`、`sessionDestroyed` |
| `ServletRequestListener` | request 的创建和销毁 | `requestInitialized`、`requestDestroyed` |

属性变化还有三个方法：`attributeAdded`、`attributeReplaced`、`attributeRemoved`，分别在某域加属性、改属性、删属性时触发。

部署用 web.xml 的 `<listener><listener-class>类名</listener-class></listener>`，或者 `@WebListener` 注解。加载顺序是“监听器 → 过滤器 → Servlet”。

典型用途是在线人数统计：ServletContextListener 在应用启动时建一个 List，HttpSessionListener 在 session 创建时加一、销毁时减一。

### 6.8 本章要点

- 过滤器在 Servlet 处理请求之前、响应发出之前工作。
- Filter 接口三个方法：init、doFilter、destroy。
- 放行与拦截的区别：有没有调用 `chain.doFilter`。
- 部署方式：web.xml 的 filter + filter-mapping，或 `@WebFilter`。

---

## 第 7 章 Ajax【选择｜次要】

按本次范围，Ajax 出 1 个选择题。记住三句话：Ajax 是不刷新页面就和服务器通信的技术；核心是 XMLHttpRequest；用 open 发请求、用 readyState 和 status 判断响应。

### 7.1 为什么要有 Ajax

传统网页每次操作都要提交整个页面、等服务器返回新页面。注册邮箱时最典型：填完一长串信息点提交，服务器才告诉你邮箱已被占用，页面一刷新，前面填的全没了。

Ajax 只把需要的数据发给服务器，服务器只返回数据，页面局部更新，其余部分不动。

### 7.2 Ajax 是什么

Ajax 是 Asynchronous JavaScript and XML（异步 JavaScript 和 XML），一种创建交互式网页的技术，让“不刷新页面向服务器发起请求”成为可能。

三个词拆开：异步，指请求发出去后页面不用等；JavaScript，指发起请求和处理响应都靠它；XML，是早期的传输格式，现在多用 JSON 或纯文本，名字没改。

（JavaScript 是浏览器里跑的脚本，能读写页面元素，代码里的 `document.getElementById` 就是取页面元素。）

### 7.3 核心：XMLHttpRequest

XMLHttpRequest 是 Ajax 的核心，用它和服务器异步通信。

```javascript
var xhr = new XMLHttpRequest();   // 现代浏览器
```

老 IE 用 `new ActiveXObject("Microsoft.XMLHTTP")`。教材的写法是先判断浏览器有没有这个能力，再决定用哪个：

```javascript
function createXHR() {
    var xhr = null;
    if (window.XMLHttpRequest) {
        xhr = new XMLHttpRequest();
    } else {
        xhr = new ActiveXObject("Microsoft.XMLHTTP");
    }
    return xhr;
}
```

`window.XMLHttpRequest` 是特性检测，判断“浏览器有没有这个对象”，比判断版本号可靠。写一次，全站复用。现代浏览器都有，直接写 `new XMLHttpRequest()` 也行。

### 7.4 发请求：open 和 send

```javascript
xhr.open(method, url, async);
xhr.send(content);
```

open 三个参数：请求方式、地址、是否异步（true 是默认值）。send 把请求发出去，content 只在 POST 时用。

GET：

```javascript
xhr.open("GET", "AjaxTestServlet?uname=zhangsan&upwd=123", true);
xhr.send();
```

POST：

```javascript
xhr.open("POST", "AjaxTestServlet", true);
xhr.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
xhr.send("uname=zhangsan&upwd=123");
```

POST 必须设 Content-Type，否则服务器按默认类型解析，取不到参数。

GET 会被浏览器缓存：同一个 URL 第二次请求，可能直接拿上次的结果，校验类功能会出现“改了没变”。解决办法是在 URL 后面拼一个每次都不同的参数，常见写法是 `?t=" + Math.random()`。中文参数还要 `encodeURIComponent`，这是编码问题，和缓存不是一回事。

什么时候用 POST：要更新服务器数据、要传大量数据、输入里有未知字符。

### 7.5 收响应：readyState、status、responseText

```javascript
xhr.onreadystatechange = function () {
    if (xhr.readyState === 4 && xhr.status === 200) {
        document.getElementById("tip").innerHTML = xhr.responseText;
    }
};
```

readyState 表示请求走到哪一步：

| 值 | 含义 |
| --- | --- |
| 0 | 对象已创建，还没 open |
| 1 | 已 open，还没 send |
| 2 | 已收到响应头，响应体还没到 |
| 3 | 正在接收 |
| 4 | 接收完毕 |

只有 4 才说明响应收完，但 4 不代表成功：服务器返回 500 时它也是 4。所以还要判断 `status === 200`。

标准说法是 readyState 为 3 或 4 时才能使用 status，不同浏览器实现有差异。代码里最稳的写法是两个条件一起判：`xhr.readyState === 4 && xhr.status === 200`。

responseText 是响应文本。它在 readyState 为 0、1、2 时是空字符串，3 时是还没收完的内容，4 才是完整的，所以取值一定写在 readyState 为 4 的分支里。

responseXML 是 XML 格式的响应，要同时满足两个条件才有值：readyState 为 4，且响应头 Content-Type 是 text/xml、application/xml 或以 +xml 结尾。不满足时它是 null，所以不能拿它当通用解。

返回 JSON 时用 `JSON.parse(xhr.responseText)` 转对象。

### 7.6 一个完整例子

```javascript
function checkUsername() {
    var name = document.getElementById("username").value;
    var xhr = new XMLHttpRequest();
    xhr.onreadystatechange = function () {
        if (xhr.readyState === 4 && xhr.status === 200) {
            document.getElementById("tip").innerHTML = xhr.responseText;
        }
    };
    xhr.open("GET", "checkUser?username=" + encodeURIComponent(name), true);
    xhr.send();
}
```

页面这边只要一个输入框和一个提示区：

```html
<input type="text" id="username" onblur="checkUsername()">
<span id="tip"></span>
```

输入框失焦时触发 checkUsername，结果写进 tip。服务端是一个普通 Servlet：

```java
@WebServlet("/checkUser")
public class CheckUserServlet extends HttpServlet {
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        String username = request.getParameter("username");
        boolean exists = userDao.findByUsername(username) != null;
        response.getWriter().print(exists ? "该用户名已被占用" : "可以使用");
    }
}
```

浏览器只把这一句话塞进提示区，页面其余部分不动。

Ajax 的实现可以拆成七步：

1. 在页面里给元素绑定触发事件，比如输入框的 onblur、按钮的 onclick；
2. 创建 XMLHttpRequest 对象；
3. 确定请求地址和参数；
4. 调用 open(method, url, async) 建立调用；
5. 给 onreadystatechange 指定回调函数；
6. 在回调里判断 readyState 和 status，取 responseText 处理；
7. 调用 send() 发出请求。

第 5 步要在第 7 步之前：先挂好回调再发送，否则响应回来时没人接。

### 7.7 本章要点

- Ajax 的含义：异步 JavaScript 和 XML。
- Ajax 的核心：XMLHttpRequest。
- 特点：不刷新页面、局部更新、异步。
- 发请求：open、send。
- 收响应：responseText、responseXML；状态：readyState、status。
- 什么时候用 POST：更新数据、传大量数据、含未知字符。

JSON 在这里只作补充，看到能读懂即可。它有两种结构：对象用 `{}` 包键值对，数组用 `[]` 包值列表，两者可以嵌套。比如 `{"name":"张三","hobby":["篮球","音乐"]}`，取名字用 `stu.name`，取第一个爱好用 `stu.hobby[0]`。

服务端返回的是一段字符串，前端要先转成对象才能取字段：`var stu = JSON.parse(xhr.responseText);`。反方向用 `JSON.stringify(stu)`，把对象转回字符串。老代码里常见 `eval("(" + text + ")")`，外面那对括号不能少：不加的话，`{` 会被当成语句块，不是对象。`eval` 会执行任意代码，能用 `JSON.parse` 就用它。

用 jQuery 发 Ajax 只要四行：

```javascript
$.ajax({
    url: "checkUser",
    type: "GET",
    data: { username: name },
    success: function (data) { $("#tip").text(data); }
});
```

url 是地址，type 是请求方式，data 是参数，success 是响应回来后的回调，参数 data 就是 responseText 的内容。dataType 写 "json" 时 jQuery 自动转对象，不用再 JSON.parse。整个表单一起提交可以用 `data: $("#myForm").serializeArray()`。

---

## 第 8 章 设计题：用户模块【设计｜重点】

设计题 3 道 40 分。按老师说的范围，从实验二的用户模块准备：注册、登录、注销、个人中心；图书、留言、成绩等业务可以照着同一套结构改。这一章按用户模块展开。

### 8.1 准备范围

老师给的范围是“设计题按实验二的用户模块准备”，具体题干没有人见过。下面按“用户模块”整理：注册、登录、注销、个人中心；换业务时改表名和字段就行。

编写顺序：表 → 实体 → DAO → Servlet → JSP → 配置。每一层只做自己的事。

### 8.2 表结构

```sql
CREATE DATABASE IF NOT EXISTS bookstore DEFAULT CHARSET utf8mb4;
USE bookstore;

CREATE TABLE `user` (
  `id`        INT AUTO_INCREMENT PRIMARY KEY,
  `username`  VARCHAR(32)  NOT NULL UNIQUE,
  `password`  VARCHAR(64)  NOT NULL,
  `real_name` VARCHAR(32),
  `gender`    VARCHAR(4),
  `phone`     VARCHAR(20),
  `email`     VARCHAR(64),
  `address`   VARCHAR(128),
  `reg_time`  DATETIME
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

建表语句属于背景：SQL 与 JDBC 不在本次范围。知道字段、主键和 UNIQUE 约束的作用就够了。username 加 UNIQUE，是查重的最后一道防线：两个请求同时通过了“查重”，数据库也会拒绝第二条。库名用 bookstore，下面 db.properties 里的 jdbc.url 要和它一致；换名字的话两处一起改。

### 8.3 工程结构

```
user-demo
├── src/main/java/com/example/web
│   ├── entity/User.java          实体
│   ├── dao/UserDao.java          数据库访问
│   ├── util/DBUtil.java          连接工具
│   ├── filter/EncodingFilter.java 编码过滤器
│   └── servlet/RegisterServlet.java
│               LoginServlet.java
│               LogoutServlet.java
│               UserCenterServlet.java
│               UpdateUserServlet.java
├── src/main/resources/db.properties
└── src/main/webapp
    ├── WEB-INF/web.xml
    ├── login.jsp
    ├── register.jsp
    ├── registerSuccess.jsp
    ├── userCenter.jsp
    └── error.jsp
```

目录结构只用来看清“实体、DAO、Servlet、页面”怎么分层。依赖三个：`jakarta.servlet-api`（provided）、`jakarta.servlet.jsp-api`（provided）、`mysql-connector-j`。打包方式 war。

### 8.4 实体类

```java
package com.example.web.entity;

import java.util.Date;

public class User {
    private Integer id;
    private String username;
    private String password;
    private String realName;
    private String gender;
    private String phone;
    private String email;
    private String address;
    private Date regTime;

    public Integer getId() { return id; }
    public void setId(Integer id) { this.id = id; }
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }
    public String getRealName() { return realName; }
    public void setRealName(String realName) { this.realName = realName; }
    public String getGender() { return gender; }
    public void setGender(String gender) { this.gender = gender; }
    public String getPhone() { return phone; }
    public void setPhone(String phone) { this.phone = phone; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getAddress() { return address; }
    public void setAddress(String address) { this.address = address; }
    public Date getRegTime() { return regTime; }
    public void setRegTime(Date regTime) { this.regTime = regTime; }
}
```

实体只做数据载体，不写业务。字段用驼峰，和表里的下划线列名在 DAO 里对应：数据库的 real_name 对应 realName，reg_time 对应 regTime。

类型也有讲究：id 用 Integer 不用 int，因为新建对象时还没有 id，null 表示“未保存”；时间用 java.util.Date，从 ResultSet 取出来是 Timestamp，它是 Date 的子类，可以直接赋；金额用 BigDecimal，不要用 double。每个字段配 getter/setter，无参构造留着，Servlet 和 useBean 都要用。

### 8.5 数据库工具类

JDBC 不在本次范围。这段工具类看懂即可；写 DAO 时把方法名、SQL 思路和参数写清楚。不想写 JDBC，可以把 DAO 换成 9.6 里的 Map 版本，方法签名不变，其余代码照样用。

```java
package com.example.web.util;

import java.io.InputStream;
import java.sql.*;
import java.util.Properties;

public class DBUtil {
    private static String url;
    private static String user;
    private static String password;

    static {
        try (InputStream in = DBUtil.class.getClassLoader().getResourceAsStream("db.properties")) {
            Properties p = new Properties();
            p.load(in);
            Class.forName(p.getProperty("jdbc.driver"));
            url = p.getProperty("jdbc.url");
            user = p.getProperty("jdbc.username");
            password = p.getProperty("jdbc.password");
        } catch (Exception e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(url, user, password);
    }

    public static void close(ResultSet rs, Statement st, Connection conn) {
        try { if (rs != null) rs.close(); } catch (SQLException ignored) { }
        try { if (st != null) st.close(); } catch (SQLException ignored) { }
        try { if (conn != null) conn.close(); } catch (SQLException ignored) { }
    }

    public static void close(Statement st, Connection conn) {
        close(null, st, conn);
    }
}
```

`db.properties`：

```properties
jdbc.driver=com.mysql.cj.jdbc.Driver
jdbc.url=jdbc:mysql://localhost:3306/bookstore?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
jdbc.username=root
jdbc.password=你的密码
```

静态代码块只执行一次，驱动只注册一次。连接用完必须关，否则连接池很快耗尽。

关闭顺序是后开的先关：ResultSet → Statement → Connection。DAO 里用的是 try-with-resources，把 Connection、PreparedStatement、ResultSet 写在 try 的括号里，方法结束自动关，不用手写 finally，也不会因为异常漏关。captured 的异常用 e.printStackTrace() 打日志，正式项目应该用日志框架。

### 8.6 DAO

DAO 干四件事：拼 SQL、设参数、执行、把结果集转成对象，最后关资源。

SQL 里用 ? 占位，不要拼字符串。拼字符串时用户输入 `' or '1'='1` 会改变 SQL 语义，就是 SQL 注入；PreparedStatement 把参数当值传，驱动负责转义。设参数从 1 开始，`ps.setString(1, username)` 对应第一个问号。

查询用 executeQuery，返回 ResultSet，游标在第一条之前，要 `rs.next()` 才到第一条；有数据返回 true，没数据返回 false。增删改用 executeUpdate，返回影响行数。把 ResultSet 转对象的代码抽成私有方法 toUser，几个查询方法共用，不用重复写字段映射。下面是最完整的写法；写的时候能写出方法签名和 SQL 就行。

```java
package com.example.web.dao;

import com.example.web.entity.User;
import com.example.web.util.DBUtil;
import java.sql.*;

public class UserDao {

    public User findByUsername(String username) {
        String sql = "SELECT * FROM `user` WHERE username = ?";
        try (Connection conn = DBUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, username);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? toUser(rs) : null;
            }
        } catch (SQLException e) {
            e.printStackTrace();
            return null;
        }
    }

    public User findById(int id) {
        String sql = "SELECT * FROM `user` WHERE id = ?";
        try (Connection conn = DBUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setInt(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? toUser(rs) : null;
            }
        } catch (SQLException e) {
            e.printStackTrace();
            return null;
        }
    }

    public int insert(User u) {
        String sql = "INSERT INTO `user`(username, password, real_name, gender, phone, email, address, reg_time) "
                   + "VALUES(?, ?, ?, ?, ?, ?, ?, ?)";
        try (Connection conn = DBUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
            ps.setString(1, u.getUsername());
            ps.setString(2, u.getPassword());
            ps.setString(3, u.getRealName());
            ps.setString(4, u.getGender());
            ps.setString(5, u.getPhone());
            ps.setString(6, u.getEmail());
            ps.setString(7, u.getAddress());
            ps.setTimestamp(8, new Timestamp(u.getRegTime() == null
                    ? System.currentTimeMillis() : u.getRegTime().getTime()));
            ps.executeUpdate();
            try (ResultSet rs = ps.getGeneratedKeys()) {
                return rs.next() ? rs.getInt(1) : 0;
            }
        } catch (SQLException e) {
            e.printStackTrace();
            return 0;
        }
    }

    public int update(User u) {
        String sql = "UPDATE `user` SET real_name=?, gender=?, phone=?, email=?, address=? WHERE id=?";
        try (Connection conn = DBUtil.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            ps.setString(1, u.getRealName());
            ps.setString(2, u.getGender());
            ps.setString(3, u.getPhone());
            ps.setString(4, u.getEmail());
            ps.setString(5, u.getAddress());
            ps.setInt(6, u.getId());
            return ps.executeUpdate();
        } catch (SQLException e) {
            e.printStackTrace();
            return 0;
        }
    }

    private User toUser(ResultSet rs) throws SQLException {
        User u = new User();
        u.setId(rs.getInt("id"));
        u.setUsername(rs.getString("username"));
        u.setPassword(rs.getString("password"));
        u.setRealName(rs.getString("real_name"));
        u.setGender(rs.getString("gender"));
        u.setPhone(rs.getString("phone"));
        u.setEmail(rs.getString("email"));
        u.setAddress(rs.getString("address"));
        u.setRegTime(rs.getTimestamp("reg_time"));
        return u;
    }
}
```

为什么用 PreparedStatement 而不是拼字符串：参数用 `?` 占位，驱动负责转义，用户输入 `' or '1'='1` 不会变成 SQL 片段；预编译还能重复执行，效率更高。

### 8.7 注册 Servlet

```java
@WebServlet("/register")
public class RegisterServlet extends HttpServlet {

    private final UserDao userDao = new UserDao();

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String username = trim(request.getParameter("username"));
        String password = trim(request.getParameter("password"));
        String confirm  = trim(request.getParameter("confirm"));
        String realName = trim(request.getParameter("realName"));

        if (username.isEmpty() || password.isEmpty()) {
            forwardError(request, response, "登录名和密码不能为空");
            return;
        }
        if (username.length() < 3 || username.length() > 16) {
            forwardError(request, response, "登录名长度要在3到16个字符之间");
            return;
        }
        if (password.length() < 6) {
            forwardError(request, response, "密码不能少于6位");
            return;
        }
        if (!password.equals(confirm)) {
            forwardError(request, response, "两次输入的密码不一致");
            return;
        }
        if (userDao.findByUsername(username) != null) {
            forwardError(request, response, "登录名 " + username + " 已经被注册");
            return;
        }

        User user = new User();
        user.setUsername(username);
        user.setPassword(password);
        user.setRealName(realName.isEmpty() ? username : realName);
        user.setGender(trim(request.getParameter("gender")));
        user.setPhone(trim(request.getParameter("phone")));
        user.setEmail(trim(request.getParameter("email")));
        user.setAddress(trim(request.getParameter("address")));
        user.setRegTime(new Date());

        int id = userDao.insert(user);
        if (id > 0) {
            user.setId(id);
            request.setAttribute("user", user);
            request.getRequestDispatcher("/registerSuccess.jsp").forward(request, response);
        } else {
            forwardError(request, response, "注册失败，请稍后再试");
        }
    }

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.sendRedirect(request.getContextPath() + "/register.jsp");
    }

    private void forwardError(HttpServletRequest request, HttpServletResponse response, String msg)
            throws ServletException, IOException {
        request.setAttribute("message", msg);
        request.getRequestDispatcher("/error.jsp").forward(request, response);
    }

    private String trim(String s) { return s == null ? "" : s.trim(); }
}
```

四个细节：

1. 服务端必须重新校验。前端 JS 校验可以被绕过，服务端不校验等于没校验。
2. 先 trim 再判空，防止一串空格通过。
3. 查重要在 insert 之前，靠 findByUsername 返回 null 判断，数据库 UNIQUE 是兜底。
4. 注册成功用 forward，把 user 放进 request，成功页才能显示“欢迎 xxx”；用重定向传不过去。表单没提交的字段，getParameter 返回 null，trim 之后变成空串。

### 8.8 登录 Servlet

```java
@WebServlet("/login")
public class LoginServlet extends HttpServlet {

    public static final String SESSION_USER = "user";
    public static final String COOKIE_USERNAME = "rememberUser";

    private final UserDao userDao = new UserDao();

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String username = request.getParameter("username");
        String password = request.getParameter("password");
        username = username == null ? "" : username.trim();

        if (username.isEmpty() || password == null || password.isEmpty()) {
            request.setAttribute("username", username);
            request.setAttribute("message", "请填写登录名和密码");
            request.getRequestDispatcher("/login.jsp").forward(request, response);
            return;
        }

        User user = userDao.findByUsername(username);
        if (user == null || !user.getPassword().equals(password)) {
            request.setAttribute("username", username);
            request.setAttribute("message", "登录名或密码不正确");
            request.getRequestDispatcher("/login.jsp").forward(request, response);
            return;
        }

        // 登录成功后换一个新会话，防止会话固定攻击
        HttpSession old = request.getSession(false);
        if (old != null) {
            old.invalidate();
        }
        HttpSession session = request.getSession(true);
        session.setAttribute(SESSION_USER, user);
        session.setMaxInactiveInterval(30 * 60);

        // 记住用户名
        if ("on".equals(request.getParameter("remember"))) {
            Cookie c = new Cookie(COOKIE_USERNAME, URLEncoder.encode(username, "utf-8"));
            c.setMaxAge(7 * 24 * 60 * 60);
            c.setPath(request.getContextPath());
            response.addCookie(c);
        } else {
            Cookie c = new Cookie(COOKIE_USERNAME, "");
            c.setMaxAge(0);
            c.setPath(request.getContextPath());
            response.addCookie(c);
        }

        response.sendRedirect(request.getContextPath() + "/userCenter");
    }

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.sendRedirect(request.getContextPath() + "/login.jsp");
    }

    private void forwardError(HttpServletRequest request, HttpServletResponse response, String msg)
            throws ServletException, IOException {
        request.setAttribute("message", msg);
        request.getRequestDispatcher("/error.jsp").forward(request, response);
    }
}
```

- 失败提示“登录名或密码不正确”，不区分用户不存在和密码错误，避免试探账号。
- 失败转发回 login.jsp，同时放 username 和 message，页面能回填用户名并显示错误。
- 成功必须重定向，不能转发：要跳受保护页面、要地址栏变化、刷新不重复提交；数据在 session 里，重定向也丢不了。
- 防会话固定：先 invalidate 旧会话再新建，否则攻击者能拿同一个 JSESSIONID 冒充。
- Cookie 只存用户名，不存密码；中文要编码，路径设成 contextPath。

### 8.9 注销 Servlet

```java
@WebServlet("/logout")
public class LogoutServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        HttpSession session = request.getSession(false);
        if (session != null) {
            session.invalidate();
        }
        response.sendRedirect(request.getContextPath() + "/login.jsp?logout=1");
    }
}
```

注销的核心是 invalidate，把服务器端会话作废。只删某个属性不够，旧 JSESSIONID 还能用。注销后必须重定向，不能转发到个人中心。

### 8.10 个人中心：登录拦截

```java
@WebServlet("/userCenter")
public class UserCenterServlet extends HttpServlet {
    private final UserDao userDao = new UserDao();

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        HttpSession session = request.getSession(false);
        User user = session == null ? null : (User) session.getAttribute(LoginServlet.SESSION_USER);

        if (user == null) {
            response.sendRedirect(request.getContextPath() + "/login.jsp?timeout=1");
            return;
        }

        User fresh = userDao.findById(user.getId());
        if (fresh != null) {
            session.setAttribute(LoginServlet.SESSION_USER, fresh);
        }

        request.setAttribute("user", fresh == null ? user : fresh);
        request.getRequestDispatcher("/userCenter.jsp").forward(request, response);
    }
}
```

`getSession(false)` 是关键：没登录返回 null，直接跳登录页；用 `getSession()` 会给每个访客建空会话，白占内存。

从 session 拿到 user 后还要再查一次数据库，是因为 session 里的对象可能是登录时的旧数据，用户在其他地方改了资料，这里要显示最新的；查不到就退回 session 里的对象，保证页面不空。这也是“session 只存身份，数据以库为准”的常见做法。

### 8.11 修改资料

```java
@WebServlet("/updateUser")
public class UpdateUserServlet extends HttpServlet {
    private final UserDao userDao = new UserDao();

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        HttpSession session = request.getSession(false);
        User loginUser = session == null ? null : (User) session.getAttribute(LoginServlet.SESSION_USER);
        if (loginUser == null) {
            response.sendRedirect(request.getContextPath() + "/login.jsp?timeout=1");
            return;
        }

        String realName = request.getParameter("realName");
        String email = request.getParameter("email");
        if (realName == null || realName.trim().isEmpty()) {
            request.setAttribute("message", "真实姓名不能为空");
            request.getRequestDispatcher("/error.jsp").forward(request, response);
            return;
        }

        User user = new User();
        user.setId(loginUser.getId());
        user.setRealName(realName.trim());
        user.setGender(request.getParameter("gender"));
        user.setPhone(request.getParameter("phone"));
        user.setEmail(email);
        user.setAddress(request.getParameter("address"));

        if (userDao.update(user) > 0) {
            session.setAttribute(LoginServlet.SESSION_USER, userDao.findById(user.getId()));
            response.sendRedirect(request.getContextPath() + "/userCenter?updated=1");
        } else {
            request.setAttribute("message", "资料修改失败，请稍后再试");
            request.getRequestDispatcher("/error.jsp").forward(request, response);
        }
    }
}
```

改完要把 session 里的 user 换掉，否则页面显示的还是旧资料。成功用重定向，刷新不重复提交；失败用转发，把提示带回错误页。

### 8.12 页面

注册页只要三个输入框和一个提交按钮：

```jsp
<%-- register.jsp --%>
<%@ page contentType="text/html;charset=UTF-8" pageEncoding="UTF-8" %>
<form action="<%=request.getContextPath()%>/register" method="post">
    登录名：<input type="text" name="username">
    密码：<input type="password" name="password">
    确认密码：<input type="password" name="confirm">
    真实姓名：<input type="text" name="realName">
    邮箱：<input type="text" name="email">
    <input type="submit" value="注册">
</form>
```

登录页多一步：从 Cookie 里取上次记住的用户名，回填到输入框。

```jsp
<%-- login.jsp --%>
<%@ page contentType="text/html;charset=UTF-8" pageEncoding="UTF-8" %>
<%@ page import="java.net.URLDecoder" %>
<%
    String rememberName = "";
    Cookie[] cookies = request.getCookies();
    if (cookies != null) {
        for (Cookie c : cookies) {
            if ("rememberUser".equals(c.getName()) && c.getValue() != null && !c.getValue().isEmpty()) {
                rememberName = URLDecoder.decode(c.getValue(), "utf-8");
            }
        }
    }
    String username = (String) request.getAttribute("username");
    if (username == null) {
        username = rememberName;
    }
%>
<% String message = (String) request.getAttribute("message"); %>
<% if (message != null) { %>
<p style="color:red"><%= message %></p>
<% } %>
<form action="<%=request.getContextPath()%>/login" method="post">
    登录名：<input type="text" name="username" value="<%=username%>">
    密码：<input type="password" name="password">
    <input type="checkbox" name="remember" <%=rememberName.isEmpty() ? "" : "checked"%>>记住用户名
    <input type="submit" value="登录">
</form>
```

`request.getCookies()` 可能返回 null（浏览器一条 Cookie 都没有），必须先判空再遍历，这是最常见的空指针来源。

成功页和错误页只负责显示：

```jsp
<%-- registerSuccess.jsp --%>
<%@ page contentType="text/html;charset=UTF-8" pageEncoding="UTF-8" %>
<%@ page import="com.example.web.entity.User" %>
<%
    User user = (User) request.getAttribute("user");
%>
<h3>注册成功</h3>
<p>用户名：<%= user.getUsername() %></p>
<p>邮箱：<%= user.getEmail() %></p>
<a href="login.jsp">去登录</a>
```

```jsp
<%-- error.jsp --%>
<%@ page contentType="text/html;charset=UTF-8" pageEncoding="UTF-8" %>
<%
    String message = (String) request.getAttribute("message");
    if (message == null) message = "操作出现错误";
%>
<p style="color:red"><%= message %></p>
<a href="javascript:history.back()">返回</a>
```

个人中心显示当前登录用户，并给出修改和注销的入口：

```jsp
<%-- userCenter.jsp --%>
<%@ page contentType="text/html;charset=UTF-8" pageEncoding="UTF-8" %>
<%@ page import="com.example.web.entity.User" %>
<%
    User user = (User) request.getAttribute("user");
%>
<h3>个人中心</h3>
<p>登录名：<%= user.getUsername() %></p>
<p>真实姓名：<%= user.getRealName() %></p>
<p>邮箱：<%= user.getEmail() %></p>
<a href="<%=request.getContextPath()%>/logout">退出登录</a>
```

### 8.13 六步写法

换业务时也按这六步写：

1. 建表：主键自增，登录名加 UNIQUE，时间用 DATETIME。
2. 实体：字段与表对应，私有属性、无参构造、getter/setter。
3. DAO：一个方法一条 SQL，全部 PreparedStatement，写 `toXxx(ResultSet)` 封装。
4. Servlet：取参数、校验、调 DAO、成功放数据并转发或重定向、失败带提示回原页。
5. JSP：表单 action 指向 url-pattern，name 与 getParameter 一致，显示用 request/session 的数据。
6. 配置：`@WebServlet` 或 web.xml 二选一；编码过滤器挂 `/*`；web.xml 里可以设 session-timeout（单位分钟）。

### 8.14 换成别的模块怎么改

图书管理：表 `book(id, name, author, price, stock)`；实体 Book；BookDao 写 findAll、findById、insert、update、delete；Servlet 分 `/book/list`、`/book/add`、`/book/delete`；列表页用 `request.setAttribute("books", list)` 加 forward。

留言板：表 `message(id, user_id, content, create_time)`；登录后才能发，Servlet 里 `getSession(false)` 判空；列表按时间倒序。

成绩管理：表 `score(id, student_no, course, score)`；录入用 POST，查询用 GET，删除要二次确认。

换的只是表名、字段和 SQL，六步框架不动。

### 8.15 写完自查

- 有没有实体类，字段是否与表对应；
- DAO 是否用 PreparedStatement，是否关资源；
- Servlet 是否校验参数、处理失败分支；
- 成功和失败分别用转发还是重定向，理由对不对；
- session 的 key 是否统一，取出来是否强转；
- JSP 表单的 action、name 是否与 Servlet 对应；
- 有没有配 url-pattern，编码过滤器是否挂上。

---

## 第 9 章 题库【题库｜工具】

题目来自两份作业和 2023 年真题。先自己做，再对答案；做错的回到对应章节看那一节。

### 9.1 作业一（10 道选择）

**1.** 下列关于 B/S 架构的描述正确的是（ ）。
A. 使用应用程序之前必须安装专门的客户端软件
B. 主要通过浏览器与服务器进行交互
C. 只能运行在 Windows 操作系统上
D. 动态超文本标记语言不需要服务器参与

答案 B。B/S 的客户端就是浏览器，不用装专用软件，与操作系统无关，动态页面仍要服务器处理。

**2.** 页面 index.html 里有两个 img，分别指向 /image01.jpg 和 /image02.jpg。浏览器请求该页面时，会向服务器发出（ ）次请求。
A. 1　B. 2　C. 3　D. 4

答案 C。HTML 一次，两张图各一次，共 3 次。

**3.** HTTP 协议默认使用的端口号是（ ）。
A. 21　B. 80　C. 443　D. 8080

答案 B。80 是 HTTP，443 是 HTTPS，21 是 FTP，8080 是 Tomcat。

**4.** 关于 HTTP 请求消息，下列说法正确的是（ ）。
A. 请求消息的第一行是实体内容
B. 请求行位于 HTTP 请求消息的第一行
C. 请求消息一定没有消息头
D. 请求行只包含请求方式

答案 B。请求行在第一行，包含方式、资源、版本三部分。

**5.** 服务器找不到客户端请求的资源时，通常返回（ ）。
A. 200　B. 301　C. 404　D. 500

答案 C。200 成功，301 重定向，404 资源不存在，500 服务器错误。

**6.** 下面选项中，（ ）头字段可以实现防盗链。
A. Location　B. Refresh　C. Referer　D. If-Modified-Since

答案 C。Referer 记录来源页面，服务器据此判断是不是本站链接。

**7.** 下列关于 POST 请求的说法中，正确的是（ ）。
A. form 表单的 method 属性设置为 "POST"
B. form 表单的 method 属性没有设置，采用 POST 方式为默认值
C. 在 a 标签中的超链接
D. 在浏览器的地址栏中发出的请求

答案 A。表单 method 默认 GET；超链接和地址栏都是 GET。

**8.** 关于 GET 与 POST，说法错误的是（ ）。
A. GET 方式传输数据大小有限制
B. POST 方式可以传输大数据
C. GET 方式会将请求信息在地址栏上显示，POST 不会
D. HTTP 协议请求方式只有 GET 和 POST

答案 D。还有 PUT、DELETE、HEAD、OPTIONS 等。

**9.** 用户直接在浏览器地址栏输入 URL 并访问资源时，通常采用的请求方式是（ ）。
A. POST　B. GET　C. PUT　D. DELETE

答案 B。地址栏回车、超链接、默认表单都是 GET。

**10.** 关于动态 Web 资源的描述，正确的是（ ）。
A. 浏览器可以直接执行 Servlet
B. 浏览器可以直接解析 JSP 源代码
C. 动态资源通常需要服务器处理后再发送给浏览器
D. 动态资源和静态资源没有区别

答案 C。浏览器只认 HTML、CSS、JS，Servlet 和 JSP 都由服务器执行或翻译。

### 9.2 作业二（10 道选择）

**1.** 本地开发和测试时，localhost 通常表示（ ）。
A. 远程数据库服务器　B. 本地主机　C. Internet 上任意一台计算机　D. Maven 中央仓库

答案 B。localhost 是本机回环地址，等于 127.0.0.1。

**2.** 关于 Tomcat 的安装，正确的是（ ）。
A. 只能通过修改 Java 源代码完成安装
B. 压缩包形式的 Tomcat 可以通过解压完成安装
C. 必须安装到 C 盘
D. 安装 Tomcat 后不需要 JDK

答案 B。解压即用，路径随意，运行需要 JDK。

**3.** Tomcat 的主要作用是（ ）。
A. 管理 Java 项目依赖　B. 保存应用数据　C. 运行 Web 应用　D. 编写 Java 代码

答案 C。依赖管理是 Maven，存数据是 MySQL，写代码是 IDEA。

**4.** 关于 Tomcat 服务器，描述正确的是（ ）。
A. Tomcat 是一个开源的免费的 web 服务器，它支持 JavaEE 所有规范
B. Tomcat 安装后默认端口 80
C. Tomcat 启动时需要配置 JAVA_HOME 环境变量
D. Tomcat 启动时必须配置 CATALINA_HOME 环境变量

答案 C。Tomcat 只实现 Web 相关规范，不是全部；默认 8080；CATALINA_HOME 不是必须手工配。

**5.** 修改 Tomcat 端口号的文件是（ ）。
A. conf.xml　B. context.xml　C. server.xml　D. service.xml

答案 C。conf/server.xml 里 Connector 的 port。

**6.** 在 Tomcat 上发布 Web 应用，默认放在（ ）。
A. webapps　B. conf　C. bin　D. work

答案 A。conf 放配置，bin 放脚本，work 放 JSP 编译产物。

**7.** Tomcat 的 work 目录主要存放（ ）。
A. 数据库文件　B. 配置文件　C. JSP 编译生成的 Servlet 源文件和字节码　D. 用户上传的文件

答案 C。

**8.** 启动 Tomcat 后，访问默认 8080 端口的地址是（ ）。
A. http://localhost:8080　B. http://localhost:80　C. https://localhost:8080　D. http://127.0.0.1:443

答案 A。协议、主机、端口都要对。

**9.** 在 IDEA 中配置 Tomcat 并发布 Web 项目，正确的是（ ）。
A. IDEA 始终直接把源码目录作为部署项目
B. Artifact 是 MySQL 的一种数据类型
C. 只要创建 Java 项目，就不需要 Web 模块和部署配置
D. IDEA 可以通过配置 Artifact，把项目部署到 Tomcat 的运行目录

答案 D。

**10.** 在 IDEA 中，Artifact 可以理解为（ ）。
A. 数据库表　B. 源代码目录　C. 构建、打包后可用于部署的成品　D. Tomcat 的配置文件

答案 C。

### 9.3 2023 真题：选择题

第 1、2 题考 XML。XML 不在本次范围，这两题可以跳过。记住四条就能做：声明必须在第一行，写成 `<?xml version="1.0" encoding="UTF-8"?>`；只能有一个根元素；属性值必须加引号；注释写成 `<!-- ... -->`，不能写在声明前面。

**1.** 下列对于“圆周”元素及其属性的定义正确的是（ ）。
A. `<圆周 半径=5 周长=10></圆周>`
B. `<圆周 半径=5 周长=10><圆周>`
C. `<圆周 半径="5" 周长="10"><圆周>`
D. `<圆周 半径="5" 周长="10"></圆周>`

答案 D。属性值必须加引号，元素必须有结束标签。

**2.** XML 已按 GBK 保存，浏览器打开无乱码，XML 声明格式正确的是（ ）。
A. `<?xml version="1.0" encoding="GBK"?>`
B. `<? xml version="1.0" encoding="GBK" ?>`
C. `<!xml version="1.0" encoding="GBK" !>`
D. `<!--xml version="1.0" encoding="GBK" --!>`

答案 A。声明以 `<?xml` 开头、`?>` 结尾，中间不能有空格。

**3.** 用于唯一标识 Internet 上每个 Web 资源的是（ ）。
A. URI　B. UML　C. URL　D. Location

答案 C。

**4.** 在 JSP 页面中，`<%-- 注释 --%>` 与 `<!-- 注释 -->` 的区别是（ ）。
A. 前者在浏览器源代码中可见
B. 后者在浏览器源代码中可见
C. 两者都不可见
D. 两者都可见

答案 B。JSP 注释翻译时被丢掉，浏览器看不到；HTML 注释会原样发给浏览器。

**5.** 映射关系：/abc/* 到 Servlet1，/* 到 Servlet2，/abc 到 Servlet3，*.do 到 Servlet4。请求 /abc 时执行（ ）。
A. Servlet1　B. Servlet2　C. Servlet3　D. Servlet4

答案 C。精确匹配优先于通配。

**6.** 服务器关闭时调用、用来释放资源的方法是（ ）。
A. service()　B. close()　C. doPost()　D. destroy()

答案 D。

**7.** 在 Servlet 中获取当前会话、没有就返回 null 的写法是（ ）。
A. request.getSession()　B. request.getSession(false)　C. request.getSession(true)　D. getSession()

答案 B。getSession() 和 getSession(true) 都会新建会话，只有 false 在没会话时返回 null。

**8.** 哪种请求方式的参数可以用 getQueryString() 获取（ ）。
A. post　B. delete　C. put　D. get

答案 D。getQueryString 取的是请求行 URL 里 `?` 后面的查询串，和请求方式无关；POST 请求体里的参数取不到。这道题问的是“哪种方式能把参数放在查询串里”，按选项选 GET。

**9.** 服务器向客户端发送 Cookie 的本质是（ ）。
A. 在响应头增加 Set-Cookie
B. 在响应头增加 Cookie
C. 在请求头增加 Cookie
D. 在请求头增加 Set-Cookie

答案 A。

### 9.4 2023 真题：简答

**1. Web 应用的目录结构，并举例 2 种应用发布方式。**

标准目录：应用根目录放 JSP、HTML、CSS、图片，这些浏览器能直接访问；`WEB-INF` 放 web.xml、classes、lib，对外封闭，只能由服务器读；`META-INF` 放元信息。

发布方式：把应用目录复制到 `webapps`；把 war 包放进 `webapps` 自动解压；IDEA 里配 Artifact 和 Deployment；在 `conf/server.xml` 或 `conf/Catalina/localhost` 下配 Context 指向外部目录。答前两种即可。

**2. Servlet 生命周期各阶段及主要任务。**

| 阶段 | 方法 | 任务 | 次数 |
| --- | --- | --- | --- |
| 实例化 | 构造方法 | 容器反射创建对象 | 1 |
| 初始化 | init(ServletConfig) | 读初始化参数、建连接 | 1 |
| 服务 | service(req, resp) | 按请求方式分派 doGet/doPost | 每次请求 |
| 销毁 | destroy() | 释放资源 | 1 |

init 在第一次请求时调用，配 loadOnStartup 会提前到启动时；service 跑在每个请求各自的线程里，所以 Servlet 不是线程安全的。

**3. JavaBean 与普通 Java 类的区别。**

JavaBean 要带包名；成员变量配 getXxx/setXxx，boolean 可以用 isXxx；这些方法必须是 public；有构造方法就要有无参构造。普通类没有这些约束。区别的实质是“能被容器按属性名反射调用”。

### 9.5 2023 真题：程序分析

**1. 访问 IncludingServlet 会发生什么。**

```java
public class IncludingServlet extends HttpServlet {
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=utf-8");
        PrintWriter out = response.getWriter();
        RequestDispatcher dispatcher = request.getRequestDispatcher("/IncludedServlet?name=Sally");
        out.println("Before including" + "<br/>");
        dispatcher.include(request, response);
        out.println("After including" + "<br/>");
    }
}

public class IncludedServlet extends HttpServlet {
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        PrintWriter out = response.getWriter();
        out.println("你好！" + "<br/>");
        out.println("URI:" + request.getRequestURI() + "<br/>");
        out.println("QueryString:" + request.getQueryString() + "<br/>");
        out.println("parameter name:" + request.getParameter("name") + "<br/>");
    }
}
```

输出：

```
Before including
你好！
URI:/example/IncludingServlet
QueryString:null
parameter name:Sally
After including
```

分析：include 是服务器内部包含，两个 Servlet 共用一个 request 和 response，输出按调用顺序写进同一个响应流。getRequestURI 拿到的仍是原始请求的 URI；原始请求没有查询串，getQueryString 返回 null；`?name=Sally` 是包含时加的，放在 include 的 query_string 属性里，同时参数合并进 request，所以 getParameter 能取到 Sally。

**2. 利用 session 获取登录信息。**

登录页提交后，Servlet 校验，把用户存进 session，其他页面取出来。

```java
String name = request.getParameter("username");
String pwd = request.getParameter("password");
User user = userDao.findByUsername(name);
if (user != null && user.getPassword().equals(pwd)) {
    request.getSession(true).setAttribute("user", user);  // 登录成功，本来就要建会话
    response.sendRedirect("welcome.jsp");
} else {
    request.setAttribute("msg", "用户名或密码错误");
    request.getRequestDispatcher("login.jsp").forward(request, response);
}
```

```jsp
<%
    User user = (User) session.getAttribute("user");
    if (user == null) {
        response.sendRedirect("login.jsp");
        return;
    }
%>
欢迎，<%= user.getUsername() %>
```

session 跨请求有效；判断登录用 `getSession(false)`；注销调 invalidate；成功用重定向，失败用转发带提示。

**3. JSP 代码输出。**

```jsp
<% int x = 6, y = 15; %>
<%! private int crement1(int a) { return a + 1; } %>
<% x = 10; %>
x=<%= x %>, y=<%= crement1(x) %>
```

输出 `x=10, y=11`。程序片按顺序执行，x 先 6 后改 10；y 没被输出；crement1 是声明里的成员方法，传 10 返回 11。

### 9.6 2023 真题：程序设计

**1. 订单 XML 文档，含订单编号、日期、金额、商品列表，至少两件，要有属性和注释。**（XML 题，不在本次范围，按 9.3 开头那四条记。）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- 订单信息 -->
<order orderNo="O20231215001" date="2023-12-15" amount="2598.00">
    <!-- 商品列表 -->
    <items>
        <item sku="A001" name="Java Web 开发从入门到实战" price="69.80" quantity="2"/>
        <item sku="B002" name="机械键盘" price="399.00" quantity="1"/>
    </items>
</order>
```

声明在第一行；只能有一个根元素；属性值加引号；注释不能写在声明前面。

**2. ShowtimeServlet 统计访问次数。**

```java
@WebServlet("/showtime")
public class ShowtimeServlet extends HttpServlet {
    private static int count = 0;

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        count++;
        response.setContentType("text/html;charset=UTF-8");
        response.getWriter().println("您是第 " + count + " 次访问该网页");
    }
}
```

count 用 static，属于类，所有请求共享，所以能累加。这里只统计次数，不考虑并发；重启服务器计数归零，要长期统计才需要写文件或数据库。

**3. 用户注册（JSP Model 2）。** 这一题只保留三个字段，和第 8 章的完整用户模块不是同一套，按题目要求取舍。

实体：

```java
package bean;

public class User {
    private String name;
    private String password;
    private String email;

    public User() { }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

DAO 用 Map 模拟数据库，换真实库时把方法体换成 JDBC：

```java
package dao;

import bean.User;
import java.util.HashMap;
import java.util.Map;

public class UserDao {
    private static final Map<String, User> DB = new HashMap<>();

    public User findByName(String name) { return DB.get(name); }

    public boolean add(User user) {
        if (DB.containsKey(user.getName())) {
            return false;
        }
        DB.put(user.getName(), user);
        return true;
    }
}
```

控制器：

```java
@WebServlet("/register")
public class RegisterServlet extends HttpServlet {
    private final UserDao userDao = new UserDao();

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        request.setCharacterEncoding("UTF-8");
        String name = request.getParameter("name");
        String password = request.getParameter("password");
        String email = request.getParameter("email");

        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();

        if (name == null || name.trim().isEmpty()
                || password == null || password.trim().isEmpty()) {
            out.println("<p>用户名和密码不能为空</p>");
            out.println("<a href=\"register.jsp\">返回注册</a>");
            return;
        }

        if (userDao.findByName(name) != null) {
            out.println("<p>用户 " + name + " 已注册</p>");
            out.println("<a href=\"register.jsp\">返回注册</a>");
            return;
        }

        User user = new User();
        user.setName(name);
        user.setPassword(password);
        user.setEmail(email);

        if (userDao.add(user)) {
            request.setAttribute("user", user);
            request.getRequestDispatcher("success.jsp").forward(request, response);
        } else {
            out.println("<p>注册失败，请重试</p>");
        }
    }
}
```

页面：

```jsp
<%-- register.jsp --%>
<form action="register" method="post">
    用户名：<input type="text" name="name"><br>
    密码：<input type="password" name="password"><br>
    邮箱：<input type="text" name="email"><br>
    <input type="submit" value="注册">
</form>
```

```jsp
<%-- success.jsp --%>
<%@ page import="bean.User" %>
<%
    User user = (User) request.getAttribute("user");
%>
<h3>注册成功</h3>
<p>用户名：<%= user.getName() %></p>
<a href="register.jsp">继续注册</a>
```

表单 action 对应 `@WebServlet("/register")`；服务端重新校验；查重在写库之前；已注册给回注册页的链接；未注册写入后转发到成功页。

---

## 第 10 章 简答背诵【简答｜工具】

简答 5 题 30 分，平均 6 分一题。下面 19 道是按老师给的出题范围筛过的，不是按出现频率排的：Filter 和 Ajax 只出选择题，JDBC 不在范围，所以都不放在这里。每条按 3 到 5 个要点写，先给结论再补一句解释。

**1. B/S 与 C/S 的区别。**（0.1，作业一）
B/S 用浏览器当客户端，不用装软件，升级只改服务器；C/S 要装客户端，界面和运算能力强，但升级要逐台更新。B/S 受浏览器能力限制。

**2. GET 与 POST 的区别。**（第 1 章，作业一）
参数位置在 URL 还是请求体，数据量约 1KB 还是基本无限制，安全性是明文还是相对隐蔽，能不能被缓存，触发方式是地址栏、超链接、默认表单还是 method="post"。

**3. HTTP 请求消息和响应消息的组成。**（第 1 章，作业二）
请求分请求行、消息头、空行、请求体；响应分状态行、消息头、空行、响应体。请求行写方式、资源、版本，状态行写版本、状态码、描述。

**4. 常见状态码。**（第 1 章，作业二）
200 成功，301 永久重定向，302 临时重定向，404 资源不存在，500 服务器内部错误。1xx 信息、2xx 成功、3xx 重定向、4xx 客户端错、5xx 服务器错。

**5. Tomcat 目录的作用。**（第 1 章，作业二）
bin 放脚本，conf 放配置（server.xml 改端口），lib 放 jar，webapps 放应用，work 放 JSP 编译产物，logs 放日志。

**6. Servlet 的两种部署方式。**（第 5 章，划重点）
web.xml 里写 servlet 和 servlet-mapping，两处 servlet-name 要一致；或者用 @WebServlet 注解写在类上。功能等价，web.xml 集中、改配置不用重编译，注解就近、开发快，同一个 Servlet 不能两处都配。

**7. Servlet 的生命周期。**（第 5 章，2023 真题）
第一次请求创建对象并调 init，只一次；每次请求开新线程调 service，由它分派 doGet/doPost；服务器关闭调 destroy，只一次。对象常驻内存，成员变量被多线程共享，所以不是线程安全的。

**8. service、doGet、doPost 的关系。**（第 5 章）
service 是总入口，先判断请求方式，是 GET 就调 doGet，是 POST 就调 doPost。可以只重写 service，也可以只重写 doGet/doPost；只写 doGet 时用 POST 访问会返回 405。

**9. 转发与重定向的区别。**（第 5 章，划重点）
转发一次请求，服务器内部完成，地址栏不变，request 数据保留，只能转本应用；重定向两次请求，浏览器重新访问，地址栏变化，request 数据丢失，可以跳任意地址。带数据走用转发，换地址或跳外部用重定向。

**10. Cookie 与 Session 的区别。**（第 5 章，划重点）
Cookie 存浏览器，是字符串键值对，单个约 4KB，明文可改，生命周期由 MaxAge 决定；Session 存服务器，可放对象，只暴露 JSESSIONID，超时或 invalidate 失效，每个应用独立。

**11. Cookie 的创建、读取、删除。**（第 5 章）
new Cookie 之后 response.addCookie；request.getCookies 得到数组，按 getName 找；删除要同名同路径、setMaxAge(0) 再 addCookie。MaxAge 正数存硬盘，负数存内存，0 删除。

**12. Session 的失效与会话跟踪。**（第 5 章）
调 invalidate、空闲超时、浏览器关闭后不再带原 JSESSIONID，都会让用户重新登录。会话跟踪除了 Cookie 和 Session，还有 URL 重写（response.encodeURL）和隐藏表单域。

**13. JSP 的四种基本元素。**（第 2 章，划重点）
HTML 标记、JSP 注释、Java 脚本元素（声明、程序片、表达式）、JSP 标记（指令、动作、自定义）。

**14. JSP 的运行原理。**（第 2 章）
第一次访问时，Tomcat 把 .jsp 翻译成 .java，编译成 .class，创建对象后执行 _jspService；页面里的 HTML 变成 out.write，Java 代码搬进方法里。之后再访问直接执行 class，所以第一次慢。

**15. 声明与程序片的区别。**（第 2 章，划重点）
声明 <%! %> 翻译成类的成员变量或方法，所有用户共享，服务器关闭才释放；程序片 <% %> 翻译进 _jspService，是局部变量，每个请求的线程各一份。

**16. include 指令与 include 动作。**（第 2 章）
指令在编译期把两个文件合成一个 JSP 再翻译，contentType 必须一致；动作在运行期调用另一个页面，各自编译，contentType 可以不同。指令快，动作用在内容随请求变化的地方。

**17. JavaBean 的规范。**（第 4 章，2023 真题）
类要带包名；成员变量配 getXxx/setXxx（boolean 可用 isXxx）；方法必须是 public；写了构造方法就要补一个无参构造。属性写成 private 是好习惯，但不是硬性要求。

**18. MVC 三角色。**（第 5 章，划重点）
Model 存数据、做业务；View 提交数据、显示数据；Controller 接收请求、决定调用哪个模型、把结果交给哪个视图。Servlet 处理完把实体放进 request，forward 给 JSP，JSP 用 useBean 取。

**19. 中文乱码怎么解决。**（第 3、5 章）
POST 在取参数前 setCharacterEncoding("UTF-8")，或者统一用过滤器；GET 在老版本 Tomcat 的 Connector 上加 URIEncoding，Tomcat 8 以后默认 UTF-8；响应用 setContentType 指定 charset；JSP 文件用 pageEncoding。

---

## 附录 A 术语表

| 术语 | 一句话解释 |
| --- | --- |
| B/S | 浏览器/服务器，客户端是浏览器 |
| URL | 统一资源定位符，协议、主机、端口、路径 |
| HTTP | 浏览器和服务器之间传数据的协议 |
| 请求行 | 请求消息第一行，方式、资源、版本 |
| 状态码 | 响应结果的三位数字，200、404、500 |
| Servlet | 服务器端 Java 程序，处理请求返回响应 |
| 容器 | 运行 Servlet 和 JSP 的软件，这里指 Tomcat |
| 部署 | 把 URL 和 Servlet 类对应起来 |
| 生命周期 | init 一次、service 每次、destroy 一次 |
| 转发 | 服务器内部把请求交给另一个资源，一次请求 |
| 重定向 | 服务器让浏览器重新请求新地址，两次请求 |
| Cookie | 存在浏览器的小段文本 |
| Session | 存在服务器的会话对象，靠 JSESSIONID 找 |
| 域 | 数据存放的范围：page、request、session、application |
| MVC | 模型、视图、控制器 |
| 过滤器 | 请求到达 Servlet 前、响应发出前的一道处理 |
| Ajax | 不刷新页面和服务器通信的技术 |

## 附录 B 内容索引

| 内容 | 章节 | 复习标签 |
| --- | --- | --- |
| B/S、URL、静态动态资源 | 0.1 | 选择 |
| 请求/响应报文、状态码 | 1.1–1.3 | 选择、简答 |
| GET 与 POST | 1.4 | 选择、简答 |
| Tomcat 目录、部署 | 1.5 | 选择、简答 |
| JSP 四种元素 | 2.3 | 选择、简答 |
| JSP 运行原理 | 2.2 | 简答 |
| 程序片与声明 | 2.5–2.6 | 分析 |
| include 指令与动作 | 2.9–2.10 | 选择、分析 |
| request 取参数、存数据 | 3.2 | 分析、设计 |
| session 存取 | 3.4 | 分析、设计 |
| 四种作用域 | 3.5 | 选择、简答 |
| JavaBean 规范 | 4.2 | 选择、简答 |
| useBean、get/setProperty | 4.4–4.6 | 分析 |
| Servlet 部署 | 5.3–5.4 | 简答 |
| 生命周期 | 5.5 | 分析、简答 |
| service 与 doGet/doPost | 5.7 | 简答、分析 |
| 转发与重定向 | 5.8 | 简答、设计 |
| Cookie 与 Session | 5.9–5.11 | 简答、设计 |
| MVC | 5.12 | 简答、设计 |
| Filter | 第 6 章 | 选择 |
| Ajax | 第 7 章 | 选择 |
| 用户模块设计 | 第 8 章 | 设计 |
| 简答背诵 | 第 10 章 | 简答 |
