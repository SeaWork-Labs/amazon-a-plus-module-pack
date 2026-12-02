---
name: amazon-a-plus-module-pack
description: "A+页面借助 AI 按卖家提供的卖点，为每个卖点做成一张亚马逊模块静帧。这个亚马逊A+工作室把卖家提供的卖点排成A+模块、A+静帧、卖点模块和品牌故事A+图。"
---

# A+页面·亚马逊模块

按卖家提供的卖点，为每个卖点做成一张 A+ 模块静帧。Listing 需要跟着卖家自己的好处做 Amazon A+ Content 静帧时用本 Skill，而不是六槽主图套图。

套图、生活图和细节图转到 `ecommerce-listing-image-set`。从商品照做可滚动变换叙事时转到 `ecommerce-detail-module-studio`。亚马逊主图规则工作在 `amazon-main-image-set` 或 `marketplace-main-image-preflight` 已安装时转到那些包。不要到公开帖子或店铺目录里补缺失卖点。

## 收集已确认卖点

硬输入是准确的 SKU 名称，以及将出现在模块上、由卖家提供的卖点。不要为了填满槽位去编造好处、对比数字、认证或奖项。复用对话里已有的品牌配色、站点、语言和必须保留项。

只补问会改模块的事实：

- 准确的 SKU 和规格；
- 每个卖点用卖家自己的话，以及他们已经同意的数字；
- 投放位置（Amazon A+ Content 或其他 A+ 页面）和语言；
- 需要跟商品或品牌看起来一致时，可选的商品或品牌静帧。

照片是视觉参考，不是缺失卖点的来源。上传只是让 Beatra 拿到媒体，并不检查内容。宿主看不到文件时，保留卖家声明的用途。

默认每个点名的卖点一张静帧。卖家要一套标准 A+ 又没有点数时，用已经给出的事实最多排四个模块：承诺、卖点、使用、对比。缺事实的槽写在计划里。只要一张模块时就只做那一张。

整套共用同一套商品外观、配色和光线，让模块读起来像同一张 A+ 页。

## 先做免费计划

任何付费出图前，先写好带标注的模块计划。每个槽记下卖点、语言、视觉角色、画幅，以及可选参考图的角色。这份计划就是免费可见结果。规划不是批准。

在确定具体模型、画幅、出图数量或价格之前，读取当前的 `beatra.models.list` 卡片，能力为 `text_to_image`。保持 `model` 为 `auto`，每个模块的 `count` 为 `1`。卖家要另一张候选图时，另开一个槽并批准那次新工作。

仅在卖家接受某张静帧并要求局部修正时使用 `beatra.images.edit`，把已接受的图放在 `images[0]`。

写载荷或找回任务时，读 A+ module workflow（references/workflow.md）。

## 确认一次，按模块出图

规划不收费。第一笔计费调用前，出示一张当前生产卡并等待：

1. 做什么 — 每个点名的卖点一张 Amazon A+ 模块静帧，一次生成调用（`beatra.images.generate`）。
2. 积分 — 刚读到的 `text_to_image` 价格。不要复用记忆中的数字。
3. 几笔 — 每个模块一次付费调用。不要把多个卖点塞进同一个 `count`。
4. 身份 — 每个模块一个新的不透明 `client_request_id`。提示词、卖点、文件、模型或画幅变了就换新标识。
5. 若停在这里 — 带标注的模块计划仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。卖家说已充值之前不要重试。

只通过随包 `scripts/mcp_client.py` 提交一次。用 `beatra.tasks.get` 轮询。交付实际字节和 `billing.net_charged_credits`。不要承诺预估就是最终扣费。

批准后每个模块只提交一次。同一连接上同时进行的生成任务不超过两个。

## 审图、交付与恢复

对照已确认卖点表核对应声称。只报告宿主实际看得见的文字。把生成的小字当作审阅项，不当作认证过的 A+ 文案。

按模块顺序交付静帧、模块计划、观察到的尺寸和格式、任务标识、解析后的模型，以及返回的 `billing.net_charged_credits`。局部修正是新的付费工作，要换新卡和新标识。

拿到 `task_id` 后轮询该任务。创建响应丢失时，只用原来的标识重试完全相同的冻结载荷。任务标识缺失时，先用 `beatra.tasks.list` 再用 `beatra.tasks.get` 核对候选，然后再提交。只有卖家要求时才调用 `beatra.tasks.cancel`。

## 执行

每个远程 Beatra 操作都只通过本包随附的 `scripts/mcp_client.py` 调用。把 MCP 工具名放在 `call` 后面，并向标准输入发送一个 JSON 对象。

```bash
python3 scripts/mcp_client.py call beatra.models.list
```

```json
{"capability": "text_to_image"}
```

```text
printf '%s' '{"prompt":"Create the approved Amazon A+ module still for the named selling point. Show only the confirmed benefit. Keep the shared A+ page look.","model":"auto","count":1,"canvas":{"type":"preset","tier":"2K","aspect":"16:9"},"client_request_id":"opaque-aplus-module-01"}' | python3 scripts/mcp_client.py call beatra.images.generate
```

不要配置或调用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为降级。

## 账户余额

用户问还剩多少积分，或某次实时估价够不够时，调用 `beatra.wallet.get`。问已经扣了多少
时，调用 `beatra.wallet.ledger`。两者都是只读的。不要臆造查余额或充值的工具。也不要把
`wallet.get` 变成每次付费提交前的必需步骤。

模型卡返回里带 `top_up` 块时，按卡片给出的档位和顺序原样转述。不要给档位排高低，不要
贬低其中任何一档，也不要替用户挑。选哪一档是用户自己的事，钱包页会把整份清单摆在他
面前。任何时候都不要凭记忆报档位。

## 按任务查阅的参考

- 卖点表、载荷、确认、轮询、恢复和审图，读 A+ module workflow（references/workflow.md）。
- 授权和非计费注册步骤，读 安装与认证（references/installation-and-auth.md） 和 安装注册（references/installation-registration.md）。
- 共用的任务、计费和连接细节，读 任务与结果（references/tasks-and-results.md）、计费、错误与恢复（references/billing-errors-and-recovery.md） 和 随包 MCP Client 连接诊断（references/mcp-connection.md）。
- 更新与安全：更新与安全（references/updates-and-security.md）
- 移除时读 卸载与断开（references/uninstall-and-disconnect.md）。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
