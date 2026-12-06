# v0.8.9 更新

- 波次检测等待最长 10 分钟；暂停或超时后可重新检测并继续原小节点，不重复提交。
- 修复待确认波次重新检测入口隐藏的问题。
- Total package 暂时未渲染时等待恢复；持续失败时沿用查询刷新重试。
- 翻页前等待加载遮罩消失并重新检查按钮状态；检测过程中的短暂超时自动重查。

# WMS Wave Assistant v0.8.9

**v0.8.9 正式版。** Windows x64，中文 / English / Español。EXE 包含 Python 和 Chromium；桌面窗口需要 Edge WebView2 Runtime。EXE 尚未代码签名，Smart App Control 可能拦截；本次功能更新不解决签名问题。

## v0.8.8 更新

- Flex 勾选锁定爆品后，清空并禁用所有 Top-selling 释放区域及目标包裹数；锁定 Single 同理。
- 全选与快捷选择不能绕过互斥；取消锁定勾选后恢复可选，但不自动恢复之前的选择。
- 后台拒绝同一 Flex 轮次同时锁定与释放同类型；首波、尾波规则不变。

## v0.8.7 更新

- 新增 English 界面，右上角语言菜单可切换中文 / English / Español，并记住本机选择。
- 英文化首波、尾波、Flex 选择、目标包裹数、锁单记录、时间选项、报告入口与常用进度提示。原始台账和未映射的 WMS/系统错误保留原文，方便排查。
- 放单业务规则不变，WMS 网页仍须使用 English。

## v0.8.6 更新

- 修复尾波时间面板未展开和起止面板切换动画导致的超时，等待唯一可见时间面板，必要时有限重开。
- 实际 WMS 已验证美东 11/30 12:00 至 12/01 12:00 跨月设置和 Search 后保留；只读测试，没有创建或取消波次。
- 重复波次查询复用 Created / Creator 条件，减少 Reset 与重复加载；检测到人工修改后重新设置。
- 本地 156 项测试完成（155 通过、1 项 Windows 专属跳过）；Windows 构建另行验证。

## v0.8.5 更新

- 尾波日期选择使用真实 WMS 验证过的点击路径：只修改需要变化的时分秒，直接切换起止时间，不发送 Escape、不执行脚本滚动。日期仍为可选项。
- 已实测美东 2026-11-29 12:00:00 至 2026-11-30 12:00:00 保存、Search 及页面切换后的值。
- 新波次基线和轮询只筛选当前 Creator 的 Created 波次，不扫描 Confirmed 历史。若波次在读取前已被其他操作员确认，Created 查询可能无法捕获回执，程序保留待核对记录，不重复提交。
- 取消暂存及恢复取消结果均直接查询具体 wave number（不限状态），不再预扫历史全表。
- Created 查询为空且没有分页控件时立即返回；已登录首页优先通过 Outbound 菜单进入汇波页面。

### v0.8.4 保留修复

- Flex 的“仅 Multis / 仅 Single / 仅 Top-selling / 全选释放区域 / 清空释放区域”只调整释放区域，保留已选择的锁定、解除锁定选项。
- 登录 WMS 与任务选择独立；打开浏览器不会自动切换到历史 Flex，也不会恢复历史任务。
- 修复锁定和普通放单在最终 OK 后等待策略弹窗关闭超时的问题：提交一次后核对新增波次，记录成功与节点进度后才清理残留弹窗；没有回执不会重复提交。

### 保留的功能

- Flex Box 默认按 3 个完整巷道分批，目标为 0 或指定包裹数都适用；目标不足时继续细分，不把整区直接作为首批提交。Pallet/Bin 仍按整区 L/H。
- 波次核验按创建人逐行过滤、按 wave number 去重；分页因并发操作重复时结束本轮扫描，下一次重新查询，不因其他账号记录直接报错。失败波次和确实无法取得回执仍保留记录。
- **新建一轮并开始**归档旧进度和未决提交，不重放旧任务。**继续当前小节点**才恢复原流程。历史波次不删除，旧未决提交保存在 backups 和 archived_pending，可人工复查。
- 数据独立保存在用户目录 `.wms-wave-assistant`，删除 EXE 不删除数据；新建流程不再被旧记录卡住。
- 尾波日期筛选为可选、默认关闭；启用时使用美东昨日 12:00 至今日 12:00。日期设置失败自动记录警告并改为不限制时间，可能包含截单后的订单。
- 爆品上下限统一 **6–9999**，包括锁定、释放、预算查询与剩余核验。
- 复用已验证未被修改的筛选值；更换巷道只更新选区，同样的件数、虚拟区不重复填写。页面恢复或手工修改后重新设置。
- **关闭进程 / 重启软件**取代旧退出按钮。重启等待旧进程退出，不自动恢复任务。
- 每次运行完成、异常停止及正常关闭自动保存 JSON 报告，含台账和完整事件日志；界面显示路径并可打开日志文件夹。强制结束进程时无法执行导出回调，已有事件日志和台账仍持续落盘。
- EXE 文件名包含版本号：`WMS-Wave-Assistant-v0.8.9.exe`。

自动测试使用模拟页面，不等同于生产 WMS 实单验证。同一账号同时创建波次仍无法仅凭创建人和时间绝对区分归属；推荐各操作员使用自己的账号。

## 放单逻辑思维导图 · v0.8.9

以下描述 **v0.8.9 正式版**。下载请使用 [GitHub Release v0.8.9](https://github.com/DongChenGG/GUC_WaveConsolidation/releases/tag/v0.8.9)，规则不适用于旧版任务的续跑计划。

### 首波、尾波与 Flex

节点前的编号表示执行顺序；L 是低位，H 是高位。

![wave-plans 思维导图](wave-plans.svg)

[打开大图](wave-plans.svg)

<details>
<summary>展开 Mermaid 源码</summary>

```mermaid
mindmap
  root((WMS 放单助手))
    首波
      1 放爆品
        查询目标尽量接近且不超过 1500 包
        下限从 100 调整，上限 9999
        按区域和 L/H 释放
      2 锁定剩余爆品
        全仓 One item only，6–9999
      3 锁定剩余 Single
        全仓 One item only，件数留空
      4 释放 Multis
        All 配合 Clean-up Multis
        正常区域、混区、全仓兜底
      5 取消 Single 暂存
      6 释放 Single
        One item only，1–4
        正常区域、地堆与货架分开兜底
      7 取消爆品暂存并结束
        不做结束剩余核验
    尾波
      日期可选：美东昨日12点至今日12点
      1 释放 Top-selling
        One item only，6–9999
        正常区域、地堆与货架分开兜底
        不设 1500 包预算
      2 释放 Single
        One item only，件数留空
        正常区域、地堆与货架分开兜底
      3 释放 Multis
        All 配合 Clean-up Multis
        正常区域、混区、全仓兜底
      4 查询剩余并结束
        只展示结果，不自动再开一轮
    Flex 自选
      只执行勾选节点
        按界面顺序，不按勾选先后
      锁定或解除锁定
        爆品、Single
        快捷选择区域不会自动附加锁单
      21 个释放区域节点
        Top-selling，6–9999
        Single，1–5
        Multis，All
        每类可选 Ground 及 Pallet、Box、Bin 的 L/H
      每个释放节点可限提交批次
        0 表示不限
        一次提交可能产生多个 wave
      不自动追加混区、全仓兜底或剩余核验
```

</details>

### 分区、数量门槛与执行方式

![wave-rules 思维导图](wave-rules.svg)

[打开大图](wave-rules.svg)

<details>
<summary>展开 Mermaid 源码</summary>

```mermaid
mindmap
  root((共用执行规则))
    正常区域顺序
      1 Ground
        TTGround，整区
      2 Pallet L，3 Pallet H
        124–130，巷道留空，虚拟区整选
      4 Box L，5 Box H
        131–178，先查整区
        数量多时估算巷道分组
        局部不足时成倍扩展
        到边界仍不足则暂留
      6 Bin L，7 Bin H
        179–191，巷道留空，虚拟区整选
    条件交集
      Zone Info 使用 Include
      单一虚拟区使用 Totally included
      混区虚拟区使用 Include
      130–131 用 Pallet 或 Box 虚拟区区分
      178–179 用 Box 或 Bin 虚拟区区分
      完整巷道同时选择头段和尾段
    Multis 混区
      Pallet 加 Box，L/H 分开
      Box 加 Bin，L/H 分开
      全货架混区，L/H 分开
      地堆加货架混区，L/H 分开
    数量与兜底
      Search 后 Total package 决定是否提交
      首波/尾波至少 30 包；Flex 从 1 包释放
      暂存隔离不受 30 包限制
      Multis 全仓兜底；Single/爆品地堆与货架 L/H 分开
        保留类别、策略和当前数量范围
        仍受释放门槛及首波爆品剩余额度约束
        每类一次，不无限追赶新订单
    每批执行
      设置筛选并 Search
      Consolidate Wave 与前置 OK
      选择 picking strategy
      选择 Not Operated 并点击最终 OK
      等待新增 wave 回执后继续
        数量差异只记录，不因不相等而暂停
        提交结果不明确时暂停，避免重复提交
    使用与恢复
      WMS 必须切换 English
      助手支持中文和西语
      默认不按查询次数频繁刷新
      查询超时有限重试，保留登录信息
      重新开始建立新任务，保留台账
      继续当前小节点，跳过已完成区域和巷道批次
```

</details>

**阅读边界：**

- 首波／尾波的三种类型都会先分区域与高低位；Multis 最后的全仓兜底放开这些限制；Single/Top-selling 的兜底仍分地堆、货架低位和货架高位。Flex 不放开到未勾选区域。
- “至少 30 包”限制的是本次查询量，不保证 WMS 拆出的每个 wave 都至少 30 包；首波 1500 也只是查询预算，动态订单可能使实际数量不同。
- 尾波 Single 件数留空，因此可能包含未放出的或新进入的爆品；Flex Single 当前固定为 1–5。
- 文中的“释放”指选择策略、Not Operated、最终 OK 并取得新增波次回执，不包含随后在 Wave Confirmation 上再点另一道确认按钮。
- 自动取消只针对本机台账记录、当前账号与仓库的暂存波次；重新开始不会清空 WMS。旧任务续跑仍使用旧计划。
- 尾波核验会展示剩余，不保证清空所有订单；小于门槛的余量可以保留。定时配置当前仍是提醒，不是无人值守启动。


## 开始

关闭旧版，运行 v0.8.9并登录 WMS。**WMS 网页必须切换为 English**，助手本身可用中文或西语。可由其他账号并行操作；请勿手工改动自动化正在填写的查询标签页。

首波和尾波现在是固定流程。点击“开始运行”新建一轮并保留已有波次与台账；点击“继续上次任务”继续原版本的计划和进度（包括旧次波）。新任务不再提供次波。继续任务会核对未决提交；新建任务将旧记录归档。

## 首波

1. 按区域、L/H 释放 Top-selling，查询目标尽量接近且不超过 1500 包（6–9999 范围内，从 100 起调整下限）。
2. 锁定剩余爆品（全仓 One item only，6–9999）。
3. 锁定 Single（全仓 One item only，不限制 Package quantity）。
4. 分区、L/H 释放 Multis，使用 All + Clean-up Multis 合并三种类型。
5. 解除本程序记录的 Single 锁定。
6. 分区、L/H 释放 Single，Package quantity **1–4**。
7. 解除本程序记录的爆品锁定，结束。**不查询剩余包裹。**

1500 是查询预算，不是 WMS 实际生成数量的精确承诺；动态订单和策略过滤会导致差异。低于释放门槛或超过剩余预算的批次留置，不为了凑数循环追单。

## 尾波

Top-selling 6–9999 → Single（One item only，**Package quantity 留空**）→ Multis → 查询并记录剩余包裹后结束。

尾波的 Single 不按件数排除爆品；按照用户指定的先 Top-selling 后 Single 顺序运行。可选择美东昨日中午到今日中午；关闭选项或控件失败后不限制时间。已有锁不自动解除，可在 Flex 中明确选择。

## Flex 自选放单

固定首波/尾波的自选节点功能移到 Flex：
- 锁定 / 解除锁定：全仓锁爆品、锁 Single、解除已记录的爆品或 Single 锁定，按界面显示顺序执行。
- 释放区域：Top-selling / Single / Multis 各自可选 Ground、Pallet L/H、Box L/H、Bin L/H，共 21 个独立节点。
- Top-selling 使用 6–9999；Single 使用 1–5；Multis 使用 All + Clean-up Multis。
- **只处理勾选区域，不自动进行全仓兜底或剩余核验。** 无选项时不能启动。
- 每个释放区域可设置提交批次上限，0 不限；一次提交可能生成多个波次。达到后进入下个所选区域。
- 快捷按钮只选择释放区域，不自动附加锁单或解锁。订单仍处于锁定状态时，需要明确选择对应解锁动作。
- 锁 Single 没有数量范围，可能包含未隔离的爆品；锁定顺序为先爆品后 Single。先执行明确勾选的解锁动作，再锁爆品、锁 Single，最后释放区域。

## Box 先大后小查询

每个 Box L/H、类型先查询整区（Zone Info 留空，只选虚拟区）。首波/尾波总量少于 30 时留置；首波/尾波稀疏且达到门槛时整区释放。Flex 总量大于 0 后仍按配置巷道数分组（默认 3），不足 30 也可释放。总量大时按总量估算分组，密集区保持至少配置的完整巷道数（默认 3）。局部不足 30 时成倍扩大范围，不再一次增加一个巷道。每个范围的实际 Search 数量才用于提交判断；估算不作为包裹分配保证。

Pallet / Bin 直接整区 L/H。Box 边界使用 130–131 和 178–179 巷道，通过虚拟区取交集。单区域 Totally included，混区 Include。首波/尾波释放至少 30 包（配置更高时遵守更高值），Flex 和暂存隔离不受该门槛限制。

首波/尾波分区释放后保留分类和数量范围：Multis 做一次全仓兜底；Single/Top-selling 分地堆、货架低位、货架高位各兜底一次；Flex 不进行范围外兜底。实际 WMS 波次可能小于查询数，记录差异但不据此重复提交。

## 等待、恢复和记录

实时阶段、区域/巷道、查询、提交、回执等待和用时持续显示。回执使用独立标签页，默认不定期刷新。查询超时有界恢复；已提交但结果未知保留 pending。取消只操作本机台账中、当前账号与仓库的暂存波次。数据默认位于 `~/.wms-wave-assistant`，更新不删除台账。导出台账按钮显示实际保存路径。

## Español

Versión oficial v0.8.9. WMS debe estar en **English**. Primera: top hasta 1500 → reservar top → reservar Single → Multis → cancelar reserva Single → Single 1–4 → cancelar reserva top; sin auditoría final. Final: top → Single sin filtro de cantidad → Multis → pendientes. Fecha opcional (desactivada por defecto); si falla, continúa sin límite de fecha; no cancela reservas automáticamente.

Flex permite seleccionar reservas y zonas Ground / Pallet / Box / Bin, L/H, para Top-selling (6–9999), Single (1–5) y Multis. Solo ejecuta las zonas marcadas, sin pasada global. Box consulta primero toda la zona, luego divide por volumen y amplía por duplicación cuando faltan paquetes. Flex libera desde 1 paquete; objetivo 0 sin límite. Single/Top nunca mezclan Ground con estanterías, tampoco en la pasada final. Continuar conserva el plan anterior; iniciar usa el nuevo plan.

## 构建

安装 requirements.txt 后用 `python run.py` 启动源码桌面版。Windows x64 运行 `python build.py`：回归测试 → 打包 EXE → Chromium / 桌面自检。生产 WMS 创建/取消测试未执行。程序内时间配置仍为提醒，不是无人值守定时启动。
