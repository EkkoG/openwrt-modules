# OpenWrt 模块规范定义文档

## 概述

本规范定义了 OpenWrt 模块和模块源的标准格式。模块用于描述功能单元的基本信息、依赖关系、配置参数以及部署要求；模块源用于管理和分发模块。模块定义文件采用 YAML 格式，版本为 1.0。

---

# 第一部分：模块规范

## 模块结构

一个完整的 OpenWrt 模块由以下组件组成：

```
module-name/
├── module.yaml    # 模块定义文件（必须，只能是 .yaml 扩展名）
├── files/         # 文件目录（可选）
│   ├── etc/
│   │   └── config/
│   │       └── example
│   └── usr/
│       └── bin/
│           └── example-script
└── README/        # 文档目录（必须）
    ├── en.md      # 英文文档（必须）
    ├── zh_CN.md   # 中文文档（可选）
    └── ...        # 其他语言文档（可选）
```

### 组件说明

1. **module.yaml** - 模块定义文件（必须）
   - 包含模块的所有配置信息
   - 遵循本规范的 YAML 格式
   - **文件名必须是 `module.yaml`，不能使用 `module.yml` 扩展名**

2. **files/** - 文件目录（可选）
   - 参考 https://openwrt.org/docs/guide-developer/toolchain/use-buildsystem#custom_files
   - 包含需要部署到目标系统的文件
   - 目录结构对应目标系统的文件系统结构
   - 所有下载的文件也必须保存到此目录下

3. **README/** - 文档目录（必须）
   - 包含模块的详细说明文档
   - 文件名使用语言代码（如：en.md, zh_CN.md）
   - **必须**提供英文文档（en.md）
   - 其他语言文档为可选

## YAML 配置规范

### 1. 模块基本信息

模块的基本元数据信息，用于标识和描述模块：

```yaml
name: "模块名称"
version: "1.0.0"
description:  # 必须有英文，其他可选
  zh_CN: "模块描述"
  en: "Module description"
author: "作者"
email: "作者邮箱"
website: "https://example.com"
license: "MIT"
tags: ["luci", "openwrt"]
category: "network"
```

**字段说明：**
- `name`: 模块唯一标识符
- `version`: 模块版本号，建议使用语义化版本
- `description`: 模块描述，必须包含英文描述，其他语言可选
- `author`: 模块作者
- `email`: 作者联系邮箱
- `website`: 模块相关网站
- `license`: 开源许可证类型
- `tags`: 模块标签，用于分类检索
- `category`: 模块分类（如：network、system、applications 等）

### 2. 软件源配置

定义模块所需的软件包源：

```yaml
feeds:
  - name: "软件源名称"  # 软件源标识符
    url: "https://example.com/packages/{{PACKAGE_ARCH}}/{{FEED_VERSION}}"
    full_version_mode: false  # 默认 true
    type: "src/gz"  # 软件源类型
```

**字段说明：**
- `name`: 软件源标识符
- `url`: 软件源地址，支持模板变量
  - `{{PACKAGE_ARCH}}`: 自动替换为目标架构
  - `{{FEED_VERSION}}`: 自动替换为版本号
  - 支持大版本模式和版本号模式
  - SNAPSHOT 分支会自动替换 SNAPSHOT 为版本号
- `full_version_mode`: 版本模式选择
  - `true`: 完整版本号模式（如 24.10.2）
  - `false`: 大版本模式（如 24.10）
- `type`: 软件源类型
  - `src/gz`: 压缩源码包
  - `src`: 源码包
  - `src-git`: Git 源码仓库

### 3. usign 签名密钥

用于验证软件包完整性的签名密钥：

```yaml
keys:
  - id: "0abda65a492b4887"  # 密钥 ID
    comment: "OpenWRT usign key"  # 密钥说明
    content: |  # 密钥内容
      untrusted comment: OpenWRT usign key
      RWQKvaZaSStIhx4t06ISyV42CIpK7niKfR+Yro/WHiKLa122SEh2j3Z4
```

**字段说明：**
- `id`: 密钥唯一标识符
- `comment`: 密钥说明
- `content`: 密钥内容，采用多行字符串格式

### 4. 下载配置

用于下载额外文件（如 geosite 数据库等）：

```yaml
downloads:  # 注意：原文件中此处有拼写错误
  - url: "https://github.com/openwrt/luci/archive/refs/heads/master.zip"
    name: "luci-app-nikkii"
    headers:
      - "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
    path: "files/etc/config/nikkii"  # 只能下载到files目录下
  - url: "{{DOWNLOAD_URL}}"  # 支持参数化URL
    name: "文件名"
    headers:
      - "User-Agent: Mozilla/5.0 ..."
    path: "files/etc/config/nikkii"
```

**字段说明：**
- `url`: 下载文件的 URL 地址，支持模板变量如 `{{DOWNLOAD_URL}}`
- `name`: 下载文件的本地名称
- `headers`: HTTP 请求头，用于模拟浏览器访问
- `path`: 目标路径，**仅限 files 目录下**

**重要限制：**
- 所有下载文件只能保存到 `files/` 目录下
- 建议配置适当的 User-Agent 以避免下载限制
- 支持参数化 URL

### 5. 软件包配置

定义模块所需安装的软件包：

```yaml
packages:
  - "luci-app-nikkii"
```

**说明：**
- 列出所有需要安装的软件包名称
- 软件包将从所有软件源中获取

### 6. 参数化文件配置

定义包含可配置参数的文件及其参数规范：

```yaml
parameterized_files:
  - file: "files/etc/config/nikkii"
    parameters:
      - name: "LAN_IP"
        required: true
        default: "192.168.1.1"
        description: "LAN IP地址"
        validation:
          pattern: "^\\d+\\.\\d+\\.\\d+\\.\\d+$"
      
      - name: "CLASH_CONFIG_URL"
        required: false
        description: "Clash配置文件URL"
        validation:
          pattern: "^https://.*$"
      
      - name: "ROOT_PASSWORD"
        required: true
        default: "xxx"
        description: "root用户密码"
        validation:
          pattern: "^[a-zA-Z0-9]+$"
```

**参数字段说明：**
- `file`: 参数化文件的路径
- `parameters`: 参数列表
  - `name`: 参数名称
  - `required`: 是否为必填参数
  - `default`: 默认值
  - `description`: 参数说明
  - `validation`: 验证规则(可选)
    - `pattern`: 正则表达式验证模式

## 使用指南

### 1. 创建模块

1. 创建模块目录结构：
   ```bash
   mkdir my-module
   cd my-module
   mkdir -p files README
   ```

2. 创建必需的文件：
   - `module.yaml` - 模块定义文件
   - `README/en.md` - 英文文档（必须）
   - `README/zh_CN.md` - 中文文档（可选）

3. 根据实际需求填写 `module.yaml` 各个字段
4. 验证 YAML 语法和文件结构的正确性

### 2. 软件源配置最佳实践

```yaml
feeds:
  - name: "my-custom-source"
    url: "https://downloads.example.com/{{PACKAGE_ARCH}}/{{FEED_VERSION}}"
    full_version_mode: true  # 使用完整版本号
    type: "src/gz"
```

### 3. 参数化配置

对于包含动态配置的文件：
1. 在 `parameterized_files` 中声明文件路径
2. 定义所有可配置参数
3. 设置适当的验证规则
4. 提供合理的默认值

### 4. 安全考虑

- **输入验证**: 所有参数都应设置正则验证
- **下载安全**: 验证下载文件的来源和完整性
- **路径限制**: 下载文件仅限 `files/` 目录

## 最佳实践

### 版本管理
- 使用语义化版本号（如：1.0.0、1.1.0）
- 及时更新版本号以反映变更

### 国际化
- 必须提供英文描述
- 根据需要提供其他语言版本

### 文档完整性
- 提供详细的参数说明
- 包含作者和联系信息
- 明确指定许可证
- **必须**提供英文文档（README/en.md）
- 建议提供中文文档（README/zh_CN.md）

### 依赖管理
- 确保软件源包含所需软件包
- 考虑不同 OpenWrt 版本的兼容性
- 合理设置 `full_version_mode`

## 注意事项

1. **模块结构**: 严格遵循目录结构要求
   - **`module.yaml` 文件必须存在**（必须是 `.yaml` 扩展名，不能是 `.yml`）
   - **`README/` 目录必须存在**
   - **`README/en.md` 英文文档必须存在**（必需的模块文档）
   - `files/` 目录可选（用于存放部署文件和下载文件）

2. **文件路径限制**: 下载文件只能保存到 `files/` 目录下

3. **参数验证**: 所有用户输入参数都应设置验证规则

4. **模板变量**: 正确使用 `{{}}` 语法定义变量

5. **文档国际化**: 必须提供英文文档，其他语言可选

6. **兼容性**: 考虑不同架构和版本的兼容性

---

# 第二部分：模块源规范

## 模块源概述

模块源是一个 GitHub 仓库，用于托管和分发一个或多个 OpenWrt 模块。模块源提供了统一的模块管理、版本控制和分发机制。

## 模块源结构

一个标准的模块源 GitHub 仓库具有以下结构，**模块只能放在仓库根目录，不能嵌套**：

```
GitHub Repository (Module Source)
├── module-a/          # ✓ 合法模块：位于根目录且包含必需文件
│   ├── module.yaml    # ✓ 必需：模块定义文件
│   ├── files/
│   └── README/
│       └── en.md      # ✓ 必需：英文文档
├── module-b/          # ✓ 合法模块：位于根目录且包含必需文件
│   ├── module.yaml    # ✓ 必需：模块定义文件
│   ├── files/
│   └── README/
│       └── en.md      # ✓ 必需：英文文档
├── module-c/          # ✓ 合法模块：位于根目录且包含必需文件
│   ├── module.yaml    # ✓ 必需：模块定义文件
│   ├── files/
│   └── README/
│       └── en.md      # ✓ 必需：英文文档
├── incomplete-module/ # ✗ 非法模块：缺少必需文件
│   ├── some-config.txt
│   └── docs/          # ✗ 缺少 module.yaml 文件
├── subfolder/
│   └── module-d/      # ✗ 非法模块：不能嵌套在子目录
│       ├── module.yaml
│       └── README/
│           └── en.md
├── just-a-folder/     # ✗ 非法模块：普通文件夹，无 module.yaml
│   └── some-file.txt
└── README.md          # 模块源说明（可选）
```

## 模块源特性

### 1. 多模块支持
- 一个仓库可以包含多个独立的模块
- 每个模块都有独立的配置和文档
- 支持按功能域或应用类型组织模块

### 2. 扁平结构
- 模块只能放在仓库根目录
- 不支持嵌套结构
- 便于自动化扫描和管理

### 3. 版本控制
- 通过 Git commit SHA 固定模块源版本
- 确保构建时的版本一致性
- 支持分支和标签管理

### 4. 统一管理
- 相关功能的模块可以放在同一个仓库中
- 便于维护和更新
- 统一的文档和说明

### 5. 社区友好
- 基于 GitHub 的标准工作流程
- 支持 Pull Request 和 Issue 管理
- 便于社区贡献和协作

## 模块扫描规则

系统扫描模块源时遵循以下严格规则：

1. **根目录扫描**: 只扫描仓库根目录下的直接子目录
2. **必需文件检查**: 检查子目录是否包含 `module.yaml` 文件（**必须是 `.yaml` 扩展名，不能是 `.yml`**）
3. **文档验证**: 验证是否存在必需的 `README/` 目录和 `README/en.md` 文件
4. **嵌套排除**: 忽略所有嵌套在子目录中的模块
5. **完整性校验**: **只有同时包含 `module.yaml` 和 `README/en.md` 的子文件夹才会被识别为有效模块**

## 模块源集成

### Firmware Selector 集成

Firmware Selector 支持配置多个模块源：

#### 1. 添加模块源
- 输入 GitHub 仓库 URL
- 系统验证仓库有效性
- 获取最新 commit SHA 并固定版本
- 扫描并缓存仓库中的所有模块

#### 2. 模块选择
- 按模块源分组展示所有模块
- 显示固定的 commit 版本信息
- 支持模块的选择和取消选择
- 提供参数化配置界面

#### 3. 参数配置
- 自动生成参数表单
- 支持参数验证和默认值
- 配置参数化下载 URL
- 实时预览配置效果

#### 4. 构建提交
- 将模块源、版本和配置一起提交给 ASU
- 确保构建时版本一致性
- 提供详细的构建日志

### ASU 后端处理

ASU 接收构建请求后的处理流程：

1. **模块源下载**: 根据固定的 commit SHA 下载模块源
2. **模块解析**: 解析选中模块的配置文件
3. **参数处理**: 处理用户配置的参数化文件和下载
4. **文件合并**: 将模块文件合并到构建环境
5. **软件包集成**: 添加模块所需的软件包到构建列表
6. **固件构建**: 执行完整的固件构建流程

## 模块源最佳实践

### 仓库组织
- 按功能域或应用类型组织模块
- 提供详细的模块源 README.md 文档
- 使用语义化的标签和版本管理
- 制定清晰的目录命名规范

### 版本管理
- 通过 Git 标签标记稳定版本
- 保持 commit 历史的清晰性
- 定期更新和维护模块
- 使用语义化版本号

### 文档管理
- 提供模块源整体说明文档
- 维护每个模块的详细文档
- 包含使用示例和配置说明
- 支持多语言文档

### 社区协作
- 制定清晰的贡献指南
- 建立问题反馈机制
- 提供模块使用示例和文档
- 建立代码审查流程

### 安全考虑
- 定期安全审计模块内容
- 验证第三方依赖的安全性
- 建立安全问题报告机制
- 保持模块的及时更新

## 注意事项

1. **模块源管理**
   - 模块源必须是公开的 GitHub 仓库
   - 通过 commit SHA 确保版本一致性
   - 支持一个仓库包含多个模块
   - **模块只能放在仓库根目录，不能嵌套**
   - **仅包含 `module.yaml` 和 `README/en.md` 的子文件夹才被识别为有效模块**
   - 建议提供模块源的整体说明文档

2. **版本控制**
   - 使用 Git 标签管理稳定版本
   - 保持 commit 历史清晰
   - 及时更新模块源文档

3. **安全考虑**
   - 验证模块源的可信度
   - 定期审核模块内容
   - 避免恶意代码注入

4. **仓库要求**
   - 仓库必须公开可访问
   - 保持良好的代码组织结构
   - 提供清晰的说明文档

5. **兼容性保证**
   - 确保模块与不同 OpenWrt 版本兼容
   - 定期测试模块功能
   - 及时修复发现的问题


