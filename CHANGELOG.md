# Changelog / 变更记录

本文件遵循 Keep a Changelog 约定，版本号采用 Semantic Versioning。
This document follows the Keep a Changelog format; versioning adheres to Semantic Versioning.

## [0.1.0] - 2026-12-04 (Asia/Shanghai)

### Added / 新增

- 初始课题仓库：温和条件氮气活化与人工固氮合成氨化学（化学，诺贝尔轨道候选）。
- Initial topic repository: mild-condition dinitrogen activation and artificial nitrogen fixation to ammonia (Chemistry, Nobel-track candidate).
- 中英双语 README（`README.md` / `README.en.md`），章节逐条对齐。
- Bilingual Chinese/English READMEs (`README.md` / `README.en.md`) with section-by-section alignment.
- Lean 4 开放命题 stub：`Topic.lean`，namespace `NobelDaily`，`sorry` 标记开放目标，未完成证明。
- Lean 4 open-proposition stub: `Topic.lean`, namespace `NobelDaily`, `sorry` marks an open goal; proof not completed.
- Lake 工程配置 `lakefile.toml`、工具链 `lean-toolchain`、`.gitignore`。
- Lake project config `lakefile.toml`, toolchain `lean-toolchain`, `.gitignore`.

### Notes / 说明

- “有望获奖”仅为选题判断，不构成获奖预测；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过。
- The “candidate” framing is a topic selection only, not a prize prediction; the cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not guaranteed to pass.
