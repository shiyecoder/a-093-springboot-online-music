# 基于SpringBoot+Vue的在线音乐网站设计与实现

**项目编号** `A-093`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-093，基于SpringBoot+Vue的在线音乐网站设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于 Spring Boot + Vue3 的前后端分离在线音乐网站，采用 B/S 架构和 MVC 设计模式。系统分为前台用户系统和后台管理员系统两大模块。

为管理员提供Playlist、Front、Music、Album、菜单、角色等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员（admin）**　系统管理，管理音乐、用户、评论、歌单、菜单、角色等。
- **普通用户（user）**　浏览音乐、播放音乐、管理歌单、评论互动等。
- 为角色分配菜单权限（树形选择）。
- 注：分配菜单时隐藏"菜单管理"选项。

#### 核心功能

**用户注册与登录**

- **用户注册**　用户名、密码、邮箱、验证。
- **用户登录**　用户名+密码登录，JWT Token 认证。
- 登录/注册页面需要精美的UI设计，符合音乐网站主题。

播放模式切换（顺序、随机、单曲循环）。

创建歌单（名称、封面图片上传、描述）。

**个人中心**

修改个人信息（昵称、邮箱、简介等）。上传/更换头像（头像同步显示在右上角）。

歌手详情（歌手信息、歌手的歌曲列表）。

系统数据概览卡片（用户总数、歌曲总数、歌单总数、评论总数）。

**音乐管理**

上传音乐文件（支持文件上传）。上传音乐封面图片（图片上传组件）。编辑歌曲信息（歌曲名、歌手、专辑、时长、分类等）。

添加歌手（姓名、简介、头像图片上传）。

添加专辑（名称、封面图片上传、歌手、发布日期、描述）。

添加轮播图（图片上传、链接地址、排序）。

**菜单管理**

添加菜单（名称、路径、图标、排序、父级菜单）。注：菜单管理在前端菜单中隐藏，但功能可用。

上传/更换头像（同步右上角显示）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　评论内容 / 用户ID / 关联类型：music/playlist / 关联ID / 父评论ID / 点赞数 / 创建时间。

- **展示列**　父菜单ID / 菜单名称 / 路由路径 / 组件路径 / 菜单图标 / 排序 / 是否可见：0-隐藏 1-显示 / 创建时间。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（HikariCP），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:03](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/01.jpg)
[![演示视频 00:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/02.jpg)

[![演示视频 00:17](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/03.jpg)
[![演示视频 00:29](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-093/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-093」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
