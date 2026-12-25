> 历史 CLI 参考，不是 Muse 操作步骤。以根目录 SYSTEM_PROMPT.md 为准：默认单人口播，不自动合成；本包没有实现模块或运行依赖，所列命令不能直接运行。LOCAL_STATE.json 仅为本地自建状态文件的占位名称，本包不含该文件。

# dot 学习工具使用说明（学习教练专用）

原工具说明（导出净化副本）。所有工具都放在 `./` 下的新增文件夹里，统一入口是 `bin/dot`：

```bash
D=./bin/dot
$D <kb|srs|path|qbank|memory|audio|apply-patch> ...
```

`bin/dot` 优先使用本地 `.venv/` 并开启离线模式；本包不含运行依赖或实现模块，不能据此声称环境已配置。

## 不能违反的规则
1. **一次一题**：`qbank next` 每次只返回一道题；复习和新内容也都一次只做一步。
2. **S 等级只看真实作答**：所有工具都不改 S0 到 S3。复习排期、学习路径、题库、检索、播客都只是计划或材料。S 等级只能由学习教练依据学习者原话来判定。
3. **H 帮助等级照常记录**：H3、H4，或者答案已经泄露的作答，在排期里一律算「未通过」。播客和讲解一般记 H4。
4. **单写者**：工具**不写** LOCAL_STATE.json，只输出补丁（JSON）。学习教练审核以后，用 `apply-patch` 走一遍「核对版本 → 写入 → 读回 → 收据」。
5. 只新增文件，不删除，也不改协议文件。

## 0. 状态补丁：tools/apply_patch.py（只有学习教练能运行）
```bash
$D apply-patch <patch.json> --state ./LOCAL_STATE.json --writer 学习教练 [--dry-run] [--change "说明"]
```
- 补丁格式是 `dot-state-patch/1`，里面有 `base_revision` 和若干操作（`set`、`append`、`upsert`）。
- 执行流程：先拒绝不是学习教练的写者，再核对 revision（冲突时结果是 `not_applied`），然后在写之前再核对一次 sha256，把旧文件备份到 `.state_backups/`，原子写入，读回核对，最后在 `update_receipts` 里追加一条 upd-xxxx 收据，同时写一行到 `.state_receipts.jsonl`。
- 结果只有三种：applied、not_applied、unknown。
- 保护规则：不能改 revision、update_receipts、正式写者、S 和 H 的定义、evidence_rules。改 competencies 的 status 时，proposed_by 必须是学习教练，evidence 必须指向已经存在的 attempts（可以在同一个补丁里先 append 这次作答）。
- 什么时候用：每次会话收尾、确实有变化的时候。工具产出的补丁要先看一遍再应用，建议先加 `--dry-run` 跑一次。

## 1. 知识库检索：kb/
- 作用：本地全文检索（SQLite FTS5 + BM25，中英文都能搜），结果带出处。详见 kb/README.md。
- 命令：
  - `$D kb add <文件或目录> --course <课程> --unit <单元> --title ... --url ...`
  - `$D kb search "<查询>" --course <课程> --k 5 --format json`
  - `$D kb list`、`$D kb remove <doc_id>`、`$D kb stats`
- 什么时候用：
  - 收到新文章或课程资料，正文存进 materials/ 之后，马上 add。
  - 备课、出题、回答资料细节之前，先 search。
  - 讲解时说明出处。

## 2. 复习排期：srs/srs.py（FSRS-6）
- 作用：用 LOCAL_STATE.json 里的真实 attempts，为每个能力项重放出 FSRS 卡片，算出下一次复习日期。不另外存一套状态。
- 评分映射：
  - H3/H4、答案泄露（attempt.answer_leaked，或者题库里这道题已经是 leaked）、not_met、结果未知，都记 Again。
  - partial：H0/H1 记 Hard，H2 记 Again。
  - meets_criterion：H0 记 Good，H1/H2 记 Hard。
  - 结果先看 attempt.outcome（`meets_criterion`、`partial`、`not_met`）。没有这个字段时，根据 result 里的文字保守推断。所以**以后登记作答时请写上 outcome 和 max_help**，最好再写上 question_id 和 competency。
- 命令：
  - `$D srs due [--date YYYY-MM-DD]`：今天有哪些到期，同时列出 review_queue 里的条目。
  - `$D srs plan --out ./srs_patch.json`：生成补丁，只 upsert review_queue 的 planned_due 和 scheduler 依据，不碰 S 等级。
  - `$D srs explain comp-0001`：显示这个能力项的重放过程。
- 什么时候用：
  - 会话开头先跑 `srs due`，有到期项就先复习一道题。
  - 会话收尾登记完作答以后，跑 `srs plan`，再用 apply-patch 写入。
  - 要不要建每日复习提醒，先问用户。计划日期和实际完成日期分开记；过了计划日期，不代表已经忘了。

## 3. 课程学习路径：path/path.py
- 作用：
  - 按 `materials/<course>/<unit>/` 目录约定，或者按一篇知识库文章的「## N、」章节，生成 course_structure 草稿，包括单元、候选目标、先修、资料和知识库文档。
  - 草稿要学习教练审核以后才能转成补丁。
  - `next` 只根据先修单元对应能力项的 S 证据来判断该学哪一单元。
- 命令：
  - `$D path scan --course example-course [--prereq-mode sequential|none]`：草稿写到 `path/drafts/<course>.json`。
  - `$D path scan --course articles --from-kb-doc kb-example --prereq-mode none`
  - 先修可以在 `path/<course>.prereqs.json` 里覆盖，格式是 `{"lec03":{"prerequisites":["lec01"],"competencies":["comp-0005"]}}`。
  - 审核草稿：把 objectives 改成可以观察的任务，把 competencies 填成 comp-id，补上常见误区，然后填写 `review.approved_by = "学习教练"`。
  - `$D path patch path/drafts/<course>.json --out ./path_patch.json`：草稿没审核会被拒绝。
  - `$D path next --course <课程> [--gate S2|S1|S3] [--from-draft 草稿]`：先列出到期复习，再给出下一单元和各单元卡在哪里。
- 规则：课程关系图不是掌握图。读过、听过一讲，不算这一讲通过。没映射能力项的单元永远不算通过。
- 什么时候用：开始一门课（比如示例课程）时 scan，审核后写入；之后每次会话开头跑 `path next`，只加载当前这一讲和到期的复习内容。

## 4. 单题题库：qbank/qbank.py
- 作用：保存未泄露的变式任务，一题一个文件（`qbank/questions/q-xxxx.json`）。每道题记录状态（unused、shown、leaked，只能往前走，不能回退）、对应的能力项、variant_of、出处、标准、允许资源和答案要点（答案要点只给教练看）。
- 出题方式：工具不自行生成题目，需教练审核。
  1. `$D qbank pack --competency comp-0001 --course articles --query "..." --n 3`：生成「出题上下文包」，放在 `qbank/packs/*.md`，里面有知识库段落和出处、已观察到的误区、已有题目，以及要求的 JSON 格式。
  2. 学习教练读这个包，自己写题，存成 JSON。
  3. `$D qbank add <题目.json>`：会校验字段是否齐全、题面是否重复、variant_of 是否存在。
- 取题和标记：
  - `$D qbank next --competency comp-0001 --mode independent_assessment|learning [--mark-shown] [--with-key]`：**只返回一道**。independent_assessment 模式永远不会取 leaked 的题，默认也不取 shown 的题。
  - `$D qbank mark q-0001 shown|leaked --note "..."`、`$D qbank check q-0001 --mode independent_assessment`、`$D qbank list`、`$D qbank stats`
- 规则：
  - 把题念给学习者，就标 shown。
  - 念出答案要点或关键步骤，就标 leaked，这道题以后不能再用来做独立验收，排期里也算未通过。
  - 题库不打分，判定由学习教练对照学习者原话和 criteria 来做。
  - 登记作答时写上 `question_id`。
- 本导出包不含预写题目或试点题，使用新题前须审核。

## 5. 三层记忆视图：memory/memory.py（只读）
- 作用：从 LOCAL_STATE.json 和 sessions/ 现场生成，不另外存一套状态。
  - L1 当前会话和短期：焦点、下一步、未解决问题、最近一次会话、到期复习、最近的会话文件。
  - L2 画像和能力：学习设置、确认过的请求、能力项的 S 等级和证据、课程。
  - L3 长期：会话史、作答、误区、更正、材料、交接、最近的收据。
- 命令：`$D memory [--layer L1|L2|L3|all] [--format md|json] [--out 名字.md]`。`--out` 只会写到 memory/views/，文件里注明「派生视图，非权威」。
- 什么时候用：会话开头先读 L1；需要了解背景时读 L2；分析反复出现的误区，或者用户问自己的进度时，读 L3。视图不能编辑以后写回去。

## 6. 音频讲解：audio/podcast.py（双人播客，本地离线）
- 作用：把 A/B 双人剧本合成为 mp3 或 ogg，同时生成带时间戳的字幕稿 .txt。
  - 引擎是 Piper，原设计为本地运行；本包未附引擎，不作部署声明。
  - 声线：A = chaowen（男声，基频约 150Hz），B = huayan（女声，基频约 200 到 220Hz），另外还有 xiao_ya 可以用。
- 命令：
  - `$D audio template`：打印剧本模板。
  - `$D audio make audio/scripts/<剧本>.txt --name <名字> [--format mp3|ogg|both] [--speed 1.0] [--gap 0.45] [--voice-a chaowen --voice-b huayan]`
  - `$D audio voices`
- 剧本格式：每行以 `A：` 或 `B：` 开头，可以插入 `[停顿 1.0]`，`#` 开头的是注释。剧本放在 `audio/scripts/`，输出在 `audio/out/`。
- 什么时候用：用户要「像播客那样讲」的时候，学习教练先写双人剧本：A 讲解，B 代学习者提问、暴露常见误区，结尾只留一道题。合成以后把 mp3 作为附件发到聊天里。
- 单人口头讲解仍然可以直接用 当前平台 的语音消息，不需要这个工具。
- 登记：播客算一次讲解或接触，一般记 H4。听完不算掌握，要等学习者本人作答以后才评 S。
- 局限：中文模型读英文单词（比如 当前平台、AI）可能读不准，剧本里尽量写成中文或者逐个字母拼开。音质是普通 TTS 水平。

## 一次标准会话里工具的顺序
1. `memory --layer L1`，接着 `srs due`、`path next --course <课程>`：确认真实日期、上次停在哪、有没有到期复习。
2. 有到期复习，就用 `qbank next --mode independent_assessment --competency <id>` 取一道题。没有可用的题，就先 `qbank pack`，自己写题，再 `add`。
3. 学新内容时，用 `kb search` 找资料，讲解时说明出处。用户要播客，就用 `audio make`。
4. 学习者作答以后，学习教练对照标准给反馈，题目按情况标 shown 或 leaked。
5. 收尾时写一份补丁，内容包括 attempts（写上 outcome、max_help、question_id、competency）、必要的 S 变更（附 evidence）、session_history 和 next_action。然后跑 `srs plan`，再用 `apply-patch` 写入并读回核对。
