## 改了什么

<!-- 一句话说明 -->

## 来源

<!-- 每条新增事实对应的官方链接;新增来源请确认已加入 scripts/sources.json 并跑过 fetch -->

- [ ] 新增/修改的事实都有官方来源
- [ ] 新来源已加入 `scripts/sources.json` 并执行 `python3 scripts/fetch_sources.py --only <id>`
- [ ] 已核对 `sources/MANIFEST.json` 中的 `served_title`,确认抓到的是正文而非门户首页
- [ ] `sources/raw/` 与 `sources/text/` 的归档产物已一并提交

## 校验

- [ ] 本地 `python3 scripts/validate.py` 全绿
- [ ] 日期为 `YYYY-MM-DD`,且区分了**发布日**与**施行日**
- [ ] 征求意见稿已标 `status: draft_for_comment`,未当作已生效标准引用
- [ ] 口径冲突已并列标注(`verification: disputed` + `conflict_note`),未私自二选一

## 说明

<!-- 需要评审注意的地方,或本次未解决的遗留问题 -->
