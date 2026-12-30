# GPT建议94 → G2 任务书 v0.9.2 落实对照 · 2026-12-30

## P1-2 三个执行缺口 → v0.9.2 落点

| GPT建议94 要求 | v0.9.2 落点 |
|---|---|
| 缺口一：路径比较成为实际执行逻辑（realpath-git-dir == 预期 git dir；realpath-common-dir == 预期 common dir；realpath-objects == 预期 objects；objects 位于专用仓库内部） | §2.3 命令序列 `g2_check_git_paths()`：计算 EXPECT_GITDIR/EXPECT_COMMONDIR/EXPECT_OBJDIR；读取 rev-parse 输出并 realpath；`if [ "$rg" != "$EXPECT_GITDIR" ]`/`rc`/`ro` 逐项实际比较并 `return 1`；`case "$ro" in "$G2_REPO"/*) ;; *) ... return 1;; esac`；函数失败外层 `exit 1` |
| 缺口二：alternates 检查发现异常时阻断；不输出文件内容 | §2.3 函数：`if [ -f "$alt" ] && [ -s "$alt" ]` → `echo "alternates=PRESENT_NONEMPTY" >> "$out"` + `return 1`（不 cat 内容）→ `exit 1` |
| 缺口三：realpath 失败、证据写入失败、checkout 后比较全部 fail-closed | §2.3 函数：每条 rev-parse/realpath 均 `|| { ... return 1; }`；证据重定向/追加 `|| { ... return 1; }`；checkout 后再调 `g2_check_git_paths` 写 after-checkout + `cmp -s after-init after-checkout || { ... exit 1; }` |
| 执行顺序：检查必须发生在 FETCH_BEFORE 快照和初始 fetch 之前 | §2.3 命令序列：init 后立即调用 `g2_check_git_paths ... after-init.txt || exit 1`，其后才 remote/config/fetch；§2.3 核验 ⑤ 明确 |
| checkout 后复核：重复全部检查并与 after-init 记录逐项比较，任何路径变化立即退出 | §2.3 命令序列步骤 4（重复调用 + `cmp -s`）+ §2.3 核验 ⑥ |
| 留证文件名固定 `02-checkout/git-path-check-after-init.txt` 与 `02-checkout/git-path-check-after-checkout.txt` | §2.3 命令序列逐字使用这两个文件；§2.3 核验 ⑦ + 保存项 |

## 保持不变（GPT建议94 已 PASS 项）

- P1-1 清理后逐项状态记录（每变量 unset/still-set，still-set exit 1）保持不变
- object 库基线、OID 集合差分、初始 fetch 零 blob、checkout 懒加载 OID 对照、`--no-auto-maintenance`、non-cone sparse checkout、literal pathspec、metadata 提取、三文件输入包、三类隔离、ZIP 内部成员检查、完整监督体系、allowlist 恢复复验 不变

---

*ZCode 主会话，2026-12-30；GPT建议94 落实对照。*
