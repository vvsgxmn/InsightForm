# 基于SpringBoot+Vue的在线问卷调查系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向个人调研者与组织管理员的在线问卷调查平台，针对传统纸质问卷分发成本高、题目编排不灵活、发布缺乏合规审核以及回收数据手工汇总繁琐等痛点，整合多题型编辑、发布审批、在线答卷收集与结果统计分析能力，构建“问卷设计—内容审核—分发填写—回收统计—后台监管”的完整在线调研闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，结合 MyBatis 与 TypeScript 实现高效数据持久化与前端类型安全，划分普通创建者与平台管理员双角色权限；内置问卷审核流转机制、审核日志留痕、题目选项与答卷明细关联校验及 Token 会话管理，适合作为毕业设计、课程设计与信息采集类应用开发参考。

## 主要功能模块

- **用户认证与令牌管理**：支持用户注册、登录与身份验证，基于 Token 令牌持久化表与后端参数校验保障账号会话安全
- **用户首页与问卷工作台**：提供清晰的个人主页与我的问卷列表，支持按状态查看名下问卷并快捷进入编辑或统计页面
- **多题型问卷设计与创建**：支持可视化新建与编辑问卷，灵活配置单选题、多选题及填空题并维护题目选项结构
- **问卷生命周期与复制管理**：提供问卷保存、提交审核、复制复用及删除功能，实现问卷从草稿编写到发布的全程管理
- **在线答题与数据收集**：为已过审发布的问卷生成独立填写页面，支持受访者在线作答并提交保存答题明细数据
- **问卷回收统计与分析**：自动汇总回收答卷数量与各题项作答明细，在统计页面直观呈现客观题选项分布与填空结果
- **内容审核与日志留痕**：管理员可在审核中心对用户提交的问卷执行通过或驳回操作，并同步记录审核日志以保障内容合规
- **后台用户与全局问卷管控**：管理端支持平台用户账号管理及全量问卷状态巡检，维护系统整体运行秩序与数据质量

## 技术架构

- **后端**：Spring Boot 2.6.13 + MyBatis + Validation + FastJSON + Lombok
- **前端**：Vue 3 + Vue Router + TypeScript + Vite + Axios
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/01-%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="01-登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/02-%E7%94%A8%E6%88%B7%E9%A6%96%E9%A1%B5.png" alt="02-用户首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/03-%E6%88%91%E7%9A%84%E9%97%AE%E5%8D%B7.png" alt="03-我的问卷" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/04-%E5%88%9B%E5%BB%BA%E9%97%AE%E5%8D%B7.png" alt="04-创建问卷" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/06-%E5%A1%AB%E5%86%99%E9%97%AE%E5%8D%B7.png" alt="06-填写问卷" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/05-%E9%97%AE%E5%8D%B7%E7%BB%9F%E8%AE%A1.png" alt="05-问卷统计" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/07-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0-%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86.png" alt="07-管理后台-用户管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/08-%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0-%E9%97%AE%E5%8D%B7%E7%AE%A1%E7%90%86.png" alt="08-管理后台-问卷管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/insightform/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
