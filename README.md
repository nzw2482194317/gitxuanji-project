# 璇玑服务器面板运维系统 (gitxuanji-project)

璇玑服务器面板运维系统是一个用于服务器管理与运维的面板工具，旨在提供便捷的服务器状态监控、应用部署及日常运维管理功能。

## 核心功能

- 服务器状态监控
- 应用部署与管理
- 日常运维操作
- 日志查看与排查

## 技术栈

- 前端：HTML / CSS / JavaScript
- 后端：PHP
- 数据库：MySQL
- Web 服务：Nginx / Apache
- 运行环境：Linux

## 快速开始

### 环境要求

- Linux 服务器（推荐 Ubuntu 20.04+ 或 CentOS 7+）
- PHP 7.4 及以上
- MySQL 5.7 及以上
- Nginx 或 Apache
- Git

### 安装与运行

```bash
# 1. 克隆项目
git clone https://github.com/nzw2482194317/gitxuanji-project.git

# 2. 进入项目目录
cd gitxuanji-project

# 3. 配置 Web 服务器，将站点根目录指向该项目目录
# 4. 导入数据库（如项目提供 .sql 文件）
mysql -u root -p < database.sql

# 5. 修改项目中的数据库连接配置（如 config.php）
# 6. 浏览器访问服务器 IP 或域名即可进入面板
