# 技术架构

本文仅介绍对外可见的技术栈与部署形态，**不包含**内部代码结构、接口清单或数据库设计。

---

## 技术栈

| 层级 | 技术 |
|------|------|
| Backend | Golang |
| Frontend | Vue |
| Database | MySQL / SQLite |
| Deployment | Web / Windows Desktop / Local Deployment |

---

## 部署形态

### 1. Web 部署

- 浏览器访问管理后台
- 适合公司统一服务器或云主机部署
- 数据库可选用 MySQL

### 2. Windows 桌面（本地）

- Windows 桌面客户端，适合单机或小团队快速使用
- 本地数据库（SQLite），数据文件随产品目录管理
- 支持本地部署，便于内网环境使用

### 3. 局域网多机

- 内网服务端集中存放数据
- 多台客户端连接同一服务，适合办公室协作
- 数据仍可保留在企业内网

```mermaid
flowchart TB
  subgraph modes [DeploymentModes]
    Web[Web_Browser]
    Desktop[Windows_Desktop]
    LAN[LAN_Server_plus_Clients]
  end
  Web --> API[Golang_Service]
  Desktop --> API
  LAN --> API
  API --> DB[(MySQL_or_SQLite)]
```

---

## 前端形态

- **桌面风格管理后台**：窗口化工作台，模块图标进入各业务
- **H5 移动端**：手机浏览器访问核心业务（客户、跟进、订单、合同、消息等）

---

## 安全与可控（产品层说明）

- 账号登录与权限控制（角色 / 菜单）
- 支持商业授权激活
- 本地 / 内网部署时，业务数据可存放于企业可控环境
- 桌面与局域网方案支持加密本地库形态，降低明文拷贝风险（以实际发行包说明为准）

---

## 架构原则（对外表述）

1. **前后端分离体验**：现代 Web 技术栈，界面清晰  
2. **同一套业务能力**：Web / 桌面 / 移动围绕同一业务体系  
3. **部署可选**：按团队规模选择单机、内网或多用户 Web  
4. **不开放源码**：GitHub 展示仓库仅用于品牌与产品介绍  

更细的功能说明见 [功能说明](features.md)。
