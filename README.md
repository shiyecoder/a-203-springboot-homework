# 基于SpringBoot+Vue的郑州经贸学院作业管理系统

**项目编号** `A-203`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-203，基于SpringBoot+Vue的郑州经贸学院作业管理系统」。具体材料以回复为准。

## 项目简介

郑州经贸学院传统作业管理模式（纸质或零散电子提交）效率低、反馈滞后，难以适配该校财经、计算机等多专业的差异化作业需求。本系统旨在实现作业线上全流程管理，提升师生教学交互效率。

后端由 HomeworkController、HomeworkSubmitController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员(admin)**　系统管理、用户管理、课程维护、数据统计、菜单管理、角色管理。
- **教师(teacher)**　课程管理、作业发布、作业批改、成绩统计。
- **学生(student)**　查看课程、提交作业、查看成绩。
- 修改个人信息（姓名、邮箱、手机号等）。
- 上传头像（上传完同步在右上角显示）。

#### 核心功能

基于Spring Boot的郑州经贸学院作业管理系统。

- **用户注册（选择角色**　学生/教师）。

**首页仪表盘模块（管理员）**

- **用户统计饼图**　各角色用户数量占比。
- **课程统计柱状图**　各学院/专业课程数量。
- **作业提交趋势折线图**　近7天/30天作业提交量趋势。
- **作业完成率环形图**　全校作业平均完成率。
- **成绩分布柱状图**　全校成绩分段分布（优/良/中/及格/不及格）。
- **教师工作量排行柱状图**　教师发布作业数量排行Top10。
- **逾期率统计折线图**　近30天作业逾期率变化趋势。

- **用户列表（分页、搜索**　用户名/姓名/角色/状态）。

**教师**

发布作业（选择课程、标题、描述、截止时间、附件上传）。成绩列表（按课程/作业筛选、分页）。成绩统计（提交率、逾期率、成绩分布）。

- **注意**　在菜单管理和分配菜单中隐藏"菜单管理"选项。

公告管理（管理员发布/编辑/删除）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　用户名 / 密码 / 真实姓名 / 头像路径 / 邮箱 / 手机号 / 性别 0未知 1男 2女 / 角色ID（关联sys_role.id）。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-203/08.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-203」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
