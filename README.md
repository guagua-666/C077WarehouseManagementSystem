<p><h1 align="center">77.仓库管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于ssm的仓库管理系统：前端jsp、jquery、bootstrap，后端 maven、springmvc、spring、mybatis，集成库存管理、出入库管理、供应商信息管理、货物信息管理等功能于一体的系统。

### 访问与账号

- 登录地址：http://localhost:8080/login
- 用户名：1018   密码: 123456
- 管理员: 1001   密码: 123456

### 技术实现

- 前端：Bootstrap / JSP
- 后端：SpringMVC + Spring
- 数据访问：MyBatis
- 项目类型：SpringMVC Web 应用

### 核心代码模块

- 核心类：AccessRecordMapper、CustomerMapper、GoodsMapper、Repository、RepositoryAdmin、RepositoryAdminManageHandler、RepositoryAdminManageService、RepositoryAdminManageServiceException、RepositoryAdminManageServiceImpl、RepositoryAdminMapper、RepositoryManageHandler、RepositoryManageServiceException
- 页面文件：customerManagement.jsp、goodsManagement.jsp、passwordModification.jsp、repositoryAdminManagement.jsp、repositoryManagement.jsp、stock-inManagement.jsp、stock-outManagement.jsp、storageManagement.jsp、storageManagementCommon.jsp、supplierManagement.jsp

### 主要功能

- 库存管理：库存信息的增删改查，出入库记录查询，多条件搜索查询
- 出入库管理：货物入库，入库时选择对应的仓库下拉列表，填入供应商名称和入库货物名称，输入入库数量；货物出库则类似货物入库
- 人员管理：仓库管理员信息的增删改查，导入，导出
- 供应商信息管理：供应商增删改查，关键词搜索
- 客户信息管理：客户信息增删改查，导入，导出
- 货物信息管理：货物信息的增删改查，导入，导出
- 仓库信息管理：仓库信息的增删改查，导入，导出
- 系统维护：更改密码，系统日志查询，登录日志查询

## 环境

- <b>IntelliJ IDEA 2009.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)
