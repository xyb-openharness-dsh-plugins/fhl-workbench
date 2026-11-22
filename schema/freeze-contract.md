# freeze-contract · 迁移冻结账本

## 规则

- `0001_initial.sql` 冻结于 2026-11-22（M3 阶段建账；家族性噬血细胞淋巴组织细胞增生症 FHL 首次冻结数据模型，待晨审追认）。
- 结构变更只能新增 `000N_*.sql`；修改已冻结文件会被 check 拦下。
- 判读列 0：全库无 diagnosis / risk_level / activity_score / stage / 线序 / 疗效 / 复发评分列（scripts/check-schema-words.mjs 断言）。
- 派生值（高热持续天数、化疗周数、allo-HSCT 移植后天数）读时计算，不落库。

## sha256

| 文件 | sha256 | 冻结时点 |
| --- | --- | --- |
| schema/0001_initial.sql | `786835297e06c72bd41e706892e37e903b1e1f83591f28dae7aa4982eabaf628` | 2026-11-22 M3（FHL 首次冻结） |
| schema/0002_app_setting.sql | `b166bdfaac6882a47e38202195e96bf5144e5eeae3d3c169e468ece140ed9db8` | 2026-11-22 M3（FHL 首次冻结） |
