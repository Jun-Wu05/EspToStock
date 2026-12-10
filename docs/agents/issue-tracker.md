# 问题跟踪：GitHub

本仓库的问题（issue）和需求说明（spec）都记录在 GitHub Issues 里，所有操作都用 `gh` 命令行。

## 约定

- **新建问题**：`gh issue create --title "..." --body "..."`。多行的正文用 heredoc 传入。
- **查看问题**：`gh issue view <编号> --comments`，用 `jq` 筛选评论，同时取出标签。
- **列出问题**：`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，再按需加 `--label`、`--state` 筛选。
- **发表评论**：`gh issue comment <编号> --body "..."`
- **添加或移除标签**：`gh issue edit <编号> --add-label "..."`，或 `--remove-label "..."`
- **关闭问题**：`gh issue close <编号> --comment "..."`

用哪个仓库由 `git remote -v` 决定；在克隆目录里运行时，`gh` 会自动识别。

## 是否把外部 PR 当作需求来源

**PRs as a request surface: no.** 当前是“否”。如果这个仓库要把外部 PR 也当作需求来处理，把 `no` 改成 `yes`；`/triage` 会读取这个开关。

设为 `yes` 时，PR 走和问题相同的标签与状态，用 `gh pr` 的对应命令，下面几处不同会标注“针对 PR”：

- **查看 PR**：`gh pr view <编号> --comments`；看改动用 `gh pr diff <编号>`。
- **列出需要分拣的外部 PR**：`gh pr list --state open --json number,title,body,labels,author,authorAssociation,comments`，然后只保留 `authorAssociation` 为 `CONTRIBUTOR`、`FIRST_TIME_CONTRIBUTOR` 或 `NONE` 的条目，去掉 `OWNER`、`MEMBER`、`COLLABORATOR`。
- **评论、打标签、关闭**：`gh pr comment`、`gh pr edit --add-label` 或 `--remove-label`、`gh pr close`。

GitHub 的问题和 PR 共用一套编号，所以单写一个 `#42` 可能是两者中的任何一个：先用 `gh pr view 42`，不行再用 `gh issue view 42`。

## 当技能要求“发布到问题跟踪器”时

新建一个 GitHub issue。

## 当技能要求“获取相关工单”时

运行 `gh issue view <编号> --comments`。

## 路径导航（Wayfinding）操作

供 `/wayfinder` 使用。**地图**是一个 issue，**子工单**是挂在它下面的各个 issue。

- **地图**：一个带 `wayfinder:map` 标签的 issue，正文分 Notes、Decisions-so-far、Fog 三部分。用 `gh issue create --label wayfinder:map` 创建。
- **子工单**：用 GitHub 的子 issue 功能挂到地图上（通过 `gh api` 调子 issue 接口）。子 issue 功能不可用时，把子工单加进地图正文的任务列表，并在子工单正文开头写 `Part of #<地图编号>`。标签用 `wayfinder:<类型>`，类型是 `research`、`prototype`、`grilling` 或 `task`。工单被认领后，指派给推进它的开发者。
- **阻塞关系**：用 GitHub **原生的 issue 依赖**，它是唯一权威、并且在界面上可见的表示方式。添加一条“被阻塞”关系：`gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`。其中 `<blocker-db-id>` 是阻塞方的数字**数据库 id**，用 `gh api repos/<owner>/<repo>/issues/<n> --jq .id` 获取；不是 `#编号`，也不是 `node_id`。GitHub 用 `issue_dependencies_summary.blocked_by` 报告阻塞关系，只统计未关闭的阻塞方，并且实时生效。依赖功能不可用时，退回到在子工单正文开头写一行 `Blocked by: #<n>, #<n>`。所有阻塞方都关闭后，工单才算解除阻塞。
- **找出下一个可以做的工单**：列出地图下未关闭的子工单（`gh issue list --state open`，范围限定为地图的子 issue 或任务列表），去掉仍有未关闭阻塞方的（`issue_dependencies_summary.blocked_by > 0`，或 `Blocked by` 一行里还有未关闭的 issue），去掉已有指派人的，然后按地图顺序取第一个。
- **认领**：`gh issue edit <n> --add-assignee @me`。这是会话里的第一个写操作。
- **解决**：先 `gh issue comment <n> --body "<答案>"`，再 `gh issue close <n>`，最后在地图的 Decisions-so-far 里追加一条上下文指引（gist 和链接）。
