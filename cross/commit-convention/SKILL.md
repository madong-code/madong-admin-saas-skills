---
name: madong-cross-commit-convention
description: 多仓库 Git 提交信息格式规范，按仓库类型区分 scope 用法（backend/template 单仓无 scope，mono apps/{name} 带应用名 scope）
globs:
  - "**/*.php"
  - "**/*.ts"
  - "**/*.vue"
  - "**/*.js"
  - "**/composer.json"
  - "**/package.json"
---

## 提交类型（type）

所有仓库共用同一组 type 枚举：

| type | 说明 |
|------|------|
| `feat` | 新功能 |
| `fix` | 修复 bug |
| `refactor` | 重构（不改变外部行为） |
| `chore` | 构建/工具/配置/依赖变更 |
| `perf` | 性能优化 |
| `style` | 仅格式/样式（非 UI 功能） |
| `docs` | 文档更新 |
| `test` | 测试相关 |
| `build` | 构建系统/依赖变更 |
| `ci` | CI 配置变更 |
| `revert` | 回退提交 |
| `types` | 类型定义变更 |
| `release` | 发版 |

> 核心四类 `feat` / `fix` / `refactor` / `chore` 为必选，其余按需使用。

## 各仓库格式矩阵

scope（括号内容）的取法取决于**改动所在的仓库类型**：

| 仓库 / 目录 | 格式 | scope | 示例 |
|------|------|-------|------|
| `backend`（单仓） | `feat:` `fix:` `refactor:` `chore:` | **无 scope** | `feat: 新增会员积分数据层` |
| `template/mono`（大仓根，跨应用/工具链改动） | 同 backend | **无 scope** | `fix: 修复大仓构建命令` |
| `apps/{name}`（大仓内业务应用，如 admin/platform/install） | `feat(name):` `fix(name):` `refactor(name):` `chore(name):` | **应用名** | `feat(admin): 新增会员管理` |
| `template/web` 及任意其它单仓（`*`） | 同 backend | **无 scope** | `refactor: 重构菜单查询` |

### 速查

```
# 单仓（backend / template 大仓 / template/web / 其它 *）：无 scope
feat: 新增定时任务多租户模型
fix: 修复退出登录黑名单失效
refactor: 平台控制器按业务模块拆分目录
chore: 升级 webman 框架到 2.2

# 大仓内应用 apps/{name}：scope 写应用名（小写 kebab-case）
feat(admin): 新增会员管理
fix(platform): 修复租户列表分页
refactor(admin): 重构菜单服务查询逻辑
chore(install): 更新安装向导依赖
```

## 应用名 scope 取值

`apps/{name}` 中的 `{name}` 取自应用目录名，统一小写 kebab-case：

| 目录 | scope |
|------|-------|
| `apps/admin` | `admin` |
| `apps/platform` | `platform` |
| `apps/install` | `install` |
| `apps/{custom}` | `{custom}` |

> 若一次提交跨多个应用，scope 可用 `apps` 概括，或拆成多个提交；不要写成 `@madong/admin` 这类包名（那是前端 commitlint 的 scope，与此处单仓规则不同）。

## 提交信息结构（推荐）

```
<type>(<scope?>): <subject>

- 要点 1（可选，多行 bullet）
- 要点 2
```

- header 行（type + subject）必填，建议 ≤ 72 字符，最长不超过 108 字符。
- subject 使用中文祈使句，不加句号。
- 多个关联改动用 `-` 起头的 bullet 描述，每个 bullet 说明一处改动。
- 跨模块的大改动**按目录/业务域拆分为多个提交**，便于 review 与回滚（参考 backend 提交历史：按 controller/service/dao/model 等模块独立提交）。

## 与 git-convention 的关系

- `cross/git-convention`：前端 monorepo 的 **工具链规范**（lefthook + commitlint + czg、分支命名、hook 配置）。
- 本规范：定义**每个仓库提交信息该用哪种 scope 写法**，适用于 backend / template 大仓 / apps / template/web 等全部仓库。

## 检查清单

- [ ] type 在允许的枚举内
- [ ] 单仓（backend/template/mono/template/web/\*）提交**不含** scope 括号
- [ ] 大仓内 `apps/{name}` 提交 scope 为**应用名**（如 `feat(member):`）
- [ ] header 长度未超 108 字符，subject 无句号、中文祈使句
- [ ] 跨模块改动已按目录/业务域拆分提交
