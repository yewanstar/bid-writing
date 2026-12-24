![标书编制 · Bid Writing](docs/cover.png)

[English](docs/english.md) · [条款](references/requirements.md) · [图例](examples/README.md) · [上手](#开始使用) · [SKILL.md](SKILL.md)

# 招标条款有没有漏答？

把招标文件、产品资料和最新的 Word 底稿放在一起，逐项核对**哪条没答，哪句承诺超出了现有依据**。需要续写时，助手会沿用原稿的标题编号和版式，只改指定章节，另存新稿。

## 能查看记录，就能配置阈值吗？

> **虚构条款 3.2**　平台应支持查看告警记录，并允许管理员配置告警阈值。

假设手册第 4 页只展示了告警列表。此时若直接写“平台支持告警管理”，两个动作就混在了一起。

| 要求 | 依据 | 结论 |
| --- | --- | --- |
| 查看告警记录 | 手册第 4 页有记录列表 | 可描述已展示的查看操作 |
| 管理员配置阈值 | 只有列表截图 | 缺少角色权限和配置依据，不能据此承诺 |

**可以写进正文的部分**　平台支持查看告警记录。用户打开告警列表后，可逐条查看已有记录。

**留在同版内部说明里的问题**　请核对管理员能否修改阈值，并补充配置界面或操作手册。第 3.2 条仍有一项未核实。

如果招标文件要求提交偏离表，已确认的实际偏离仍须按规定填写。内部说明不能代替正式响应。

## 开始使用

在 Codex 项目目录里运行下面的 [Skills CLI](https://github.com/vercel-labs/skills) 命令（Node.js 22.20+）。其他助手可以直接读完整仓库里的 [SKILL.md](SKILL.md)，再按示例描述任务。

```sh
npx skills add yewanstar/bid-writing -a codex
```

**只检查，不改稿。** 附上招标文件、适用标段、最新底稿和产品资料。

```text
用 $bid-writing 审查第二标段技术响应。
不改原稿。
逐项列出原文和位置、响应章节、产品依据。
标出漏答的动作和被扩大的承诺。
检查表格和正文中互相矛盾的数字。
```

**在现有 Word 上续写。** 把示例章号换成底稿中的实际位置。

```text
用 $bid-writing 只补写第 4.2 节。
保留标题编号、字体、截图和其他章节。
按招标顺序写清每项怎么实现、如何核验。
另存新稿。
待补证明放进同版《内部说明.txt》。
按招标规定保留正式声明和偏离。
```

## 图里也要答到例外情况

![需求管理流程，评审未通过返回分析澄清，测试未通过进入问题修复](examples/images/需求管理流程.png)

只画顺利通过的步骤，读者就看不到问题由谁处理、从哪里重新开始。[这份流程图案例](examples/README.md)给出了两条不同的返回路径，并附一段可以对照的实施文字。

[材料准备](references/usage.md) · [底稿排版](references/layout.md) · [图示检查](references/diagram-quality.md) · [工具和公开范围](PORTABILITY.md)

有指定投标格式时，以招标文件和项目模板为准。准备自己的底稿和证明材料，并确保助手能读写 Word。核对实际分页和版式需要 WPS。

---

**Yewanstar**　[旅行网站](https://github.com/yewanstar/travel-site-kit) · [客户汇报](https://github.com/yewanstar/client-ppt-workflow) · [PPT 还原](https://github.com/yewanstar/ppt-image-hybrid-rebuild) · **标书编制** · [文档检索](https://github.com/yewanstar/read-local-documents) · [阅读室](https://github.com/yewanstar/reading-journal-workflow)
