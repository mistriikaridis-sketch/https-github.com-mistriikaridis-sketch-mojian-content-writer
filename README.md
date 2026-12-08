# 模荐内容写手 Skill 包

用途：模荐内容写手起稿 skill，外加团队图文生产 SOP 与口径参考文件的备份，方便整体上传到 GitHub 存档或共享。

## 目录结构

```text
mojian-content-writer-skill/
├── README.md                                    本说明
├── WORKFLOW.md                                  写手单篇流程与职责边界
├── .gitignore
├── .cursor/
│   └── skills/
│       └── mojian-content-writer/
│           └── SKILL.md                         模荐内容写手起稿 skill
└── docs/
    ├── SOP-MJ-CNT-001-图文生产作业指导书.md     团队全流程 SOP（V1.1，草案待 Mateo 确认）
    ├── mojian-verified-copy-2026-12-03.md       已核实口径 2026-12-03 快照（可能过期）
    └── 口径-评测与智能调度-2026-12-04.md        评测与智能路由（燧元）口径 2026-12-04 快照
```

## 怎么用

1. 在 Grok Bot 或 Cursor 里加载 skill：把 `.cursor/skills/mojian-content-writer/` 整个目录放到项目的 `.cursor/skills/` 下（Grok Bot 侧放到对应的 skills 目录），即可按 skill 名 `mojian-content-writer` 调用。
2. 收到选题后再起稿，一次只写一篇。
3. 写前先向商业化运营战略官要本题已核实的业务口径。`docs/` 里的两份口径只是当时的快照，**可能过期**，一律以战略官当日核实为准。
4. 交稿包六项一次交齐，交内容总控过质量门 1。单篇流程和岗位分工见 `WORKFLOW.md`。

## 包里不放什么

- 不含任何成稿、草稿或版本稿（v2–v11 等工作稿都留在原工作目录）；
- 不含公众号封面、小红书图文等大图；
- 不含任何凭据、密钥、登录信息。

## 红线摘要

- 不编造：不虚构亲测、客户、账单、对话或效果数字；调不到就标「未取到」。
- 不发布：写手只交文稿，放行归内容总控，发布归 Mateo。
- 不把未上线能力写成已上线：评测与智能路由（燧元）只能写成下一层方向，目前还不能点开用；不写未核的降本百分比、SLA、客户名或标杆案例。

