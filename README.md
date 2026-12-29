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

## 投喂支持

爱发电：[https://afdian.com/a/wdssmq](https://afdian.com/a/wdssmq "沉冰浮水正在创作和 z-blog 相关或无关的各种有用或没用的代码 | 爱发电")

哔哩哔哩：[https://space.bilibili.com/44744006](https://space.bilibili.com/44744006 "沉冰浮水的个人空间\_哔哩哔哩\_bilibili")「投币或充电」「[大会员卡券领取 - bilibili](https://account.bilibili.com/account/big/myPackage "大会员卡券领取 - bilibili")」

RSS 订阅：[https://feed.wdssmq.com](https://feed.wdssmq.com "沉冰浮水博客的 RSS 订阅地址") 「[「言说」RSS 是一种态度！！](https://www.wdssmq.com/post/20201231613.html "「言说」RSS 是一种态度！！")」

在更多平台关注我：[https://www.wdssmq.com/guestbook.html#其他出没站点和信息](https://www.wdssmq.com/guestbook.html#%E5%85%B6%E4%BB%96%E5%87%BA%E6%B2%A1%E5%9C%B0%E7%82%B9%E5%92%8C%E4%BF%A1%E6%81%AF "在更多平台关注我")

更多「小代码」：[https://cn.bing.com/search?q=小代码+沉冰浮水](https://cn.bing.com/search?q=%E5%B0%8F%E4%BB%A3%E7%A0%81+%E6%B2%89%E5%86%B0%E6%B5%AE%E6%B0%B4 "小代码 沉冰浮水 - 必应搜索")

<!-- ##################################### -->
