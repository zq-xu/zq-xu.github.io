# AGENTS.md

基于 VitePress + `@sugarat/theme` 的中英双语云原生技术博客，部署到 GitHub Pages。仓库没有 lint / typecheck / 测试套件：验收标准是 `pnpm build` 通过，且改动内容通过 `DOCUMENT_GUIDE.md`「交付检查」清单。

## 命令

- Node >= 20，**只用 pnpm**（版本由 `package.json` 的 `packageManager` 字段锁定），不用 npm / yarn。
- `pnpm install` / `pnpm dev`（`--clean-cache`）/ `pnpm build` / `pnpm serve`
- CI 构建时带 `NODE_OPTIONS=--max_old_space_size=8192`，本地构建内存不足时同样加上。
- demos 中的脚本必须通过 `bash -n` 且带可执行位。

## 站点结构与要点

- **中英同步是硬性规则**：中文文档的任何改动（新增、修改、移动、删除）必须在同一次任务中带上对应的英文改动 —— `docs/zh/` 与 `docs/en/` 同名、同层级一一对应。按 `DOCUMENT_GUIDE.md`「语言与双语」意译，不做逐字直译，不允许英文后补。
- 遗留例外：`coding/`、`tools/`、`open-source/{kubernetes,tekton,vitess}` 目前只有中文（`navbar/en.ts` 中没有它们）。任务涉及这些内容时，先问用户是补英文还是仅改中文。
- 导航栏是**手工维护**的：`docs/.vitepress/navbar/zh.ts` 与 `en.ts`。新系列不加进去就不出现在界面。
- 系列内阅读顺序用 frontmatter `recommend: N` 固定（目录页 = 1，其余按阅读顺序），不得通过伪造发布 `date` 排序。frontmatter 形态（`description`、`date`、`recommend`、`tag`、`tags`、`categories`）参考 `docs/zh/open-source/kind/`。
- `docs/.vitepress/config.ts` 用 `ignoreDeadLinks` 豁免了 `/downloads/**`（静态附件不是 `.html`）。其他位置放非 HTML 静态资源会让 `pnpm build` 死链检查失败。
- `plans/` 与 `ROADMAP.md` 在仓库根目录，**永不**进 `docs/`（路线图属于元叙述，违反写作规范）。`plans/<系列>.md` 文件名须与将来的 `docs/zh/open-source/<系列>` 目录名一致。

## 文档写作（权威规范：`DOCUMENT_GUIDE.md`）

所有内容改动遵循 `DOCUMENT_GUIDE.md`；交付检查只执行与本次改动相关的「交付检查」条目（那是一组 grep / 命令，不是复述规则）。容易遗漏的点：

- 禁止元叙述 —— `本文/本页/上一篇/下一篇` 不得出现（`grep -rn '本文\|本页\|上一篇\|下一篇'`）。交叉引用只用标题 + 链接。
- 不用模板标题（`核心概念`、`关键机制`、`实践` 作标题），标题层级不跳级，每篇只有一个 `#`。
- 先决条件必须可执行：每个依赖要么给安装命令，要么链接到有完整安装命令的章节；多处重复的安装命令版本必须一致。
- 中文页面：中文标点、中文配图，正文不用直引号 `"`。英文页面：英文标点、英文配图。代码（注释、日志、错误信息）两种语言里一律英文。
- 不在正文贴完整 YAML 或 `for` 循环 —— 清单以真实文件放在 `docs/public/demos/` 下，批量操作封装成脚本。
- 局部修改优先最小范围替换，不整文件重写。完成后回复格式：`路径 —— 变更点`（一句话）。

## Demos（`docs/public/demos/`）

随站点分发的可运行清单与脚本（按系列组织，参考 `kind/`）：

- 场景目录（如 `installation/single-node/`）下 `yaml/` 与 `scripts/` 同级；应用代码在 `app/`，部署清单在 `app/deploy/`；不建 `shared/` —— 同一清单被多场景使用时各放一份。
- YAML 模板保留 `${VAR}` 占位符，由 `yaml/render-config.sh` 渲染为 `*.local.yaml`（不入库）。`.gitignore` 中的规则是 kind 专属的（`docs/public/demos/kind/installation/**/yaml/*.local.yaml`），**其他系列新增渲染脚本时须同步扩展**。
- 渲染 / 部署脚本要有明确操作参数（`apply` / `remove`）和环境变量覆盖，文档写清默认值与清理边界；多文档 YAML 用 `---` 分隔，顺序与创建依赖一致。
- `docs/public/demos/kafka/` 是可运行的 Go / cobra 项目，自带 `Makefile`（集群与验证目标），不只是代码片段。

## CI / 部署

- push 到 `master` 触发 `.github/workflows/deploy.yml`：`pnpm/action-setup`（版本取自 `packageManager`，**不要**在 workflow 里内联 pnpm 版本，会冲突）→ Node 22 → `pnpm install --frozen-lockfile` → `pnpm build` → 发布 `docs/.vitepress/dist` 到 `gh-pages`。
- `--frozen-lockfile` 意味着锁文件不一致会挂 CI；依赖变更时显式重新生成 `pnpm-lock.yaml`。
