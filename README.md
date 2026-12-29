# 学校党务信息与公告管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51949) · [GitHub](https://github.com/ouyangxiaobai/school-affairs-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/school-affairs-ssm)

学校门户展示通知与学习信息，后台支持用户管理、资源维护和留言处理。可从 MainController 查看页面入口，再对照 NoticeController 和 ReviewController 阅读业务。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 学校门户

![学校门户](docs/1.png)

### 内容列表

![内容列表](docs/2.png)

### 后台资料维护

![后台资料维护](docs/3.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 17 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE dangwu CHARACTER SET utf8mb4;
USE dangwu;
SOURCE schema.sql;
~~~

## 部署应用

在 [数据源](config/db.properties) 设置连接信息。将 src、config 加入类路径，WebRoot 作为站点根目录。使用 Tomcat 8.5，保留 WEB-INF/jsp 下的视图目录，按 Spring MVC 映射访问。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/dangyuanmanage`，访问 `http://localhost:8080/dangyuanmanage/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

使用虚构账号建立一条公告，检查后台修改后前台内容是否同步。请勿录入真实成员身份信息。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
FCKeditor-2.3.jar
antlr-2.7.6.jar
aopalliance-1.0.jar
asm-attrs.jar
asm.jar
aspectjweaver-1.8.4.jar
c3p0-0.9.1.jar
cglib-2.1.3.jar
classworlds-1.1.jar
commons-beanutils-1.7.0.jar
commons-chain-1.2.jar
commons-codec-1.6.jar
commons-collections-3.2.jar
commons-digester-2.0.jar
commons-fileupload-1.2.1.jar
commons-io-1.3.2.jar
commons-lang-2.3.jar
commons-logging-1.0.4.jar
commons-logging-api-1.1.jar
commons-pool2-2.0.jar
commons-validator-1.3.1.jar
dom4j-1.6.1.jar
druid-1.0.9.jar
ehcache-1.2.3.jar
ejb3-persistence.jar
fckeditor-java-core-2.4.1.jar
freemarker-2.3.15.jar
jaas.jar
jackson-annotations-2.4.0.jar
jackson-core-2.4.2.jar
jackson-databind-2.4.2.jar
jandex-1.1.0.Final.jar
javassist-3.9.0.GA.jar
javassist.jar
jaxen-1.1-beta-7.jar
jboss-archive-browsing.jar
jboss-cache-1.4.1.GA.jar
jboss-logging-3.1.3.GA.jar
jboss-logging-annotations-1.2.0.Beta1.jar
jboss-transaction-api_1.2_spec-1.0.0.Final.jar
jbosscache-core-3.1.0.GA.jar
jsf-api.jar
jsf-impl.jar
json-lib-2.1.jar
jstl-1.2.jar
jta-1.1.jar
log4j-1.2.11.jar
mybatis-3.2.7.jar
mybatis-spring-1.2.2.jar
mysql-connector-java-5.1.8-bin.jar
mysql-connector-java-5.1.8.jar
ognl-2.7.3.jar
ojdbc5.jar
oro-2.0.8.jar
oscache-2.1.jar
proxool-0.8.3.jar
servlet-api.jar
slf4j-api-1.5.8.jar
slf4j-log4j12-1.5.8.jar
spring-aop-4.1.3.RELEASE.jar
spring-aspects-4.1.3.RELEASE.jar
spring-beans-4.1.3.RELEASE.jar
spring-context-4.1.3.RELEASE.jar
spring-context-support-4.1.3.RELEASE.jar
spring-core-4.1.3.RELEASE.jar
spring-expression-4.1.3.RELEASE.jar
spring-jdbc-4.1.3.RELEASE.jar
spring-jms-4.1.3.RELEASE.jar
spring-messaging-4.1.3.RELEASE.jar
spring-test-4.1.3.RELEASE.jar
spring-tx-4.1.3.RELEASE.jar
spring-web-4.1.3.RELEASE.jar
spring-webmvc-4.1.3.RELEASE.jar
sslext-1.2-0.jar
standard-1.1.2.jar
swarmcache-1.0RC2.jar
xml-apis.jar
xwork-core-2.1.6.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
