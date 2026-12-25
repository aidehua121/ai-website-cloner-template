# AI 一键克隆网站模板（中文介绍）

> 给 AI 编程智能体一个网址，它就能把网站重建为一套干净、可编辑的 Next.js 应用。

本仓库是 [JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) 的纯净镜像副本，保留完整提交历史与技能文件，遵循 MIT 许可。英文原版说明见 [README.md](README.md)。

## 核心能力

内置 `/clone-website` 技能（位于 `.agents/skills/clone-website/`），按四步完成复刻：

1. **Map（映射）**：梳理源站 URL 与本地路由的对应关系，保留已有成果。
2. **Observe（观察）**：在桌面与移动视口检查页面，提取真实图片、字体、样式与交互状态。
3. **Build（构建）**：实现可编辑的 React 组件与可用交互，复用真实素材。
4. **Compare（对比）**：在相同视口与状态下对比源站与本地页面，修复可见差异并通过生产检查。

交付物包含路由映射、运行说明、对比截图，以及尚未解决的差异清单。对 Framer 等动画站点另有专项检查指引。

## 支持的智能体

| 智能体 | 状态 |
| --- | --- |
| Claude Code（推荐，Opus 5.5 效果最佳） | 推荐 |
| Codex CLI | 支持 |
| OpenCode | 支持 |
| Cursor | 支持 |

## 环境要求

- Node.js **24+**（模板 `engines.node` 要求；也可使用仓库自带的 `docker compose up app --build`）
- 具备浏览器访问能力的 AI 编程智能体

## 快速开始

1. 克隆本仓库到本地并安装依赖：

```bash
git clone https://github.com/aidehua121/ai-website-cloner-template.git
cd ai-website-cloner-template
npm install
npm run check
```

2. 在支持浏览器能力的智能体中打开项目，输入：

```text
/clone-website https://example.com
```

把网址换成目标站点即可；也支持一次传入多个网址。构建完成后可继续让智能体调整细节。

## 技术栈

- **Next.js 16**：App Router、React 19、TypeScript 严格模式
- **Tailwind CSS v4**：oklch 设计令牌
- **shadcn/ui**：Base UI 基础组件
- **Lucide React**：默认图标（克隆时替换为提取的 SVG）

## 目录结构

```text
src/
  app/                       # Next.js 路由
  components/ui/             # shadcn/ui 基础组件
  components/sites/<site>/   # 各站点的组件与提取的 SVG
  lib/utils.ts               # cn() 工具
  types/  hooks/             # 类型定义与自定义 Hook
public/sites/<site>/         # 各站点的图片、字体、视频等真实素材
docs/research/<site>/        # 页面简报、素材映射与观察证据
.agents/skills/clone-website/ # 核心技能与检查参考
.claude/commands/clone-website.md # Claude Code 命令桥接
AGENTS.md / CLAUDE.md        # 智能体说明
```

## 常用命令

```bash
npm run dev        # 启动开发服务器
npm run build      # 生产构建
npm run lint       # ESLint 检查
npm run typecheck  # TypeScript 检查
npm run check      # lint + typecheck + build 全套检查
```

使用 Docker 时：

```bash
docker compose up app --build  # 构建并运行生产服务（默认 3000 端口）
docker compose up dev --build  # 开发模式（3001 端口）
```

## 适用场景

- **平台迁移**：把自有站点从 WordPress / Webflow / Squarespace 迁移到现代 Next.js 工程
- **源码丢失**：站点仍在运行但仓库、原开发者或旧技术栈已不可得，用现代格式重建代码
- **学习研究**：通过真实代码拆解生产级网站的布局、动画与响应式实现

## 使用限制（请务必遵守）

- **禁止钓鱼与冒充**：不得用于欺诈、假冒他人身份或任何违法活动
- **禁止盗用设计**：Logo、品牌素材与原创文案归原权利人所有，不得据为己有
- **遵守服务条款**：部分站点明确禁止抓取或复刻，使用前请先确认许可

请仅用于自有站点迁移、源码恢复或学习研究。

## 许可

MIT（与原仓库一致）。原作者及上游地址：[JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template)。
