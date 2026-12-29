# AI Tools Library

可复用的 GitHub Copilot / VS Code AI 工作流指令/技能库。

## 使用方式

将 `.github/instructions/` 下的指令文件复制到目标仓库同一路径，或在 VS Code 中将本仓库作为包含该目录的工作区打开。指令会由 VS Code 根据其 front matter 自动发现和应用。

对于封装为技能的指令，可以通过 `pnpm dlx skills add` 命令直接安装和管理，其他 AI 工具也可以用；

## 内容

- `git-merge-pick.instructions.md`：从本地忽略配置读取目标仓库，辅助 Git 分支合并和 cherry-pick，并在执行前后进行安全检查；
    - `code .git-local/git-repository.path`：编辑本地仓库路径配置文件；
    - 写入目标 Git 仓库路径的绝对路径供指令读取使用；
- `generate-php-cs-fixer-file-list.instructions.md`：递归生成 PHP-CS-Fixer 文件清单，并提供可直接执行的 Git Bash 命令；
    - 使用 BCompare 比较项目文件，将有差异的文件复制至 `diff/` 目录，使用指令对原项目中的相应文件执行 PHP-CS-Fixer 检查；

## Skills

- `mz_skills/antfu-config-setup/`：为 JavaScript/TypeScript 项目配置 `@antfu/eslint-config` 的 ESLint flat config 与 `antfu/vscode-file-nesting-config` 的 VS Code 文件嵌套规则；文件嵌套官方快照保存在该技能的 `assets/vscode-file-nesting-settings.jsonc` 中。
- `mz_skills/global-agent-constraints/`：将全局 Agent 约束安装或更新到用户级 VS Code 配置，并可选配置 CodeBuddy；约束模板保存在该技能的 `assets/global-agent-constraints.instructions.md` 中。
- `mz_skills/zbp-app-lint-template/`：将 `zbp-app-lint` 仓库中的 Z-BlogPHP 应用模板安装到用户指定的应用仓库目录；模板副本保存在该技能的 `assets/zbp-app-template/` 中。


```sh
# 查找可用技能
pnpm dlx skills add wdssmq/ai-tools --list

# 安装指定技能
pnpm dlx skills add wdssmq/ai-tools --skill antfu-config-setup
pnpm dlx skills add wdssmq/ai-tools --skill global-agent-constraints
pnpm dlx skills add wdssmq/ai-tools --skill zbp-app-lint-template

```
