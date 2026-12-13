---
name: antfu-config-setup
description: "Configure a JavaScript/TypeScript project with @antfu/eslint-config and the VS Code file nesting rules from antfu/vscode-file-nesting-config. Use when adding, migrating, or syncing Anthony Fu's ESLint flat config and Explorer file nesting settings in an existing project."
---

# 配置 antfu ESLint 与 VS Code 文件嵌套

为明确指定的项目根目录接入 `@antfu/eslint-config`，并把 `antfu/vscode-file-nesting-config` 的官方片段写入项目级 `.vscode/settings.json`。

## 适用范围

- 用户要求为项目配置、迁移或同步 `@antfu/eslint-config`、`antfu/vscode-file-nesting-config`。
- 目标路径必须由用户明确给出或从用户指定的当前项目中确认；不要从技能目录或未指定的工作区推测。
- 目标项目应已有 `package.json`；缺失时先询问是否创建项目骨架，不要擅自初始化。
- monorepo 先确认配置根目录或具体 package，避免误改整个仓库。

## 执行步骤

1. 读取目标现状：`package.json` 的 `name`、`type`、`scripts`、现有 ESLint 依赖、`packageManager` 字段与 lockfile；已有 ESLint 配置（`eslint.config.*`、`.eslintrc*`）；`.vscode/settings.json`。
2. 确定包管理器：优先使用 `packageManager` 字段和现有 lockfile；不明确时询问。安装开发依赖时不要混用包管理器，也不要只改 `package.json` 而跳过安装：
   - pnpm: `pnpm add -D eslint @antfu/eslint-config`
   - npm: `npm install -D eslint @antfu/eslint-config`
   - yarn: `yarn add -D eslint @antfu/eslint-config`
   - bun: `bun add -D eslint @antfu/eslint-config`
3. 处理 ESLint 配置：
   - 不存在 flat config 时创建 `eslint.config.mjs`：

     ```js
     import antfu from '@antfu/eslint-config'

     export default antfu()
     ```

   - 已有配置已使用 `@antfu/eslint-config` 时不改动，除非用户明确要求调整或同步；
   - 已有其它 flat config 或 `.eslintrc*` 时展示冲突并询问迁移方式，未获确认前不要删除或覆盖；
   - 迁移旧规则时，一并保留相应的注释；
   - 不添加 Prettier 集成；`@antfu/eslint-config` 默认独立负责格式化规则；
   - React、Next.js、Svelte、UnoCSS、Astro、Solid 与 CSS/HTML 格式化器等可选能力，仅在用户明确需要时按官方文档加入；TypeScript 与 Vue 由预设自动检测。
4. 仅在 `package.json` 缺少同名脚本时添加：

   ```json
   {
     "scripts": {
       "lint": "eslint .",
       "lint:fix": "eslint . --fix"
     }
   }
   ```

   保留用户已有的 `lint`、`lint:fix` 定义；本次任务不加 lint-staged 或 Git hooks。
5. 处理 VS Code 文件嵌套配置：
   - 以本技能 `assets/vscode-file-nesting-settings.jsonc` 作为官方快照；
   - `.vscode/settings.json` 不存在时创建，并写入快照中的三个 `explorer.fileNesting.*` 配置；
   - 询问用户是全量使用快照中的 `patterns` 还是按项目精简；
   - 文件已存在时只补齐缺失的设置和嵌套规则，保留无关设置与用户自定义的 `patterns` 键；键冲突时先询问，不静默覆盖；
6. 验证并汇报：用对应包管理器执行 `lint` 脚本（或 `eslint .`），查看 diff 与 Git 状态，报告安装命令、新增或修改的文件、验证结果与仍需用户决定的冲突项。若 lint 因项目代码报错，如实报告，不要未经要求执行全仓库自动修复。

## 刷新上游快照

用户要求同步最新版本，或资产文件明显过期时，读取 `https://raw.githubusercontent.com/antfu/vscode-file-nesting-config/main/README.md` 中的完整片段，更新 `assets/vscode-file-nesting-settings.jsonc`，保留来源注释与更新时间，再按上述合并规则应用到目标项目。`README.md` 是生成产物，修改上游规则应向该仓库的 `update.mjs` 提交变更。

## 注意事项

- `@antfu/eslint-config` 要求 ESLint v9.5.0 以上，使用 ESLint flat config；`.eslintignore` 不再生效，忽略规则写入 `antfu({ ignores: [] })`。
- 文件嵌套配置依赖 VS Code v1.67 以上。
- 不修改目标项目中的其它文件，不执行提交或推送。
