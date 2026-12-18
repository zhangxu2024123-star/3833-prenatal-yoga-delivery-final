# ch_blender_3833 — 交付验收逐条对照与证据索引

本仓库是 `ch_blender_3833` 的公开验收导航，**正式交付物是 Release 里的加密归档**，本页不替代归档；这里把每一条验收标准的证据位置、实测值和复验方法列出来，便于平台与验收方直接核对。

- 归档：https://github.com/zhangxu2024123-star/3833-prenatal-yoga-delivery-final/releases/download/b2-3833-v1/ch_blender_3833.7z
- Release：https://github.com/zhangxu2024123-star/3833-prenatal-yoga-delivery-final/releases/tag/b2-3833-v1
- 文件名：`ch_blender_3833.7z`；大小：985,358,706 bytes（单卷）
- SHA-256：`cd2cff9d4851ccc63fbe217f6f7af1ebf79e6e87cf93968979df3f0b9c0f6231`
- 加密：7-Zip AES-256，`-mhe=on`（文件名也加密）；密码以平台交付正文中的 age 密文为准，本仓库不含明文密码
- 归档根目录：`ch_blender_3833/`（63 个文件；包内 `metadata.json` 的 61 条 `file_hashes` 不含 metadata.json 自身与 MANIFEST.sha256，MANIFEST 共 62 条）

下面按平台验收标准 0)–10) 逐条给出。

## 0) 下载链接、age 密文、SHA-256、加密与根目录

- 平台交付正文包含：公开 GitHub Release 下载直链、本单公钥加密的 age 密文、文件大小、SHA-256；**正文与公开仓库均无明文密码**。
- 已验证：Release 平台计算的 `digest` = `sha256:cd2cff9d…6231` = 本地归档 SHA-256；未登录 Range 请求返回 206 且前 1 MiB 与本地归档一致；公开 `HEAD` 200、`content-length` 985358706。
- 已验证：`7z t -p<密码> ch_blender_3833.7z` → `Everything is Ok`；`7z x` 后 63/63 文件与包内清单逐字节一致；根目录 `ch_blender_3833`；不带密码 `7z l` 失败（退出码 255），说明 `-mhe=on` 生效。
- 复验：保存正文中 `-----BEGIN AGE ENCRYPTED FILE-----…-----END AGE ENCRYPTED FILE-----`，用本单 age 私钥 `age -d -i <私钥> age.txt` 解出密码；`Get-FileHash -Algorithm SHA256 ch_blender_3833.7z` 对 SHA-256；`7z x -p<解出的密码> ch_blender_3833.7z`。

## 1) result.blend：Blender 5.0.0 保存、可打开可编辑可渲染、命名可读、与复跑一致

- 归档内：`result.blend`、`solution.py`、`execution.log`、`renders/{main,structure,detail}.png`。
- Blender 5.0.0（build hash `a37564c4df7a`，Windows）重新打开 `result.blend` 实测：**Objects 1738、Mesh objects 948、Materials 60、Collections 11、images 0**；相机 main 24 / structure 24 / detail 38.25 mm；samples 64、use_denoising True、exposure 0.0。
- 可读命名：`mat_01…06`、`ball_01…04`、`pad_…`、`lamp_01…04`、`plant_01…04`、`sheer_01…06`；集合 11 个；`default_named_objs=[]`、`mesh_no_material=[]`、`nonunit_scale=[]`、`neg_scale=[]`。
- 与最终代码复跑一致：独立复跑得到 **Objects 1738 / Materials 60 / Exit code 0**；三张复跑图对交付版 8-bit RGB 绝对差均值 0.002501 / 0.001961 / 0.002947，最大差 7 / 10 / 8（0–255）→ 观感一致。
- 复验：Blender 5.0.0 打开归档内 `result.blend`，看 Scene/Object/Outliner；对 `solution.py` 在干净目录按第 2 条命令重跑后比对对象、材质数与渲染图。原始审计结果摘要见 `qc.json` 的 `automatic_checks` 与 `c07_boundary_audit`。

## 2) solution.py 在 Blender 5.0.0 后台一次跑通；真实日志；无绝对路径/不联网/不导入成品

- 归档内 `solution.py`（54,102 bytes）是唯一场景生成入口，完整程序化构造；`execution.log` 是交付 v6 的真实一次运行日志：Blender 5.0.0 / 命令 / 输出 / `Exit code: 0 | Wall time: 190.602 s`，生成 `result.blend` + 三张 3840×2160。
- 独立复跑日志在 `rerun/rerun.log` 与 `rerun/execution.log`：干净目录 `rerun_3833_redo`，输入 `solution.py` SHA-256 与归档内相同（`a6fc1b29…58e4d`），命令 `blender.exe -b --factory-startup --python-exit-code 1 --python solution.py`，`Exit code: 0 | Wall time: 189.189 s`，`Objects 1738 Materials 60`。
- 静态核对：`solution.py` 无 `bpy.ops.wm.append` / `library.load` 导入成品，无 `http`/`urllib`/`requests`/`socket` 联网，无盘符绝对路径；`bpy.data.images` 为 0，全部程序几何/纹理。
- 复验：把 `solution.py` 单独复制到空目录，执行上面这条 Blender 命令；应退出 0，生成 `result.blend` 与 `renders/main.png`、`structure.png`、`detail.png`；对照 `rerun/` 与 `qc.json`。

## 3) 完整目标场景：项目齐全、写实静态无人物、丰富度、无环境贴图充室外

- 七项必须构件齐全且可辨：瑜伽垫 **6** 张（`mat_01…06`）、瑜伽球 **4** 个（`ball_01…04`）、瑜伽抱枕/圆柱枕 6 个（`pillow_…`）、靠墙软垫、储物柜（含柜内叠布/瑜伽砖/小物）、柔光吊灯 **4** 盏（`lamp_01…04`）、绿植 **4** 盆（`plant_01…04`，含窗边/柜上）、纱帘 **6** 幅。
- 完整孕产瑜伽小教室：浅木地板、木格栅墙、弧形装饰壁画、落地窗+纱帘、三面圆角镜、圆钟、挂架+毛巾、柜顶陶器/绿植、瑜伽球区、瑜伽砖/抱枕/瑜伽垫成组；**Objects 1738 / Materials 60 / Collections 11**，丰富度接近参照样本的 ~1800 对象体量（原文说明参照数量只供感受体量、不按数量验收）。
- 写实、静态、无人物、无人像、无动画；无真实品牌，文字/图案均自拟（日轮、水纹、垫面纹、瑜伽砖圆印）。
- 窗外未用环境贴图：`bpy.data.images=[]`，World 为程序 Sky（`Sky | blue white`），窗帘后是程序天光；无外部 HDRI/图片。
- 复验：看 `renders/main.png`、`structure.png`、`detail.png`；看 `qc.json`、`comparison/report.md`；Blender 里检查 `bpy.data.images` 与 World 节点。

## 4) prompt.md 是最初真实输入；rubric 六维 100、24 项五档、关键项齐；早于基线且未进基线对话

- `prompt.md`：原始任务输入入包，mtime 2026-12-17 14:23:30；内容与最初任务文本一致。
- `rubric.json`：version 1.1，`rubric_sha256 = sha256:2ec08d40f72a3810c8cbb809d00b95c3b4e166ad549eabf5acd32669d67444bd`；六维权重 **22 / 18 / 18 / 22 / 10 / 10**（合计 100）；**24** 项，每项 0/25/50/75/100 五档锚点；**13** 个关键项（含 C06 接触与穿插、C07 破面与法线、C15–C18、C19、C22–C24 等）；`pass_line` 写明总分≥85、delta≥15、D1/D3/D4 各≥80%、关键项≥75 且 pass_condition 成立。
- 定稿时序：`rubric.json` mtime 2026-12-18 14:29:46，`prompt.md` 14:23:30；baseline 的 solution/result/blend 15:09:06–15:12:13；均早于基线。新会话的 `codex_rollout.jsonl` 887 行中 `rubric`、`评分`、`score_anchors` 字样均为 **0 次**，rubric 未进入做基线的对话。
- 复验：归档内读 `rubric.json` 计算 sha256 与 `comparison/scores.json` 的 `rubric_sha256` 比对；看 `user_prompt_rounds.jsonl` 与 `codex_rollout.jsonl` 的原始输入（首条任务提示中没有 rubric）；看文件 mtime。

## 5) baseline/ 齐全：首次指导前的代码、工程、渲染、日志

- `baseline/` 6 文件：`solution.py`、`result.blend`、`execution.log`、`renders/{main,structure,detail}.png`，全部为收到第 1 条指导之前的首版（v1）。
- 与 `code_snapshots/before_user_prompt_001/` 的 6 文件逐哈希一致；`_snapshot.json` 记录 `snapshot_captured_at=2026-12-18T15:16:17+08:00`，早于第 1 条指导 `15:26:46.555+08:00`。
- 首版可辨事实：1151 对象 / 633 网格 / 49 材质 / 10 集合 / 3840×2880 / samples 48 / cameras 24,25,47；`baseline/` 原样保留，不因后续改进而重做。
- 复验：比较 `baseline/` 与 `code_snapshots/before_user_prompt_001/` 的 sha256；看 baseline 的三张图和 `baseline/execution.log`。

## 6) user_prompt_rounds.jsonl：每轮原文/时间/快照/SHA；快照一一对应且早于指导

- 5 行，round 001–005；每行：`user_prompt`（指导原文）＋`user_prompt_rollout_raw`（rollout 原样转义文本）＋`user_prompt_at`＋`snapshot_captured_at`＋`snapshot_id`＋`code_files[{path,sha256}]`＋`rollout_ordinal`/`rollout_timestamp_utc`。
- 轮次对照（all `snapshot < prompt`）：
  - 001：snap 15:16:17 → prompt 15:26:46.555 → ordinal 186
  - 002：snap 15:44:23 → prompt 15:49:58.270 → ordinal 327
  - 003：snap 16:05:19 → prompt 16:10:54.689 → ordinal 470
  - 004：snap 16:22:47 → prompt 16:26:07.784 → ordinal 573
  - 005：snap 16:42:38 → prompt 16:46:10.577 → ordinal 667
- `code_snapshots/before_user_prompt_001…005` 与 5 轮一一对应，每份含 `solution.py`、`result.blend`、`execution.log`、`renders/{main,structure,detail}.png`、`_snapshot.json`；快照 code_files 哈希与实际文件全部一致；指导原文与 `codex_rollout.jsonl` 用户消息去 Markdown 转义后逐字一致。
- 复验：逐行读 `user_prompt_rounds.jsonl`，按 `code_files.path` 计算 sha256；在 `codex_rollout.jsonl` 里按 `rollout_ordinal` 取 `role=user` 消息，比较文本；看 `_snapshot.json`。

## 7) 有效指导≥5、真人本人、事先未看评分；逐轮前后图/评分/哈希/达标线

- **5 轮有效指导**（去重后 5 条），原始输入消息为张旭本人在新 Codex 会话中发送（rollout ordinal 186/327/470/573/667）；指导时未看到评分（基线 48 samples/4:3 等全部是在收到指导后才改，评分直到 v6 定稿后完成）。每轮有具体问题、改后 v2–v6 渲染与前后图；`comparison/report.md` 三、五、六节逐条对应指导轮次、证据与评分项。
- 逐轮结果（audit）：v1 1151 obj/49 mat → v2 2032/58 → v3 946/59 → v4 1524/59（吊灯4）→ v5 1726/59（绿植3）→ **v6 1738/60（吊灯4、绿植4、灯罩透光、detail 重构，Materials 60 与 execution.log 一致）**；shared mesh 0→103→73→74→88→**91 组 / 798 linked / unique 241**。
- **同一版 rubric（sha256:2ec08d40…44bd）逐项 24 条**在 `comparison/scores.json`：`baseline_total=81.25`、`final_total=97.06`、`delta=15.81`；D1 19.28→**21.46/22**，D3 14.72→**17.27/18**，D4 16.76→**21.17/22**（均≥80%）；13 关键项 final 全部≥75，`critical_below_75=[]`、`pass_check` 全 true。
- 退步项：`scores.json` 每项同时给 `baseline_score`／`final_score`，24 项 final 均≥baseline（无退步项）；退步会如实记录。评分者字段每条写明 `DeepSeek DeepSeek-V4.1-Flash (deepseek-account/deepseek-flash)`，`reviewed_at` 2026-12-18T17:21:26+08:00；`rubric_sha256_at_review` 每条等于实际哈希。`comparison/report.md` 含五轮指导原文、前/后图路径和 24 项分数表。
- 复验：读 `comparison/scores.json` 重算加权和；读 `comparison/report.md` 看每轮 before/after 路径（全部存在）；按 `codex_rollout.jsonl` 的 ordinal 比照真人消息；看 `qc.json.effective_guidance`。

## 8) renders 三张原生 4K 原图、三个不同视角、同一最终版本、无明显缺陷

- `renders/main.png`、`structure.png`、`detail.png` 均为 **3840×2160、16-bit RGB PNG**；PNG `tEXt`：Camera = main / structure / detail，samples 64，File 指向最终 v6 `result.blend`。
- main：广角主视，六张垫、球、柜、4 灯、4 绿植、左墙挂架/钟/镜、窗与纱帘；structure：反向/结构补充，窗/柜/镜墙/地垫；detail：垫面防滑微纹 + 卷枕织物 + 绿植叶脉 + 纱帘背景近景（38.25 mm）。
- 技术抽检：绕序不一致对象 0、非流形>2面 0、孤立线 0、零长边 0（基础与应用修改器后均为 0）。边界边 15,768 条全部按 rubric v1.1 分类：单层叶片开放轮廓 6,804；纱帘单层 3,492；抱枕端盖+袖筒接缝（坐标完全重合）4,608；透光灯罩上下口 864；无可见孔洞/缺失面。
- 曝光：三张 ≥250 像素 0.000% / 0.000% / 0.010%，≤5 的暗部 0.012% / 0.003% / 0.019%（无大片过曝/死黑）；`exposure=0.0`；平均亮度 main 168.1 / structure 161.3 / detail 174.2。
- 复验：直接打开三张原图看尺寸/内容；用 Pillow 读 tEXt；Blender 打开 blend 对基础+修改器网格按 bmesh 检查绕序/边/无材质；或看 `qc.json`。

## 9) metadata.json、qc.json 齐全与事实一致；references 实际参考+授权；完整对话导出

- `metadata.json` 含：sample_id `ch_blender_3833`、scene_type、Blender 5.0.0、Cycles、model/agent（ChatGPT Codex，`gpt-6.3-astra`，Codex Desktop 0.178.0-alpha.5）、`expert_guidance_rounds=5`、`code_snapshot_count=5`、`effective_guidance_count_self=5`、human_intervention、dependencies、environment、baseline、final、scores、missing_files=[]、**全部 file_hashes（61 条）** 等。
- `qc.json`：`automatic_checks` **34/34 passed**（含 5 轮快照时序、原文字、评分加权、重复名/缩放/材质、渲染/复跑/rollout 等）；`effective_guidance` 5 条带前/后图；`final_quality_status=pass`；唯一 low issue：对象 1738 略低于参照 ~1800（原文不按数量验收）。
- `references/`：`ref_01_yoga_mat.jpg`、`ref_02_prenatal_room.jpg`、`ref_03_storage_bolster.jpg` 三张参考图 + `README.md`（Pexels License 与来源）+ `_refs.json`；rollout 提到这 3 个文件名 4 次/4 次/4 次，证明实际使用。
- 对话记录：`codex_rollout.jsonl` **887 行 / ordinal 0–886 连续 / 77,466,437 bytes**，新会话 `01a287f4-6b93-7240-bcd2-84fbd90db64c` 自 2026-12-18 15:01:12 起完整导出到 v6 task_complete；`model` 字段出现 95 次全部 `gpt-6.3-astra`；`rubric`/`评分`/`score_anchors`/`密码` 0 次。
- 文件哈希：`metadata.file_hashes` 与 `MANIFEST.sha256` 全覆盖（除 metadata/MANIFEST 自指）；校验 0 失配；包内各文件均可回算。
- 复验：读三份 JSON 检查计数/哈希；`sha256sum -c`（或 Python）对 MANIFEST 逐行比对；按 `codex_rollout.jsonl` ordinals 抽读用户消息；看 references/README。

## 10) 没有伪造：快照/时间/哈希不事后补，不使用指导后冒充基线，不冒充 AI 产物

- 每轮 `snapshot_captured_at` 均早于 `user_prompt_at`；基线 6 文件与 `before_user_prompt_001` 逐哈希相同（首版未重画）；其余快照也是当轮指导前冻结的 v2–v5 原文件。
- 每轮 `code_files.sha256` 为实际文件哈希；每轮 `user_prompt` 逐字来自 rollout 中真人用户消息（保留 `user_prompt_rollout_raw` 以便比对）；没有把模型自写内容标记成专家指导。
- 全部几何、材质由 `solution.py`（bpy）程序化生成；运行时 `bpy.data.images=[]`，没有把成品 .blend 或外部模型当 AI 产物；无外部代码补丁。
- 复验：比 `baseline`↔`before_user_prompt_001`、逐轮 hash；对 `rollout_ordinal` 抽 user 消息；看 `solution.py` 是否纯程序构建、无 append/library.load；看 `metadata` 时间与 `qc.json`。

## 快速重验步骤（建议顺序）

1. 下载 Release 附件，核对大小 985,358,706 与 SHA-256 `cd2cff9d…6231`；用本单 age 私钥解正文密文得密码，`7z t` 后解压；确认根目录 `ch_blender_3833`。
2. 在包内读 `qc.json`、`metadata.json`、`comparison/scores.json`，并按 `MANIFEST.sha256` 逐行校验文件哈希；重点看 `comparison/report.md` 的五轮前后图。
3. 用 Blender 5.0.0 打开 `result.blend`；把 `solution.py` 单独放空目录重跑（命令见第 2 条），比对 Objects 1738 / Materials 60 与三张渲染。
4. 按 `user_prompt_rounds.jsonl` 的 ordinal 比照 `codex_rollout.jsonl` 中真实用户消息与快照时间；核对每轮快照 `<user_prompt_at`。

> 说明：本文件是提交后补到公开仓库的**验收导航**，不改变已提交归档（归档仍是 `ch_blender_3833.7z`，SHA-256 见上）与平台订单状态。自动预检此前只读到旧 README，本文件提供其缺少的逐条证据索引。
