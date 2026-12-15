# codeguard-skills 技能维护指南

## 1. 职责与边界

本库维护 Codeguard 质量门禁及语言配置。语言清单来自 references/languages.json。先改生成源，保留来源、发布和下游同步约束。

## 2. 技能命名

- 统一采用小写 ASCII 字母、数字和单个短横线，长度为 1–64 个字符。首尾用字母或数字，禁止连续短横线、宿主前缀和重复的技术前缀。
- 按语言、框架、产品或领域确定一个范围，再写技术或任务。仅在版本影响选用时单独分词，产品固有数字保留。组件用法省略 `-use`，能力用具体动作或职责表达，`patterns` 只用于模式。
- 使用 `codeguard` 或 `codeguard-<动作或语言>`，语言标识与生成器一致。
- 本库示例为 `codeguard-check`、`codeguard-fix`。

## 3. 目录与事实来源

以 `skills/<name>/SKILL.md` 为入口，目录名与 YAML 的 `name` 完全一致。根目录 `README.md` 与 `README.zh-CN.md` 描述对外用法。公开入口变更沿用 `openspec/`，先查现有规格和在途变更。

## 4. 内容与引用

- `description` 用一行说明适用任务和触发条件。入口少于 500 行，更严格的库内要求优先。长资料、示例和脚本分别放在本技能的 `references/`、`examples/`、`scripts/`。保留来源和许可。
- 技能应能单独安装。内部资源可用相对路径，跨技能禁止引用兄弟目录。挂载脚本按 `/mnt/skills/user/<name>/scripts/` 引用。需要交给本库其他技能时，写出真实标识和对应安装命令，例如 `npx skills add full-stack-skills/codeguard-skills --skill codeguard-check`。

## 5. 新增、改名与兼容

- 先对照本库及同一集合的技能名和触发场景，避免同名或重复职责。改名记录旧名到新名的映射，移动原目录并修改声明。
- 同步 `.claude-plugin/plugin.json` 中的技能路径，并更新现有索引、`agents/openai.yaml` 的显式调用、示例、脚本路径、测试及跨库引用。保留真实依赖名、命令、配置键、上游链接和历史归档。

## 6. 验证与交付

在库根目录运行 `python3 scripts/lint_skills.py`、`python3 scripts/generate_language_skills.py --check --format json`、`python3 scripts/generate_core_resources.py --check --format json`。核对名称唯一性、目录与声明、登记范围和引用，再验证受影响的示例。交付时列出名称变化、已做的验证和需下游迁移的调用。安装、提交与发布按授权执行。

### AGENTS.md

#### Scope

This repository contains portable Agent Skills only. It does not contain the executable Codeguard CLI, hooks, linters, or release pipeline.

#### Source of truth

- Skill content: `skills/<skill-name>/`
- Language capability snapshot: `references/languages.json`
- Generated language skills and manifest: `scripts/generate_language_skills.py`
- Generated core references/examples: `scripts/generate_core_resources.py`

Do not edit a generated language skill by hand unless the generator is updated in the same change. Core `SKILL.md` files are authored; their common references/examples are generated.

#### Quality gates

Before completion, run:

```bash
python3 scripts/lint_skills.py
python3 scripts/generate_language_skills.py --check --format json
python3 scripts/generate_core_resources.py --check --format json
```

Run TRACE evaluation for changed skills. CI also executes `scripts/trace_gate.py` with the evaluator pinned in `.github/workflows/lint.yml` and rejects any skill below 4.5. Keep every `SKILL.md` below 500 lines and use progressive disclosure for reference material.

#### Release and downstream synchronization

- Published `v*` tags are protected by an active GitHub tag ruleset and must never be moved or deleted.
- GitHub immutable releases are enabled for future releases.
- Publishing a release invokes `.github/workflows/dispatch-plugin-sync.yml`, which sends the immutable tag and peeled commit SHA to `full-stack-plugins/codeguard-plugin`.
- The dispatch workflow requires repository secret `SKILLS_SYNC_TOKEN`, scoped to Contents: write for the plugin repository only. Never use a broad personal token.

#### Cross-skill references

Never link to a sibling skill using `../`. Granular installs do not include siblings. Hand off by skill name and installation command:

```markdown
交给 **`codeguard-fix`** 技能。安装：`npx skills add full-stack-skills/codeguard-skills --skill codeguard-fix`。
```

#### Runtime synchronization

`references/languages.json` is a snapshot from the Codeguard plugin runtime registry, not an independently editable product contract. When the runtime changes:

1. update the snapshot from the released plugin source;
2. run the language generator with `--write`;
3. run all lint and TRACE gates;
4. record the source plugin version and commit in `references/source-provenance.json`;
5. release this package before updating the plugin vendor lock.

Do not claim a command is executable merely because a skill documents it. `planned` profiles remain non-executable until the runtime implements and tests their gates.
