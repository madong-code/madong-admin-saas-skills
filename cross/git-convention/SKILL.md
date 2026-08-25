---
name: madong-cross-git-convention
description: Git 提交规范，lefthook + commitlint + czg + 分支命名
globs:
  - "**/*.ts"
  - "**/*.php"
  - "**/*.vue"
  - "**/*.js"
---

## 工具链

| 工具 | 用途 | 配置位置 |
|------|------|----------|
| lefthook | Git hooks 管理 | `frontend/lefthook.yml` |
| commitlint | 提交信息校验 | `frontend/.commitlintrc.js` → `@vben/commitlint-config` |
| czg | 交互式提交 | `pnpm commit` |

## 提交格式

```
<type>(<scope>): <subject>
```

### type 枚举

| type | 说明 |
|------|------|
| `feat` | 新功能 |
| `fix` | 修复 bug |
| `perf` | 性能优化 |
| `style` | UI 样式变更 |
| `docs` | 文档更新 |
| `test` | 测试相关 |
| `refactor` | 重构 |
| `build` | 构建/依赖变更 |
| `ci` | CI 配置变更 |
| `chore` | 工具/配置变更 |
| `revert` | 回退 |
| `types` | 类型定义变更 |
| `release` | 发版 |

### scope 枚举

scope 从 workspace 包名动态生成，加上固定选项：

| scope | 说明 |
|-------|------|
| `@madong/admin` | Admin 前端 |
| `@madong/platform` | Platform 前端 |
| `@madong/install` | Install 前端 |
| `project` | 项目级 |
| `style` | 样式 |
| `lint` | Lint 配置 |
| `ci` | CI 配置 |
| `dev` | 开发环境 |
| `deploy` | 部署 |
| `other` | 其他 |

### 规则

- header 最大长度：108 字符
- subject 和 type 不能为空
- 扩展自 `@commitlint/config-conventional`

## 终端编码注意事项（Windows / PowerShell）

在 Windows PowerShell（含 IDE 内置终端）下，命令行参数默认以 GBK 传给 git，含中文的提交信息会被存成乱码字节。`git log` 在 GBK 控制台回显时也会显示乱码。**git 仓库内实际存储的是提交时刻传入的字节**，与控制台显示编码无关。

为彻底规避，统一采用「先写文件、再读文件」的方式提交中文明文：

1. 用 UTF-8（带 BOM 亦可，git 会剥离 BOM）将完整提交信息写入临时文件，例如仓库根目录的 `.commitmsg.tmp`：
   - 推荐用编辑器 / `write_to_file` 等能锁定 UTF-8 的工具创建，不要用 `echo` / `Write-Output` 等可能按系统默认编码输出的命令。
2. 用 `-F`（读取文件）提交，而非 `-m` 直接传参：
   ```bash
   git add <files>
   git commit -F .commitmsg.tmp        # 新提交
   git commit --amend -F .commitmsg.tmp # 修正最近一次（如已乱码）
   ```
3. 提交成功后删除临时文件：`rm .commitmsg.tmp`（或 `del`）。
4. 验证：用 IDE 的 Git 面板 / Sourcetree 等 UTF-8 工具查看 `git log`，确认中文正常；终端 `git log` 若仍显示乱码属控制台编码问题，提交内容本身无乱码。

> 纯英文/ASCII 提交信息不受此限制，可直接 `git commit -m "..."`。

## czg 快捷别名

```bash
pnpm commit :b   # build: bump dependencies
pnpm commit :c   # chore: update config
pnpm commit :f   # docs: fix typos
pnpm commit :r   # docs: update README
pnpm commit :s   # style: update code format
```

## lefthook 钩子

### pre-commit（并行执行）

| 任务 | glob | 执行命令 |
|------|------|----------|
| `lint-md` | `*.md` | `pnpm oxfmt {staged_files}` |
| `lint-vue` | `*.vue` | `pnpm oxfmt` → `pnpm oxlint --fix` → `pnpm eslint --cache --fix` → `pnpm stylelint --fix` |
| `lint-js` | `*.{js,jsx,ts,tsx}` | `pnpm oxfmt` → `pnpm oxlint --fix` → `pnpm eslint --cache --fix` |
| `lint-style` | `*.{scss,less,styl,html,vue,css}` | `pnpm oxfmt` → `pnpm stylelint --fix` |
| `lint-package` | `package.json` | `pnpm oxfmt` |
| `lint-json` | `*.json` | `pnpm oxfmt` |
| `code-workspace` | - | `pnpm vsh code-workspace --auto-commit` |

### commit-msg

```bash
pnpm exec commitlint --edit $1
```

### post-merge

```bash
pnpm install
```

## 分支命名规范

| 分支 | 格式 | 示例 |
|------|------|------|
| 功能 | `feat/{module}-{desc}` | `feat/member-points` |
| 修复 | `fix/{module}-{desc}` | `fix/auth-token-expire` |
| 发布 | `release/{version}` | `release/5.7.0` |
| 热修复 | `hotfix/{version}-{desc}` | `hotfix/5.7.1-login-fix` |

## 提交示例

```
feat(admin): 新增会员积分管理页面
fix(api): 修复会员登录验证码校验失败问题
refactor(server): 重构菜单服务的查询逻辑
chore(core): 升级 webman 框架到 2.2
types(admin): 补充会员模块类型定义
release: v5.7.0
```

## Windows PowerShell 中文提交编码（重要，防踩坑）

> **背景**：在 Windows PowerShell 里直接 `git commit -m "中文"`，提交进去的备注会变成乱码（如 `闥嗙伃鍙ㄣ€傜粨鏋滀负`），且混入 `€` 等字符。这是**存储级损坏，不是显示问题**，git 对象里的字节已被错误转换，不可逆，只能重写提交。

### 根因

- PowerShell 把字符串参数传给外部程序 `git` 时，用的是**系统 ANSI 代码页（GBK/cp936）**编码，而非 UTF-8。
- 中文在脚本里是 UTF-8 字节，经 PowerShell 传参被二次编码，字节损坏后写进提交对象。
- 这跟 Git Bash、终端字体、`core.quotepath` 显示配置无关。**只要是在 PowerShell 里给 `git commit -m` 传中文字面量，就必乱码。**

### 正确做法（任选其一，按优先级）

1. **推荐：把提交信息写成 UTF-8 文件，再 `-F` 读取**（绕开 PowerShell 传参）：
   ```powershell
   # 用 write_to_file 工具生成 UTF-8 文件（不要用 PowerShell 重定向/echo 写中文）
   # 或确保文件是无 BOM 的标准 UTF-8
   git commit -F _commit_msg.txt
   ```
   > 写文件时不要用 `python -c "...中文..."` 这类带中文字面量的命令，同样会被 PowerShell 传参损坏；应让 IDE 文件写入工具直接落盘 UTF-8。

2. **在 Git Bash 里提交**：Git Bash 走 UTF-8，`git commit -m "中文"` 正常。

3. **提交信息用纯 ASCII/英文**：彻底避免编码问题。

### 验证提交是否损坏（快速判断存储 vs 显示）

用 Python 读 git 对象原始字节，**命令里不要含中文字面量**：
```powershell
python -c "import subprocess; raw=subprocess.run(['git','log','-1','--format=%B','HEAD'],capture_output=True).stdout; print(raw.decode('utf-8'))"
```
- 能正常解出中文 → 存储正确，只是终端显示问题。
- `UnicodeDecodeError` 或出现 `闥嗙伃鍙ㄣ€?` 乱码 + `€` → 存储已损坏，需重写。

### 修复已损坏的提交备注

提交**未 push** 时，用 `git commit --amend -F <UTF-8文件>` 重写（文件内容不变，仅改 message，tree hash 保持）：
```powershell
git commit --amend -F _commit_msg.txt   # 新 commit 哈希，中文正确
```
> 仅当提交未推送到远程时 amend 才安全；已 push 请与团队确认或用 `git rebase`。

### 检查清单（追加）

- [ ] 若在 Windows PowerShell 提交，是否避免了对 `git commit -m` 传中文字面量？
- [ ] 含中文的提交信息，是否改用 `-F <UTF-8文件>` 或 Git Bash？
- [ ] 提交后是否用上面的 Python 验证过字节未被损坏？

## 检查清单

- [ ] 提交信息是否符合 `<type>(<scope>): <subject>` 格式
- [ ] type 是否在允许的枚举值内
- [ ] scope 是否在允许的枚举值内
- [ ] header 长度是否超过 108 字符
- [ ] 含中文的提交信息是否使用「写文件 + `commit -F`」方式（避免 PowerShell 下乱码）
- [ ] 分支命名是否遵循规范
- [ ] 中文提交是否绕开了 PowerShell `-m` 传参（见上方"Windows PowerShell 中文提交编码"）
