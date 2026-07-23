# OneYoung's Blog

> Learn, Build, Share, Repeat.

这是 OneYoung 的个人技术博客，主要用于系统整理开发知识、记录实践经验与分享学习心得。站点以中文内容为主，从前端出发，并延伸至后端、数据库、计算机基础、人工智能、部署和工程化等领域。

## 技术栈

- [VitePress](https://vitepress.dev/)：静态站点生成与文档主题
- [Vue 3](https://vuejs.org/)：自定义页面与交互组件
- [Element Plus](https://element-plus.org/)：界面组件
- [pnpm](https://pnpm.io/)：依赖管理
- GitHub Actions：自动构建与部署

站点还集成了本地搜索、图片缩放、媒体播放、代码示例和 Giscus 评论等功能。

## 内容目录

| 目录 | 内容 |
| --- | --- |
| `docs/FE` | JavaScript、CSS、浏览器与前端进阶 |
| `docs/frame` | Vue、React 等前端框架 |
| `docs/BE` | Node.js 与服务端开发 |
| `docs/DB` | 数据库相关知识 |
| `docs/cs` | 数据结构、算法与计算机基础 |
| `docs/AI` | 人工智能与相关工具 |
| `docs/deploy` | 构建、服务器与部署实践 |
| `docs/engineer` | 工程化与开发规范 |
| `docs/tool` | 开发工具与效率实践 |
| `docs/mine` | 个人介绍与随笔 |

## 本地开发

### 环境要求

- Node.js（推荐使用 `.nvmrc` 中指定的版本）
- pnpm 9

### 安装与启动

```bash
pnpm install
pnpm dev
```

启动后，根据终端提示在浏览器中访问本地开发地址。

### 常用命令

```bash
# 启动开发服务器
pnpm dev

# 构建生产版本
pnpm build

# 本地预览生产构建
pnpm preview
```

## 项目结构

```text
.
├── .github/workflows/  # GitHub Actions 工作流
├── .vitepress/         # VitePress 配置、导航与主题扩展
├── docs/               # 博客文章和静态资源
├── package.json        # 项目脚本与依赖
└── pnpm-lock.yaml      # pnpm 锁文件
```

## 编写文章

1. 在 `docs/` 下选择对应主题目录。
2. 新建或修改 Markdown 文件，并保持目录与文件命名风格一致。
3. 运行 `pnpm dev` 检查内容、链接和排版。
4. 运行 `pnpm build` 确认站点可以正常构建。

导航栏和侧边栏由站点配置及文档目录生成；新增分类时，请同步检查 `.vitepress/` 中的相关配置。

## 部署

仓库通过 `.github/workflows/build-and-deploy.yml` 中的 GitHub Actions 工作流构建并发布站点。合并变更前，建议先在本地执行 `pnpm build`。

## 许可证

本项目基于 [MIT License](./LICENSE) 开源。
