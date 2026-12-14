# 意图驱动的 PCB 自动化设计系统 —— 产品需求文档（PRD）

| 字段 | 内容 |
| --- | --- |
| 文档版本 | v1.5（冻结候选 —— schema / CLI / 文件格式拆分到独立版本化规范，见 §8 M0） |
| 目标平台 | KiCad 生态（开放格式、可脚本化、Freerouting 作为兜底布线器） |
| 目标用户 | 硬件工程师 / 独立开发者 |
| 交付标准 | **在声明的验证范围内，针对声明的约束达成 0 错误 / 0 警告 —— 否则不交付** |

---

## 0. 动机

一块 PCB 承载的设计意图远超其网表所能表达的范围：哪个电容去耦哪个引脚、连接器为外壳必须落在何处、buck 转换器的热回路必须压到多小、哪些区域是禁布区、每条电源轨流多少电流、允许压降多少。这些内容几乎都无法活过网表导出 —— 到达布局工具的只剩连通性加几何。任何只拿网表行事的 AI 因此一开始就瞎：它只能猜，而在几何层面猜，正是当下 AI EDA agent 卡死、烧掉大量 token、产出无人可审计的板子的根源。

在一块 4 层 MCU 板上观察到的现有 AI EDA agent（例如 JLCPCB 的 easyeda-agent）失败案例，恰好按意图类别分开：

- **服务关系意图** —— 去耦电容被放在离它所服务的电源引脚几厘米远的地方；网表中并不包含"这个电容服务哪个引脚"的信息，agent 无从得知；
- **拓扑意图** —— buck 转换器的开关节点回路又大又松；DRC 通过了，但布局违反了工程师手工遵循的数据手册参考几何；
- **电气意图** —— 布线在部分网络通过了 DRC，却在另一些网络上明显违反电流回路规则；没有任何检查把走线几何与该电源轨的电流和压降预算联系起来；
- **空间/机械意图** —— 连接器被摆到任意位置；禁布区和高度约束只存在于工程师的脑子里；
- **可审计性** —— 对"优化了什么、验证了什么"没有任何机器可校验的声明，唯一的验收方式是人工用眼睛看结果。

这里给出的做法：布局与布线由 EDA 引擎针对显式声明的意图确定性求解；外部 AI 只负责**规则翻译**和**微调支持**，绝不碰几何。

## 1. 背景与问题定义

现有的 AI 布线工具（Quilter、Flux Auto-Layout 等）只能拿到网表 + 板框，而设计意图（哪个器件是去耦电容、哪个是阻抗匹配电阻、电源回路该怎么走）在网表导出时就已经丢失了。它们只能在几何层面"猜"。

本系统的核心论点：

- **设计意图在原理图阶段以结构化属性的形式显式声明**，并通过网表传递到 PCB 侧；
- **AI 的职责是帮助人类把意图翻译成引擎可执行的规则与约束**（编译器前端）；
- **PCB 引擎的职责是确定性求解**：覆盖所有规则与约束，并输出可交付物（编译器后端）；
- AI 的输出可能出错，但错误必须暴露在**机器可校验的层级**（属性/约束）—— 绝不能藏在几何结果里。

一句话公理：

> **AI 是编译器前端，引擎是后端，intent.json 是指令集。**

---

## 2. 设计原则

| # | 原则 | 说明 |
| --- | --- | --- |
| P1 | 意图前置 | 所有与 PCB 相关的意图（归属、距离、锚定、电流需求、压降上限）都在原理图属性中声明 |
| P2 | 无静默警告 | 所有检查（ERC/DRC/PDN/属性完整性）严格通过/失败。唯一的例外通道是**已签名的豁免**（§4.6）：必须声明、限定作用域、限定在白名单规则内、绑定到该违规的指纹，并记录在证书中。没有豁免机制，用户就会去关掉检查；有了豁免，每一处例外都可审计 |
| P3 | 零猜测引擎 | 引擎输入仅限于板框 + 层叠 + intent.json + 规则库（含制程能力规则）+ trust.lock；不允许任何"智能"猜测 |
| P4 | 可复现 | 相同输入必须产生相同输出；求解器随机性通过固定种子锁定；输出文件包含确定性 UUID 且不含墙钟时间戳（§9）；补丁中的成本数据使用固定的价格快照（§4.2） |
| P5 | 授权降级 | 发生冲突时，沿预先声明的降级链逐级降级。该链必须终止于一个**已通过预检的终止动作**（换封装 / 增层 / 模板变体）：预检在接受这条链之前，先检查它能证明的可靠边界（新封装在降级距离下是否有空间、新层叠下新制程规则包的布线逃逸能力）—— 边界不等于充分性证明，因此即使在链尾仍可能出现 exit 2。影响原理图的动作需要通过带反向标注的两阶段补丁流程由人审批（§4.2）。授权边界由设计者预先定义；引擎永不越界 |
| P6 | 文件级验证 | 交付前**重新解析输出文件**并运行完整验证 —— 绝不信任内存中的状态。验证代码与求解器代码相互独立（§7.5） |
| P7 | 机器可读 | 所有命令只向 stdout 输出 JSON；诊断信息走 stderr；可由 agent（如 Claude Code）直接驱动 |
| P8 | 不存在自证信任 | 评审状态、豁免签名、补丁审批全部锚定在 **trust.lock** 中，该文件由**人的密钥做分离式签名，且其私钥半部受到保护、agent 无法通过 OS 用户权限访问**（硬件令牌 / 口令 / CI 托管，见 §4.7）。一个既能编辑项目文件又能编辑用户配置的 agent，仍然无法在没有人类参与的情况下产出签名 |

---

## 3. 系统架构

```text
datasheet ──┐
human req ──┼─→ [AI Translation Layer] → intent.json + patterns/*.yaml ──→ [PCB Engine] ──→ 0/0 PCB delivery
schematic ─┘         ↑                                            │
                      └────── infeasibility.json + suggested_patch ←──┘
```

### 3.1 AI 翻译层职责（不确定性容器）

- 读取数据手册的布局指南（文本 + 图像）→ 形式化为模式模板；**每个模板都带有溯源信息（数据手册引用、评审人、版本），并且在其内容哈希被人类录入 trust.lock 之前，引擎不信任它**（§4.3、§4.7）；
- 解析原理图结构 → 推断器件角色（例如：接在电源引脚与 GND 之间的小容值电容 → `decoupling`）→ 预填属性，**人类只确认、不填写**。角色推断的精确率/召回率在标注过的原理图上度量（§9），并且声明的角色会在 ERC 阶段与网络拓扑交叉校验（§4.1），以便抓出"盖章式"敷衍声明；
- 自然语言需求 → 结构化约束（"按键放在靠右边缘以便拇指操作" → `anchor: edge:right,40mm`）；
- 接收 infeasibility.json → 向人类解释阻塞原因，同时给出机器可执行的 `suggested_patch` 及其成本（BOM / 层数 / 面积）。

约束：AI 与人类之间必须有一道"人工确认"闸门，AI 与引擎之间必须有一道 schema 校验闸门。AI **不参与任何几何决策**。

### 3.2 引擎层职责（确定性容器）

- 输入：板框 + 层叠/禁布区/高度输入 + intent.json + 规则库（patterns/*.yaml 设计模式模板 + rules/*.yaml 板型规则包 + rules/fab_*.yaml 制程能力规则；见 4.3.1/4.3.2）+ trust.lock（§4.7）；
- 输出：一份完整的 0/0 PCB，或者一个不交付退出（§5：不可行、等待审批、或工具失败；可以输出一份被显式标记的调试产物，§5.1）；
- 可独立审计与测试：从一组已知答案的测试集中构建量化质量门槛（手工布局的板子 → 反推约束 → 验证引擎能否复现它们），不依赖任何 AI 行为。

---

## 4. 数据规范

### 4.1 原理图属性约定（KiCad 符号自定义字段，`pcb.` 前缀）

属性分为两类。**必声明（Declared）** 属性必须存在（缺失则 ERC 报错）。**可默认（Defaulted）** 属性可以省略；引擎从角色模板中填充，并在证书中记录所应用的默认值。

| 字段 | 示例 | 类别 | 说明 |
| --- | --- | --- | --- |
| `pcb.role` | `decoupling` | 必声明（所有器件） | 角色：decoupling / bulk / termination / filter / connector / anchor / inductor / generic。AI 预填，人来确认 |
| `pcb.belongs_to` | `U1.VDD[*]` | 从属件必声明；宿主/锚点为 N/A | 宿主表达式（§4.2 宿主类型）：宿主引脚、引脚组或网络 |
| `pcb.host` | `true` | 可默认（`false`） | 宿主标记：放置 MCU/LDO/DC-DC/连接器时自动标记（库符号中预置，或按类别推断） |
| `pcb.max_dist` | `2mm` | 由角色模板默认 | 到宿主的最大距离；默认值：decoupling 2mm，generic 3mm |
| `pcb.side` | `top` | 可默认（`either`） | top / bottom / either |
| `pcb.pattern` | `buck_v2` | 使用时必声明 | 引用的设计模式模板；在选区上右键设置（仅在校验通过后才回写） |
| `pcb.anchor` | `edge:left,12mm` | 锚点必声明 | 板边 + 偏移；用于连接器/按键/安装孔 |
| `pcb.current_draw` | `{max: "120mA", typ: "60mA"}` | 耗电引脚必声明 | PDN 电流汇。`max` = 最坏情况持续电流，用于 IR 压降的通过/失败检查；`typ` = 平均值，用于电流密度/热估算。两者都是显式的，不存在歧义 |
| `pcb.max_drop` | `50mV` | 电源网络必声明 | 该网络允许的最大压降 |

**旁挂文件（sidecar）替代方案**：由于在 KiCad 中批量编辑符号自定义字段非常痛苦，所有 `pcb.*` 属性也可以改放在旁挂文件 `<project>.pcbprops.yaml` 中，以符号 UUID + 图页路径为键（§4.2 标识）。**同一个属性在符号字段和旁挂文件中同时存在但取值不同，是 ERC 错误**（P2：不静默消解）；取值相同则无妨。证书会记录每个属性来自哪个来源。

**ERC 强制项**：缺失必声明属性 → 错误；`belongs_to` 的目标不存在 → 错误；未声明降级链 → 错误；`pcb.pattern` 引用了不存在的模板 → 错误；模式实例的成员不满足模板的成员条件（角色/网络拓扑）→ 错误；**声明的角色与网络拓扑矛盾**（例如：声明为 `decoupling` 的电容却并未接在电源网络与 GND 之间）→ 错误；在刚性模式成员上声明了成员级几何动作 → 错误（§4.3）。

**`belongs_to` 不做网络一致性 ERC**：`belongs_to` 表达的是**物理服务关系**（到目标的距离约束），而不是电气关系（见 4.1.1 的公理）。网络匹配只在**输入交互**步骤中作为辅助检查，不属于 ERC。在原理图中改动导线后，需重新运行归属校验工具，以避免悬空引用。

**属性输入交互**：

- **按选区批量赋值**：框选一片区域 → 右键"设置归属" → 指定宿主 → 工具按器件逐一检查网络匹配（不匹配的会被列出来交由人裁定）→ 批量回写 `belongs_to`；
- **按选区指定设计模式**：框选一片区域 → 右键"设为设计模式" → 选择一个模板 → 工具校验所选集合是否满足模板的成员条件（角色构成、网络拓扑）；**只有校验通过才会回写 `pcb.pattern`** —— 否则会列出缺失/多余的器件并拒绝写入。

### 4.1.1 宿主器件与自动归属

**宿主（Host）**：归属关系的目标。库符号预置 `pcb.host: true`（或由器件类别推断）；放置 MCU/LDO/DC-DC/连接器时该标志自动生效 —— 无需手工打标。

**核心公理：电气连接 ≠ 物理服务关系。** `belongs_to` 表达的是物理服务关系（在功能上必须靠近），而不是电气连通性。

**自动归属触发规则**（在原理图连线时由引脚电气类型决定；类型取自符号定义，无需手工标注）：

| 连线场景 | 自动归属 | 依据 |
| --- | --- | --- |
| 无源器件接在宿主电源引脚（power_in/out）与 GND/电源轨之间 | ✅ 归属于该宿主引脚组（role=decoupling/bulk） | 服务于瞬态电流回路；物理距离就是性能 |
| 无源器件接在宿主信号引脚（input/output/bidir）上 | ❌ role=generic | 电气连接不携带任何物理约束 |
| 电源路径上的串联元件（磁珠、采样电阻、π 型滤波级） | ✅ 归属于下游被供电的宿主（按情况 role=filter/bulk） | 该元件服务于它所供电的电源轨；布局随电源流向而定 |
| 分压中点 → MCU ADC | ❌ 无布局宿主（generic） | 见下方裁定 |
| 上拉 / 终端匹配电阻 | 半自动：AI 建议归属于接收端，由人确认 | 只有接收端一侧才有意义，但必须由人签字 |

**分压器裁定**：分压中点接到 MCU ADC 时，**无法通过推断得到布局宿主** —— 它服务的是被测节点，而不是 MCU。这只是一条"布局归属权"的裁定，**并非**声称该节点对布局不敏感：高阻抗节点会拾取耦合噪声，ADC 分压还存在源阻抗限制。在确实受布局影响的地方，应由模板或显式属性为该节点施加禁布区/短线规则（例如 buck 变换器的 FB 分压，它必须落在 FB 引脚处 —— 由 buck 模板声明，绝不靠推断）。

**例外通道**：晶振、复位电路等"属于信号引脚但必须靠近"的情形，绕过推断，改由 MCU 模式模板显式声明 —— 通过 `attach`（§4.3）**挂接**到外部 MCU 的引脚上，因此 MCU 本身不是模式成员，整板也不会因此变成刚性的。推断规则保持锐利而简单；例外交给模板处理。

### 4.2 intent.json（核心中间格式 —— 由 `emit` 产出；被 `place`、`pdn` 消费）

```json
{
  "version": "0.4",
  "identity_note": "components are keyed by KiCad symbol UUID + hierarchical sheet path; refdes is display-only and may change on re-annotation",
  "anchors": [
    {"uuid": "a1b2-…", "sheet": "/power", "ref": "J1", "type": "connector",
     "position": {"edge": "left", "offset": "12mm", "rotation": 90},
     "locked": true}
  ],
  "mechanical": [
    {"pcb_uuid": "mh1-…", "kind": "mounting_hole"},
    {"pcb_uuid": "fid1-…", "kind": "fiducial"}
  ],
  "groups": [
    {
      "owner": {"uuid": "u1-…", "ref": "U1", "pins": ["VDD"], "net": "VDD",
                "coverage": "per_pin"},
      "members": [
        {"uuid": "c12-…", "ref": "C12", "role": "decoupling", "fp": "C_0402",
         "constraints": {"max_dist": "2mm", "side": "top", "same_layer": true},
         "degrade": ["relax_dist:4mm", "flip_side", "merge_caps"]}
      ]
    },
    {
      "owner": {"net": "VDD"},
      "members": [
        {"uuid": "c20-…", "ref": "C20", "role": "bulk",
         "constraints": {"region": "near:power_entry"}}
      ]
    }
  ],
  "patterns": [
    {"name": "buck_v2", "template_version": "1.3.0",
     "members": ["u2-…", "l1-…", "c3-…"], "rigid": true},
    {"name": "mcu_xtal", "template_version": "1.0.0",
     "attach": {"owner": "u1-…", "pins": ["XTAL_IN", "XTAL_OUT"]},
     "members": ["y1-…", "c30-…", "c31-…"], "rigid": true}
  ],
  "pdn": {
    "nets": [
      {"name": "VDD", "source": {"uuid": "u2-…", "pin": "3"},
       "max_drop": "50mV",
       "sinks": [{"uuid": "u1-…", "pin": "3", "current": {"max": "120mA", "typ": "60mA"}}]}
    ]
  },
  "escalation": {
    "allowed": [
      {"action": "relax_dist", "step": "+1mm", "max": "8mm"},
      "flip_side", "merge_caps",
      {"action": "widen_trace", "step": "+0.1mm", "max": "1.0mm"},
      {"action": "via_parallel", "max_count": 4},
      "local_pour",
      {"action": "footprint_swap", "from": "C_0402", "to": "C_0201"},
      {"action": "add_layers", "from": 2, "to": 4}
    ],
    "forbidden": ["board_resize", "anchor_move"]
  }
}
```

**标识与寻址**：

- 器件以**符号 UUID + 层次图页路径**为键（在重新标注和重复图页下保持稳定）；`ref`（C12、U1）仅作为显示字段携带；
- 在 PCB 侧，每个 KiCad 封装都存储其原理图 **`path` 字段（图页路径 + 符号 UUID）** —— 意图↔封装的匹配使用该字段，绝不使用位号。这正是让 `pcbflow verify` 能够作用于手工编辑过的板子的原因（§7.5）；
- **没有原理图路径的封装**（安装孔、定位点、Logo —— 通常直接加在 PCB 上）必须在意图的 `mechanical` 列表中声明，以其在 PCB 上的 UUID 为键。任一方向上未匹配的封装都是验证**错误**，绝不静默跳过（§7.5）；禁布区、高度和 DRC 检查对它们一视同仁；
- **宿主类型**：`{"uuid", "pin"}` 单一宿主引脚；`{"uuid", "pins": ["VDD"], "coverage": …}` 引脚组 —— 该器件上所有同名的引脚；`{"net"}` 网络级宿主 —— 体电容服务的是电源轨，而不是某个引脚；
- **引脚组覆盖方式**：`per_pin`（decoupling 的默认值）—— 组内*每一个*引脚都必须有 ≥1 个成员在 `max_dist` 内服务（一个 VDD 引脚分布在 MCU 多个侧面的板子，不能把所有电容都堆在一个引脚上而让其余引脚无人服务）；`shared` —— 成员挂接到组内最近的引脚上。

**统一动作词汇表**（同一个命名空间，由器件级 `degrade` 和全局 `escalation` 共用）：

| 动作 | 作用域 | 效果 | 参数 |
| --- | --- | --- | --- |
| `relax_dist` | 布局 | 放宽某成员的 `max_dist` | `step`、`max`（例如 +1mm，最多到 8mm） |
| `flip_side` | 布局 | 将成员移到另一面 | — （刚性模式成员上禁止） |
| `merge_caps` | 布局 | 按模板合并规则合并从属电容 | — （刚性模式成员上禁止） |
| `footprint_swap` | 布局，**影响原理图** | 更换封装；会改变 BOM/贴装成本 | `from`、`to`（刚性成员上禁止 —— 请用模板变体，§4.3） |
| `add_layers` | 布局，**影响原理图** | 改变层叠；会改变制造成本；会切换制程规则包（§4.3.2） | `from`、`to` |
| `template_variant` | 布局，若封装发生变化则**影响原理图** | 把一个刚性实例换成同一模板的另一个已评审变体 | `to`（例如 `buck_v2@0201`） |
| `widen_trace` | 布线 | 按步长加宽瓶颈段上的走线宽度 | `step`、`max` |
| `via_parallel` | 布线 | 并联瓶颈处的过孔 | `max_count` |
| `local_pour` | 布线 | 局部覆铜以分流电流 | — |

降级与授权语义：

- `degrade`：器件级的让步顺序，用同一套动作词汇表表达；参数是显式的（`relax_dist:4mm`），因此不存在歧义重叠。**每一处降级都记入报告**（绝不静默）；
- **优先级**：发生冲突时，先遍历成员自身的 `degrade` 链；链耗尽后，按顺序消费布局级的 `escalation.allowed` 动作；布线级动作由布线后修复消费（§7.4）。显式的器件级声明覆盖模板默认值，模板默认值覆盖角色默认值 —— 与布线规则的优先级方向一致（§4.3.1）；
- **终止动作**：每条链都必须终止于一个终止动作（`footprint_swap` / `add_layers` / `template_variant`）。终止动作必须是**已通过预检的**：预检会检查它能证明的可靠边界（降级距离下新封装是否有空间；新制程规则包下、新层数时的布线逃逸能力），并拒绝不合格的链 —— 边界不等于充分性证明，因此**即使在链尾仍可能出现 exit 2**（§7.1）；
- **影响原理图的动作 —— 两阶段补丁流程**：
  1. 引擎输出一份机器可执行的 `patch.json`（作为 infeasibility.json 中的 `suggested_patch`，`kind: approval_pending`）并以退出码 4 退出；
  2. 人工评审并批准：`pcbflow build --approve patch.json`；
  3. 批准即应用补丁 —— 封装/属性变更**反向标注回原理图**（原理图始终是器件的唯一事实来源）；层叠变更则应用到 `stackup.yaml` + 板级设置（层叠不存放在原理图中，也绝不反向标注回去）；
  4. 由于反向标注会改变原理图哈希，`emit` 会在构建恢复前**自动重跑**；
- **补丁绑定**：`patch.json` 记录生成它时所依据的 `input_hashes`；`--approve` **拒绝过期的补丁**，即哈希与当前输入不匹配时（需重跑 `build` 重新生成）；
- **`footprint_swap` 的补丁校验**：电气等效性（额定电压、直流偏置降容、公差）与贴装档位兼容性（例如在 JLCPCB，0402 是经济档贴装支持的最大封装；0201 需要标准档）。补丁中的成本数字来自**固定的价格快照**（`price_snapshot: {source, date}`）并记录在补丁里 —— 使 `build` 保持可复现；
- **已应用的补丁**记入证书（`patches_applied`：补丁哈希、审批人、签名引用）—— 与豁免一样锚定（§4.6）；
- 布线级动作只对受影响的网络重新布线，绝不扰动既有布局。

### 4.3 模板库 —— patterns/*.yaml

```yaml
name: decoupling_0402
version: "1.0.0"
provenance:
  source: "datasheet:MCU-X §7.2 layout guidelines"
  reviewer: "yg"
  reviewed: "2026-10-01"
match: {role: decoupling}
rules:
  - {type: max_dist, value: "2mm"}
  - {type: same_layer_as_owner, value: true}
  - {type: via_to_gnd, value: "within 1mm"}
```

**刚性模式布局**：一个 `rigid: true` 的模板额外携带一份**参考布局** —— 这是整个模板库最有价值的部分。布局语义被完全确定：

- **原点 —— 两种形式**：
  - **内部宿主**：模板自身 `role: host` 成员的封装原点（此类模板恰好有一个）—— 用于 buck 变换器这类自包含功能块；
  - **挂接到引脚**：`attach: {owner, pins}` —— 模式锚定到**外部器件的引脚组质心**（例如晶振模板对应 MCU 的 XTAL 引脚）。外部宿主**不是**模式成员，因此把晶振/复位模式挂到 MCU 上不会让整板变成刚性的；
- **坐标**：成员位置相对于原点；旋转相对于锚点旋转，从顶视图看逆时针为正；
- **层与翻转**：每个成员的 `layer` 是 `same` 或 `opposite`，**相对于锚点成员所在层**（绝不是绝对层名）。把刚体放到另一面时，会**沿锚点的局部 Y 轴镜像所有坐标**（与 KiCad 的 Flip 行为一致），并相应地取反旋转符号；
- **成员匹配**：`match` 通过 `role` 选择成员（与 §4.1 相同的角色枚举 —— 不另设选择器词汇表）。

```yaml
name: buck_v2
version: "1.3.0"
provenance: {source: "datasheet:TPSxxx §11", reviewer: "yg", reviewed: "2026-09-12"}
rigid: true
variants: [buck_v2@0402, buck_v2@0201]   # reviewed variants, degradable via template_variant
layout:                       # relative to the host member's origin; layers relative to the host's layer
  - {match: {role: host},      rel: [0, 0],           rot: 0,  layer: same}
  - {match: {role: inductor},  rel: [3.2mm, 0],       rot: 90, layer: same}
  - {match: {role: decoupling}, rel: [-2.1mm, 1.1mm], rot: 0,  layer: same}
rules:
  - {type: sw_node_copper, value: minimize}
  - {type: fb_trace, value: "short, kelvin to FB pin"}
```

**刚性成员与降级**：刚体内部的几何与封装由模板固定，因此成员级几何动作（`flip_side`、`merge_caps`、`footprint_swap`）**在刚性模式成员上禁止** —— 在此处声明会触发 ERC 错误（§4.1）。刚性实例的降级以模板粒度进行：`template_variant` 把整个实例换成同一模板的另一个**已评审**变体（例如 0201 布局）；若封装发生变化，则影响原理图。

**信任**：源自数据手册的模板来自 AI 阅读的不可信输入。引擎只信任那些**内容哈希存在于有效签名的 trust.lock 中**且名称与版本匹配的模板（§4.7）；intent.json 固定 `template_version`，`emit` 在摄入时校验哈希。YAML 内部的 `reviewed` 字符串仅作为文档说明 —— 绝不是信任锚点。

模板之间可以继承（例如 `buck_v2` 继承 `decoupling_0402` 并追加 SW 节点铜箔最小化规则和反馈走线规则）。模板规则同时也充当**默认值来源**：器件上未显式声明的属性采用角色模板的默认值；显式声明覆盖模板默认值。

### 4.3.1 设计规则来源（用于布线 / DRC）

布线器与 DRC 所用的设计规则来自显式输入；引擎不做猜测：

1. **KiCad 项目默认规则**：网络类间距 / 线宽 / 过孔规格，作为全局基线；
2. **板型规则包**（`rules/*.yaml` —— 项目积累的核心资产）：按产品形态归纳的规则集 —— 电源板、电机板、音频板、无线充电板等。它们可以作用于**整板，也可以作用于指定电路模块**（模式实例）；
3. **制程能力规则**（`rules/fab_*.yaml`，§4.3.2）：目标制造商的硬性可制造性限制。

规则包片段示例：

```yaml
name: power_board
apply_to: {scope: board}            # board-wide, or {scope: pattern, name: buck_v2} module-level
rules:
  - {type: min_width, nets: "VBAT,VDD", value: "0.5mm"}
  - {type: min_clearance, nets: "SW", value: "0.3mm"}
  - {type: pour_required, nets: "VBAT", value: true}
```

优先级（高覆盖低）：**器件级显式声明**（例如由 `max_drop` 反推得到的最小线宽）> **模块级规则包** > **板级规则包** > **KiCad 默认值**。**布局默认值**遵循同样的优先级方向（显式属性 > 角色模板 > 角色默认）。所有规则仲裁结果都记入证书。

### 4.3.2 制程能力规则与板级物理输入

**制程能力规则**（`rules/fab_*.yaml`）将目标制造商的硬性限制固化下来。公开的最小值随层叠类别、层类型（内层还是外层）和铜厚而变化，因此每个规则包都携带溯源信息、**绑定到一个层叠类别**，并按层类别表达取值。

每一项限制都以 **`published` / `applied` 配对**存储：`published` 是制造商的官方数值（附来源 URL 与获取日期）；`applied` 是引擎实际执行的数值。裕量规则是显式的（`margin: conservative` → `applied = published + 0.02mm`，或声明的百分比；`margin: nominal` → `applied = published`），规则包校验器会拒绝任何 `applied < published` 的规则包：

```yaml
name: fab_jlcpcb_2layer
provenance:
  source_url: "https://jlcpcb.com/capabilities/pcb-capabilities"
  retrieved: "2026-10-15"
  margin: conservative          # applied = published + 0.02mm (fab DFM has rejected boards
                                # for spacing at the published minimum)
stackup_class: "1-2 layer"
layers:
  outer:
    copper_weight: "1oz"
    min_trace_width: {published: "0.127mm", applied: "0.15mm"}   # 5 mil for 1–2 layer;
    min_clearance:   {published: "0.127mm", applied: "0.15mm"}   # 3.5 mil → 4/6-layer only
  inner: null                        # no inner layers in this stackup class
rules:
  - {type: min_via_drill,      published: "0.3mm",   applied: "0.3mm"}   # 0.2mm multilayer
  - {type: min_via_diameter,   published: "0.5mm",   applied: "0.55mm"}  # 0.45mm multilayer
  - {type: min_via_to_via,     published: "0.254mm", applied: "0.28mm"}
  - {type: min_via_to_track,   published: "0.254mm", applied: "0.28mm"}
  - {type: min_hole_to_hole,   published: "0.5mm",   applied: "0.55mm"}
  - {type: min_trace_to_outline, published: "0.2mm", applied: "0.3mm"}
  - {type: max_board_thickness, published: "1.6mm",  applied: "1.6mm"}
```

一致性规则：`min_via_diameter` 必须 ≥ `min_via_drill` + 2 × 最小环宽 —— 规则包校验器在加载时即拒绝自相矛盾的规则包。

**`add_layers` 会切换制程规则包**：`add_layers:2→4` 作为补丁的一部分，把设计从 `fab_*_2layer` 重新绑定到 `fab_*_4layer`，并且预检会用新规则包对整个设计重新做合格性判定（更严的最小值可能让既有的规则包设置失效；更宽松的过孔规则则不会）。

**板级物理输入**（与板框并列的显式引擎输入）：

- **层叠（Stackup）**（`stackup.yaml`）：层数、每层铜厚、介质厚度、平面分配（哪些层承载哪些电源/GND 网络）。PDN 电阻率使用声明的铜厚，并包含铜电阻率温度降容系数；过孔与电流密度限制引用其来源（制造商数据手册 / IPC-2152）；
- **禁布区（Keepout）**：具名的禁止放置/禁止布线区域，带作用域（器件、铜箔，或两者）；
- **高度限制**：各区域的最大器件高度（外壳约束），在可用时与封装的 3D 元数据比对。

### 4.4 infeasibility.json（引擎 → AI → 人）

```json
{"kind": "approval_pending",
 "infeasible": "U1.VDD[*] decoupling group",
 "escalation_exhausted": ["relax_dist:4mm", "flip_side", "merge_caps"],
 "next_unlock": "footprint_swap:C_0402→C_0201",
 "suggested_patch": {
   "action": "footprint_swap",
   "targets": ["c12-…", "c14-…"],
   "from": "C_0402", "to": "C_0201",
   "equivalence_check": {"rated_voltage": "16V≥16V", "dc_bias_derating": "ok", "tolerance": "ok"},
   "assembly_tier": {"from": "economic", "to": "standard"},
   "cost": {"bom_delta": "+$0.02/pc", "layers_delta": 0, "area_freed": "3.1mm²",
            "price_snapshot": {"source": "jlcpcb-parts-2026-10", "date": "2026-10-01"}},
   "input_hashes": {"schematic": "sha256:…", "intent": "sha256:…"},
   "machine_applicable": true
 }}
```

`kind` 用于区分 `approval_pending`（有补丁在等待人工决策；退出码 4）和 `infeasible`（授权确实耗尽；退出码 2）—— agent 无需解析自然语言即可分辨。`suggested_patch` 是结构化且机器可执行的（附带成本与等效性检查），因此 AI 与人之间的闭环不依赖自由文本的解释；审批走两阶段流程（§4.2）：`pcbflow build --approve patch.json`。

### 4.5 验证证书 —— certificate.json（与交付物一同产出）

```json
{"artifact": "routed.kicad_pcb", "artifact_sha256": "sha256:…", "seed": 42,
 "tool_versions": {"kicad": "9.0.x", "freerouting": "2.x", "pcbflow": "0.4.0"},
 "input_hashes": {"schematic": "sha256:…", "intent": "sha256:…",
                  "patterns": "sha256:…", "rulepacks": "sha256:…",
                  "stackup": "sha256:…", "trust_lock": "sha256:…"},
 "verified": {
   "erc": {"errors": 0, "warnings": 0},
   "drc": {"errors": 0, "warnings": 0},
   "pdn": {"violations": 0, "max_drop_measured": "43mV", "limit": "50mV"},
   "constraints": "all satisfied (independent checker, §7.5)"
 },
 "reported": {
   "quality": {"total_wirelength_mm": 812.4, "via_count": 37,
               "decoupling_loop_area_mm2_max": 2.8, "congestion_peak": 0.61},
   "quality_measured": "post_route_on_final_artifact",
   "degraded": [{"ref": "C14", "action": "flip_side"}],
   "escalation_used": ["flip_side"]
 },
 "patches_applied": [{"patch_sha256": "sha256:…", "action": "footprint_swap",
                      "approver": "yg", "signature_ref": "trust.lock#approvals[0]"}],
 "waivers_applied": [{"id": "W-003", "rule": "silkscreen_overlap", "scope": "refs:J1,J2",
                      "trust_lock_entry": "sha256:…"}],
 "verification": "file_reparsed",
 "verification_scope": "dc_ir_and_rules_only"}
```

证书是刻意拆分的：**`verified`** 存放通过/失败的结果；**`reported`** 存放指标和已执行的动作。质量数字是*上报*的，绝不是*验证*过的 —— 没有人应该把一个较小的回路面积当成已被证明的电气结果（见下方的边界声明）。`artifact_sha256` 对交付文件本身做哈希，因此防篡改测试（§9）能检出任何修改，而不只是那些同时破坏了 DRC 的修改。

**证书签名所担保的内容**：工具签名的证书担保的是"该工具版本在这些输入哈希上运行并产生了这个输出哈希" —— 即完整性与来源，**而非**人工批准。人工决策单独、逐条地担保：`patches_applied` 和 `waivers_applied` 中的每一项都带有锚定在 trust.lock 上的人类签名（§4.7）。

**验证边界声明**：证书所证明的是 —— 布局满足意图中的每一条约束、DRC 干净（0/0，已签名豁免除外）、以及直流层面的供电压降符合规格。**去耦/回路类约束的电气目的（高频瞬态、交流阻抗）不在验证范围内**；其有效性依赖于模板库中经工程师验证的经验规则，属于"信任模板"而非"验证结果"（交流验证是长期目标，见 §10 非目标）。证书中的 `verification_scope` 字段把这条边界写死在代码里。

### 4.6 豁免机制

"警告即错误"唯一的、被认可的例外通道：

- 豁免是 `waivers.yaml` 中一条**已声明、有作用域、已签名**的条目：`{id, rule, scope (net/ref/region), justification, signed_by, date, fingerprint}`；
- **白名单**：只有可豁免的规则才能豁免。初始白名单：`silkscreen_overlap`、`silkscreen_clearance`，以及任何显式标记 `waivable: true` 的规则包条目。**`courtyard_overlap`（庭院重叠）被刻意排除在外** —— 重叠可能意味着真实的物理碰撞。ERC 属性完整性错误、PDN 硬失败、间距/线宽违规，以及任何不在清单上的内容，**都不可豁免**；
- **绑定 —— 违规指纹**：每条豁免绑定到**具体违规的指纹**（规则 + 位号 + 几何哈希），而不是整个输入的哈希。其他位置的无关编辑不会使其失效（这样人们就不必因此把豁免期越缩越短）；一旦被豁免的几何发生改变，指纹立即失效，过期豁免即为验证错误。可以额外加一个可选的 `expires` 日期，但绝不能取代指纹；
- **签名**：`signed_by` 锚定在 trust.lock 中（§4.7），不是自证；
- 豁免在验证时消费：被豁免的违规不阻断交付，但每一处被应用的豁免都**记录在证书中**（`waivers_applied`）；
- 测试用例：KiCad DRC 的丝印重叠警告 —— 按位号逐个豁免并写明理由，而不是关掉这项检查。

### 4.7 trust.lock（单一信任锚点，外部签名）

系统中的所有信任声明（模板评审状态、豁免签名、补丁审批、证书密钥身份）都锚定在一个机制上：项目根目录下、由**人维护的哈希锁文件** —— **外加一个对它的分离式签名**。

```yaml
templates:
  - {name: buck_v2, version: "1.3.0", sha256: "…", reviewer: "yg", reviewed: "2026-09-12"}
waivers:
  - {id: W-003, sha256: "…", signed_by: "yg"}
approvals:
  - {patch_sha256: "…", approver: "yg", date: "2026-10-18"}
signing:
  certificate_key: "ssh-ed25519 AAAA… (tool key, integrity only)"
```

**威胁模型（明确声明）**：假定的攻击者是一个 agent（例如 Claude Code），拥有**项目目录以及 OS 用户配置文件**的**写权限** —— 因为这类 agent 通常以 OS 用户身份运行，一个位于外部的公钥文件（如 `~/.config/pcbflow/trusted_keys`）虽然*可被访问，但单靠它并不充分*：agent 可以追加自己的公钥并重新签署锁文件。因此信任的根基在于**人的私有签名密钥在没有人的参与时不可用**。可接受的安排，按强度从高到低：

1. **硬件令牌**（例如 FIDO2/PIV 支撑的密钥）：签名需要物理触碰 —— agent 根本无法签名；
2. **受口令或确认控制的密钥代理**：签名时提示人类；
3. **CI 托管信任**：trust.lock 在合并时由 CI 签名；本地副本以只读方式对照 CI 公钥验证，本地 agent 永不持有可签名的密钥。

**密钥轮换与吊销**：轮换人的密钥意味着要把新公钥加入校验方的信任集合，并重新签署 trust.lock；密钥泄露后通过带日期的吊销条目吊销，此后凡由它签署的锁文件或审批一律无效，必须用新密钥重签。吊销历史与信任公钥集合存放在一起（在项目之外）。

机制细节：

- 引擎在读取文件中的任何内容之前，先用信任公钥集合校验分离式签名（`trust.lock.sig`），并拒绝未签名或签名无效的锁文件；
- AI 可以起草模板、豁免和补丁，但在人签名之前，草稿的哈希并不在已签名的 trust.lock 中 —— **自证不可能**；
- `emit` 拒绝 (name, version, hash) 三元组缺失的模板；验证同样拒绝豁免；`--approve` 把审批记录进 trust.lock（需要人用密钥重新签名 —— 因此该审批命令是交互式的）；证书使用 trust.lock 中指名的工具密钥签名，仅担保完整性（§4.5）；证书记录 `input_hashes.trust_lock`，使确切的信任状态成为可复现输入集的一部分；
- 建议通过版本控制中的签名提交来维护 trust.lock（免费获得历史与作者归属），但引擎校验的机制是那个分离式签名。

---

## 5. CLI 规范

```text
pcbflow erc    demo.kicad_sch                                # property validation
pcbflow emit   demo.kicad_sch -o intent.json                 # extract design intent (incl. preflight feasibility check)
pcbflow place  demo.kicad_pcb --intent intent.json --patterns patterns/ -o placed.kicad_pcb
pcbflow route  placed.kicad_pcb --engine freerouting --rulepacks rules/ -o routed.kicad_pcb
pcbflow pdn    routed.kicad_pcb --intent intent.json --report pdn.json
pcbflow verify routed.kicad_pcb --intent intent.json         # standalone checker (works on human-edited boards)
pcbflow build  demo.kicad_pro --escalation escalation.yaml   # full auto closed-loop delivery
pcbflow build  --approve patch.json                          # phase 2: sign approval, apply patch, resume
```

**输出约定**：所有命令只向 stdout 输出 JSON；诊断信息走 stderr。

**退出码**：

| 码 | 含义 |
| --- | --- |
| 0 | 通过（build 场景下：已产出 0/0 交付物 + 证书） |
| 1 | 验证失败（ERC / 预检 / DRC / PDN 未通过） |
| 2 | 约束不可行（授权链耗尽，或闭环未收敛；输出带 `kind: infeasible` 的 infeasibility.json，不产出交付物） |
| 3 | 工具 / I/O 失败（崩溃、输入无法解析、外部工具失败）—— 让 agent 能区分"不可行"和"崩了" |
| 4 | 等待补丁审批（需要执行影响原理图的动作；输出带 `kind: approval_pending` + 机器可执行补丁的 infeasibility.json） |

### 5.1 build 交付约定

交付保证只有一种交付状态；各个不交付退出码承载彼此不同、机器可分辨的含义：

- **exit 0** → `deliver/` 目录：`routed.kicad_pcb` + `certificate.json`。证书基于对输出文件的重新解析验证；
- **exit 2** → `infeasibility.json`（`kind: infeasible`）：阻塞原因、已耗尽的授权。人回到原理图去修改属性或扩大授权；
- **exit 4** → `infeasibility.json`（`kind: approval_pending`）+ `patch.json`：有影响原理图的动作在等待人工决策。通过 `build --approve` 批准（重新签名 trust.lock、带反向标注地应用补丁、恢复构建），或者拒绝并改为修改原理图；
- 任何非零退出下，引擎**可以**输出 `debug/partial.kicad_pcb` —— 已达到的最远状态 —— 其元数据中明确标记 `_DEBUG_NOT_A_DELIVERABLE`，只允许写入 `debug/`，绝不写入 `deliver/`，也绝不由证书签名。保证依然成立：任何半成品都不会进入 `deliver/`。

### 5.2 闭环逻辑（`build` 内部）

```text
erc → emit(+preflight) → place → route → pdn → full verification (re-parse files)
       ↑ infeasible → reject          │
       └────── violation → repair / degrade / consume authorization → local re-place + re-route ←┘
                              (constrained by termination conditions, see below)
```

**布线失败 → 布局反馈**：当 `route` 在某个区域失败（不可布线网络、拥塞超阈值）时，失败会作为该区域的拥塞约束回传给 `place` —— 布局可以在那里重新安排未锁定的器件 —— 在消费任何布线级授权之前。布线失败不是只靠授权就能付清的代价。该反馈是**确定性的**（同样的布线失败 → 同样的拥塞约束），并且**每一轮反馈都计为一次循环迭代**，纳入下面的 N/K 收敛守卫 —— 否则布局↔布线的振荡会逃出终止性证明。

**锁定器件保全**：在修复/替换的各轮迭代中，标记为 `locked` 的器件（锚点，以及任何由人手工布局并锁定的器件 —— 包括被手工编辑过、再走一遍本闭环的板子）永不移动。

**终止条件（满足以下任一条即退出循环）：**

1. 完整验证 0/0（已签名豁免除外）→ exit 0，签署证书；
2. 授权链耗尽，或下一个动作落在 `forbidden` 中 → exit 2，输出 `infeasibility.json`（`kind: infeasible`）；
3. 下一个动作影响原理图 → exit 4，输出 `infeasibility.json`（`kind: approval_pending`）+ `patch.json`；
4. **收敛判据**：单个阶段最多迭代 N 次（默认 20，可配置，包含 route→place 反馈轮次）；若连续 K 次迭代（默认 3）总违规数毫无下降 → 判定为不收敛，exit 2，`infeasibility.json` 中的阻塞原因即剩余的违规。

每一轮动作执行（权重调整 / 降级 / 布线级修复 / 授权消费）都记入证书，使整个闭环完全可审计。

---

## 6. Python API（CLI 只是薄封装）

```python
from pcbflow import Schematic, Board, Intent, Placer, PdnAnalyzer

sch = Schematic("demo.kicad_sch")
erc = sch.check_pcb_attrs()          # ERC: returns violations; reject if not ok
assert erc.ok, erc.report()

intent = sch.emit_intent()           # → Intent; includes preflight feasibility check
board = Board("demo.kicad_pcb")

result = Placer(intent, patterns="patterns/").solve(board)
# PlacementResult(placed, degraded=[...], failed=[], quality={...})
board.save("placed.kicad_pcb")

pdn = PdnAnalyzer(board, intent).run()
# pdn.drops / pdn.violations / pdn.suggest()
```

文件解析使用现成的、有人维护的 KiCad 格式库（只要有库能覆盖目标 KiCad 版本），而不是手写解析器；DRC/ERC 使用 `kicad-cli` 作为检查器（§7.3）。格式/API 差异被钉死在一个声明的 KiCad 版本上，并记录在证书中。

---

## 7. 引擎内部设计要点

### 7.1 预检（`emit` 阶段 —— 静态可行性检查）

预检拒绝带有三种 `kind` 标签之一，且只有第一种声称自身可靠（sound）：

**`kind: proven` —— 可靠拒绝（可证明不可行；构造上不存在误拒）：**

- **逃逸可行性**：在当前层数 + 线宽规则下，BGA/QFN 引脚是否有逃逸路径。该检查使用真实问题的**乐观松弛**（忽略其他器件的拥塞，假设过孔位置理想）—— 连*乐观*松弛都失败，就证明不存在逃逸，这正是该拒绝可靠的原因；
- **PDN 最坏情况**：沿理论最短路径估算；如果连理论最优都超过 `max_drop`，直接拒绝；
- **制程能力检查**：每个网络所需的宽度/间距/过孔规格都在 `rules/fab_*.yaml` 的 `applied` 限制之内；
- **授权链合格性判定**：每条降级链都必须终止于一个**通过预检的终止动作** —— 依据上述可靠边界来检查（在降级距离下新封装是否有空间；在新制程规则包下、新层数时布线是否有逃逸能力）。链尾不合格就在这里被拒绝，而不是留到运行时才发现。合格性判定是边界检查，不是充分性证明 —— 因此即使在链尾仍可能出现 exit 2。

**`kind: policy` —— 确定性策略拒绝（既非可证明的不可行，也非启发式；该设计超出了本系统接受的范畴）：**

- **范围包络强制执行**：器件数量、层数、最小间距超出 §12 的包络；
- **规则覆盖检查**：存在未被规则包 + KiCad 默认值覆盖的网络（需要补充规则，或按 §4.6 给出已签名的豁免）。

策略拒绝是精确的（不存在需要跟踪的误拒率），但它们说的是"超出范围"，而不是"不可行" —— 原因字符串会说明是哪一种。

**`kind: heuristic` —— 可调启发式（可能误拒 —— 会被跟踪和调优）：**

- **面积预算**：Σ（器件封装 + 最小间距 + 组内从属件面积）≤ 可用板面积 × 0.7；
- **拥塞估算**（在可用时）。

**误拒率**（本可接受的板子被挡回去，例如被 0.7 这个系数挡下）只针对启发式被作为一等指标跟踪（§9）；该系数可调。

预检失败 → 在原理图阶段就拒绝，输出机器可读的原因（哪条约束、超出多少，`kind: proven|policy|heuristic`），**不进入求解**。

### 7.2 `place`（布局求解器）

决策顺序（硬约束优先的求解器，而不是无信息的退火）：

1. 锚定器件（连接器 / 按键 / 安装孔）—— 由 `anchor` 属性锁定，优先级最高；
2. 核心 IC + 从属组（去耦电容通过 `belongs_to` 吸附到宿主距离约束内，尊重引脚组的 `coverage`，与宿主一起处理）；
3. 模式实例按其模板的参考布局与原点形式（内部宿主或挂接到引脚，§4.3）作为刚体放置；
4. 通用器件按飞线聚类填补空位；
5. 资源竞争时（空间不足），沿降级链降级；降级耗尽后，消费布局级升级授权；授权也耗尽 → exit 2（若下一个动作影响原理图，则 exit 4）。

**质量指标**（约束满足是底线而非目标）：求解器上报总线长、最大去耦回路面积、过孔数估算，以及各区域的拥塞估算；这些记入证书的 `reported` 块，并与金标准板子（§8 M3、§9）做对比跟踪。来自 `route` 的布线失败反馈会作为区域性拥塞约束重新进入布局（§5.2）。

随机性：固定种子（记录在证书中）。

### 7.3 `route`

M1 使用外部 Freerouting（导出 DSN → 布线后重新导入）；后续版本可能自研（迷宫算法 + 拆线重布 + 协商器）。布线规则来自板型规则包 + KiCad 默认值（见 4.3.1），并在导出 DSN 时同步翻译。

**DRC/ERC 执行**：布线后的 DRC 和 ERC 通过 **`kicad-cli`** 运行 —— 与设计师自己 KiCad 流程使用的是同一个检查器（制造商会在此之上再跑他们自己的 DFM；本系统并不声称能替代它）。由此带来两个后果：

- 引擎通过一条**独立于 DSN 翻译的代码路径**，从制程规则包 + 规则包生成 KiCad 板级设置和自定义规则（间距、线宽、过孔规格）—— 否则 DRC 就只是在检查布线器自己的假设是否自洽；
- KiCad DRC **不检查**回流路径；本系统在布线后验证的是：间距/线宽/过孔合规（kicad-cli DRC）、逐网络连通性，以及本引擎实现的规则包专属检查（覆铜存在性、禁布区合规、模块级规则）。回流路径质量只能通过模板库中的经验规则被间接覆盖，它属于 §4.5 验证边界声明的一部分。

### 7.4 `pdn`（直流 IR 压降推断）

1. **铜箔离散化**：走线按 `R = ρ·L/(W·t)` 离散，其中 `t` 取自声明的层叠铜厚，`ρ` 经温度降容；覆铜多边形被网格化为片电阻单元；过孔电阻/电流限制取自有引用来源的数据（制造商数据手册 / IPC-2152），多过孔按并联计算；
2. **电流源 / 汇**：供电入口（连接器 / LDO 输出）为源；每个受电引脚按 `pcb.current_draw.max`（最坏情况）作为汇，用于压降的通过/失败检查，按 `.typ` 用于电流密度/热估算；
3. **求解**：MNA 节点分析（线性方程组，数百节点，数秒级）；
4. **输出**：逐引脚压降、逐段电流密度、过孔电流；与 `max_drop` 比对；
5. **违规修复**：沿授权链消费**布线级动作** —— `widen_trace`（按步长加宽，有最大线宽）→ `via_parallel`（最多到 `max_count`）→ `local_pour`；每一步只对受影响的网络重新布线；授权耗尽 → exit 2；
6. **精度验证**：M2 用**对同一铜箔几何的独立 FEM 求解**交叉校核本求解器（不是手算 —— 手算共享同样的建模误差），目标偏差 <20%。

V1 范围：**仅直流 IR 压降 + 过孔电流密度**。交流阻抗 / 平面腔体共振不在范围内（近似模型误差过大；推迟到长期路线图）。

### 7.5 验证

交付前，**重新解析**输出的 `.kicad_pcb` 并运行完整验证：

- **匹配**：封装通过其 KiCad **`path` 字段**与意图匹配（图页路径 + 符号 UUID —— 对重新标注和人工编辑都稳健）。没有原理图路径的封装必须出现在意图的 `mechanical` 列表中；**任一方向上未匹配的封装都是错误**，绝不跳过；
- **约束检查**：布局约束（`max_dist`、`side`、覆盖度、刚体完整性、锚点、禁布区、高度）由一个**与布局器不共享任何几何代码的独立约束检查器**验证 —— 这与 DSN 翻译和 DRC 之间所要求的独立性同理（§7.3）。变异测试保证它诚实（§9）；
- **ERC + DRC + PDN**：通过 `kicad-cli` 和 PDN 求解器（在最终几何上重跑）；
- 只有当一切都是 0/0（已签名豁免除外）时，才签署证书并产出 `deliver/`。

`pcbflow verify` 把同一套检查独立暴露出来，因此人工编辑过的板子可以随时对照某个 intent.json 做验证 —— 在 `place`/`route` 成熟之前的很长一段时间里，它可以当作手工设计板子的约束检查器。

---

## 8. 里程碑

| 里程碑 | 内容 | 验收标准 |
| --- | --- | --- |
| M0 | 冻结 `intent.json` schema v0.4 + 属性约定。**Schema、CLI 和文件格式被拆分到独立的版本化规范**（`spec/` 目录：intent-json、patterns、rule packs、fab packs、certificate、trust.lock、CLI），使本 PRD 在格式演进期间保持稳定。**冻结之前**：为 2–3 块真实板子手写 intent.json —— 其中一块是 VDD 引脚分布在多个侧面的 MCU 板 —— 用现实情况对 schema 做一次冒烟测试 | 规范文档 + JSON Schema 校验器；手写的 intent 文件通过校验，并且确实可以手工写出来 |
| M0.5 | **Freerouting 预研**（优先化解风险最大的依赖）—— **在 M0 定稿之前**执行，因为其结论可能改变升级（escalation）schema | 书面回答：(a) 固定种子下布线输出是否逐字节可复现？(b) 能否在尊重已有锁定走线的前提下只重布选定的网络（`widen_trace`/`via_parallel`/`local_pour` 都需要这个能力）？(c) DSN/SES 往返会丢失什么（规则、覆铜、禁布区）？(d) 既有覆铜如何处理？结论反馈到 §7.3 和升级设计 |
| M1 | `erc` + `emit`（使用有人维护的 KiCad 格式库） | 对 3 个测试项目：每一个缺失的必声明属性都被抓到；从合法项目导出的 intent.json 通过 schema 校验 |
| M2 | `pdn` 直流求解器 | 在一块已知的手工布线板子上：压降计算与**对同一几何的独立 FEM 求解**偏差 <20%；瓶颈段被正确识别 |
| M3 | `place` 最小可用版本（优先级求解器 + 降级） | 在测试集上：100% 约束满足，或正确地 exit 2/4；固定种子下可复现；上报质量指标，且落在 §12 为金标准板设定的区间内 |
| M4 | `route`（Freerouting 桥接）+ `build` 闭环 + 证书 | 端到端：测试项目用一条命令产出 0/0 交付物；不可行项目正确 exit 2；待审批项目正确 exit 4 |

开发顺序的理由：M0.5 把假设最多、验证最少的依赖（Freerouting 确定性、选择性重布、DSN/SES 保真度）前置，并且它的结论还来得及在冻结前重塑 schema；手写 intent 的练习能抓出任何评审都抓不到的 schema 摩擦点；M1 不依赖任何求解器，是验证数据规范最快的方式；求解器实现一旦接口稳定就可以迭代和替换。

---

## 9. 测试策略

- **金标准测试集**：若干块手工设计并验证过的板子 → 反推约束 → 将引擎输出与手工版本对比。由于从板子反推出来的约束天然被满足，该集合被拆分为：**校准板**（用于推导约束/默认值）和**留出板**（用于评估）。优先选择许可证干净的开放硬件设计。按 §12 的区间，对照手工板跟踪**质量指标**（线长、回路面积、过孔数、拥塞）—— 而不只是通过/失败。语料库构建是已登记的工作项（附录 A #8）；
- **针对独立验证器的变异测试**：以*保持 DRC 干净*的方式扰动金标准板子 —— 把一个电容推到 `max_dist` 之外、破坏引脚组的 `per_pin` 覆盖、破坏刚体的内部几何 —— 并要求约束检查器把每一项都判为失败。一个能让变异板子通过的验证器，说明它与布局器共享了过多逻辑；
- **信任测试**：未签名或被篡改的 trust.lock → 引擎拒绝；仅用只存在于本地用户配置（而非受保护的人类密钥）中的密钥签名的锁文件 → 在安排 1–3 下引擎拒绝（§4.7）；伪造了 `reviewed` 字符串但锁文件中无对应条目的模板 → `emit` 拒绝；过期补丁（输入哈希不再匹配）→ `--approve` 拒绝；
- **AI 预填评估**：在标注过的原理图上度量角色推断的**精确率与召回率**；ERC 拓扑交叉校验（§4.1）能抓出盖章式误声明；
- **对抗用例**：刻意制造资源竞争（多个电容争抢空间、多侧 VDD 引脚组）、悬空归属、网络不匹配、符号/旁挂文件属性冲突、未绑定的机械封装；验证 ERC/预检的拦截率达到 100%；
- **闭环终止测试**：构造不可行输入和 route→place 振荡用例；验证循环总是在有限轮次内 exit 2/4（不会挂死）；
- **可复现性测试**：相同输入 + 相同种子 → 两次运行产生逐字节相同的输出文件。这要求确定性 UUID 生成，且发出的文件中不含墙钟时间戳；证书记录工具版本与输入哈希（含 trust.lock），使"相同输入"这一说法可被检验；
- **预检误拒跟踪**：对一批可行、此前已成功构建的板子跑预检；仅针对**启发式**类拒绝（§7.1）—— 一个 `proven` 拒绝若误拒了任何东西就是 bug，而 `policy` 拒绝则确如其字面所说；
- **证书可信度测试**：在*不破坏 DRC*的前提下篡改输出文件（例如挪动一个丝印位号）—— 验证仍必须通过 `artifact_sha256` 检出它；
- 引擎测试**完全不依赖 AI 翻译层**。

---

## 10. 边界与非目标

| 非目标（不在 v1 范围内） | 原因 |
| --- | --- |
| 高速信号（DDR / USB3 / RF）的长度匹配 / 阻抗控制 | 需要交流仿真和拓扑约束系统；推迟到后续版本 |
| 交流阻抗 / 目标阻抗验证 | 近似模型误差过大、会产生误导；去耦类约束的有效性由模板库中的经验规则背书（见 4.5 验证边界） |
| 全自动原理图设计 | 本系统从原理图属性出发；它不替代电路设计 |
| 替代制造商 DFM | `kicad-cli` DRC + 制程规则包只是对可制造性的近似；制造商自己的 DFM 仍是最终权威 |
| 未记录的警告级输出 | 每一处例外要么是错误，要么是记入证书的已签名豁免（§4.6）；不存在"人可以忽略"的静默层级 |

| 硬边界（永不发生） | 说明 |
| --- | --- |
| 引擎越权 | 禁止项（板框、锚点位置）永不被引擎触碰 |
| 几何猜测 | AI 不参与布局或布线的任何几何决策 |
| 带残留交付 | 任何半成品都不会进入 `deliver/`；失败状态的几何只能以显式标记的 `debug/` 产物存在（§5.1） |
| 静默篡改原理图 | 影响原理图的动作（换封装、改层数、模板变体）需要经两阶段补丁流程由人审批，并带反向标注（§4.2） |
| 自证信任 | 信任声明锚定在分离式签名的 trust.lock 上，其私钥在没有人的参与时不可用（§4.7） |

---

## 11. 风险

| 风险 | 缓解措施 |
| --- | --- |
| 工程师不愿手工填写属性 | AI 预填 + 库侧预置 + 结构化自动推断 + 便于批量编辑的旁挂文件；人只需确认；ERC 作为兜底强制执行 |
| AI 预填变成盖章式敷衍 | 角色推断的精确率/召回率评估；对已声明角色做 ERC 拓扑交叉校验 |
| 铜箔离散化的工程投入 | 单列为 M2 里程碑先行验证（对照独立 FEM 求解）；初期可只支持矩形 / 简单多边形覆铜 |
| 授权链尾仍不可行 | 预检在接受该链之前，先用可靠边界对终止动作做合格性判定；循环收敛判据（含反馈轮次）保证在有限轮次内 exit 2/4，并给出机器可执行的 `suggested_patch` |
| Freerouting 确定性 / 选择性重布 / DSN-SES 保真度 | 在 M0 冻结 schema 之前做 M0.5 预研；若结论为负，则在 M4 之后换成自研布线器；接口不变 |
| 预检启发式过于保守 | 在已知可行的板子上跟踪误拒率；启发式边界可调；proven/policy 拒绝永不调整 |
| AI 误读数据手册导致模板库被污染 | 溯源字段 + 分离式签名的 trust.lock 哈希闸门 + 版本钉死（§4.3、§4.7） |
| Agent 自行签署信任根 | 人类私钥放在硬件令牌 / 受口令控制 / CI 托管（§4.7 威胁模型）；已定义轮换与吊销流程 |
| 制程规则与公开数据脱节 | 制程规则包携带来源 URL + 获取日期 + published/applied 取值对 + 裕量规则（§4.3.2） |
| 布局↔布线振荡 | route→place 反馈是确定性的，且计入 N/K 收敛守卫（§5.2） |
| 验证器与求解器共享 bug | 独立约束检查器（§7.5）+ 变异测试（§9） |
| 低估金标准语料库的工作量 | 语料库构建作为带日期的工作项跟踪（附录 A #8）；它是 M3/M4 验收的闸门 |

---

## 12. 范围包络

V1 面向一个受限的设计类；预检以 `kind: policy` 拒绝来强制执行该包络（§7.1），引擎早早谢绝而不是静默降级：

- **器件数量**：≤ 约 300 个器件；
- **层数**：2–6 层，无 HDI（无微孔 / 无盲埋孔）；
- **最小间距**：≥ 0.5mm（不涉及细间距 BGA 的扇出问题）；
- **信号**：不涉及受控阻抗 / 长度匹配组（§10）；
- **成功指标**（初始值；负责人：项目负责人；将在校准板实测后重新标定，见附录 A）：
  - 在留出测试集上 0/0 交付率 ≥ 80%，按精确通过数量上报 —— 留出语料库必须**≥ 15 块板子**，这个比率才有意义（15 块板上 12/15 和 15/15 是有实质差异的；4 块板上则只是抛硬币）；
  - 相对手工金标准的质量区间：总线长 ≤ 1.3×、过孔数 ≤ 1.5×、最大去耦回路面积 ≤ 1.2×；
  - 在已知可行板子语料库上，预检启发式误拒率 < 10%；
  - 可复现性 100%。

---

## 附录 A：待定问题

显式跟踪；每一项都有负责人和解决载体。**剩余风险现在是实证性的，而非文档性的** —— 本 PRD 冻结在 v1.5；格式演进发生在版本化规范中（§8 M0）。

1. M0.5 的结论 —— Freerouting 逐字节可复现性、带锁定走线的选择性重布、DSN/SES 往返损失、覆铜处理（载体：M0.5 预研，**在 M0 定稿之前**）；
2. 手写 intent.json 练习 —— 2–3 块真实板子，其中包括一块多侧 VDD 的 MCU 板；用于抓出 schema 摩擦点（载体：M0 闸门，负责人：项目负责人）；
3. 哪个有人维护的 KiCad 格式解析库能覆盖钉死的 KiCad 版本（相对于我们必须自持的那一小部分子集）（载体：M1，负责人：项目负责人）；
4. 过孔电阻与电流密度限制的取值：每家制造商以哪个权威来源为准（制造商数据手册还是 IPC-2152），以及按层铜厚的降容表（载体：M2，负责人：项目负责人）；
5. 拥塞估算的定义是否足够好，好到能驱动确定性的 route→place 反馈（载体：M3，阻塞 §5.2 的反馈边）；
6. `debug/partial.kicad_pcb` 对失败诊断是否足够，还是需要一个结构化的失败叠加层格式（载体：M4 自用 dogfooding）；
7. §12 的初始区间（线长 1.3×、过孔 1.5×、回路面积 1.2×、误拒 <10%、语料库 ≥15）都是占位值，待校准板实测后确定 —— 负责人：项目负责人；截止：M3 结束；
8. **金标准语料库构建** —— ≥15 块留出板 + 校准板，每块都需要手写 `pcb.*` 属性；工作量可观，是 M3/M4 验收的闸门 —— 负责人：项目负责人；截止：M3 验收评审之前。

## 附录 B：修订历史

### v1.5

| # | 变更 | 位置 |
| --- | --- | --- |
| 1 | 明确信任威胁模型：攻击者 = 同时拥有项目**和** OS 用户配置写权限的 agent；信任根迁移到"没有人就不可用"的人类私钥（硬件令牌 / 受口令控制 / CI 托管，排序给出）；密钥轮换 + 吊销流程 | P8、§4.7、§9、§10、§11 |
| 2 | 制程规则包存储 `published`/`applied` 取值对并配显式裕量规则；校验器强制 `applied ≥ published`；走线到板框修正为 published 0.2mm | §4.3.2 |
| 3 | 预检拒绝拆分为三种带标签的 kind：`proven`（可靠边界；逃逸检查记录为乐观松弛）、`policy`（范围包络、规则覆盖 —— 是超出范围，而非不可行）、`heuristic`（跟踪误拒率） | §7.1、§9、§11、§12 |
| 4 | 语料库构建（≥15 块留出板 + 校准板、手写属性）登记为带日期的工作项，作为 M3/M4 的闸门 | §9、§11、附录 A #8 |

### v1.4

| # | 变更 | 位置 |
| --- | --- | --- |
| 1 | 信任根：分离式签名的 trust.lock、密钥置于项目之外；证书担保语义 | P8、§4.5、§4.7、§9、§10 |
| 2 | 挂接到引脚的模板原点；翻转语义；相对 `same\|opposite` 层 | §4.1.1、§4.2、§4.3、§7.2 |
| 3 | Exit 4 + `kind` 字段；`patches_applied`；补丁输入哈希绑定 | §4.2、§4.4、§4.5、§5、§5.1、§5.2 |
| 4 | 制程规则包：按层类别的取值、过孔直径/间距、一致性校验 | §4.3.2 |
| 5 | 豁免绑定违规指纹；`courtyard_overlap` 移出白名单 | §4.6 |
| 6 | 预检可靠/启发式拆分 | §7.1、§9、§11、§12 |
| 7 | 无原理图路径的机械封装 | §4.2、§7.5、§9 |
| 8 | 独立约束验证器 + 变异测试 | P6、§4.5、§7.5、§9、§11 |
| 9 | §12 最小语料库 ≥15 块板 | §12、附录 A |
| 10 | PRD 冻结计划：版本化规范、手写 intent 闸门、M0.5 置于 M0 之前；intent.json v0.4 | 头部、§4.2、§8、附录 A |

### v1.3

| # | 变更 | 位置 |
| --- | --- | --- |
| 1 | "已证明可行" → 通过预检合格性判定 | P5、§4.2、§7.1、§11 |
| 2 | 刚性模板语义：宿主原点、镜像、角色枚举匹配、模板变体 | §4.1、§4.2、§4.3、§7.2 |
| 3 | 制程规则包修正；溯源 + 裕量档位；`add_layers` 切换制程规则包 | §4.3.2、§4.2、§7.1、§11 |
| 4 | 两阶段补丁流程；等效性 + 贴装档位检查；固定价格快照 | §4.2、§4.4、§5、§10 |
| 5 | 引入 trust.lock | P8、§3.2、§4.3、§4.6、§4.7、§9、§10、§11 |
| 6 | 证书对输出产物做哈希 | §4.5、§9 |
| 7 | 豁免：白名单、绑定 | P2、§4.6 |
| 8 | 符号/旁挂文件冲突 → ERC 错误 | §4.1、§9 |
| 9 | 引脚组覆盖语义 | §4.2、§7.2、§9 |
| 10 | 修正 kicad-cli 的声明范围；独立的板级设置生成 | §7.3、§10 |
| 11 | 通过 KiCad `path` 字段实现意图↔封装匹配 | §4.2、§7.5 |
| 12 | 升级（escalation）动作参数化 | §4.2、§7.4 |
| 13 | 证书 `verified`/`reported` 拆分 | §4.5 |
| 14 | 收敛守卫中纳入确定性的 route→place 反馈 | §5.2、§9、§11 |
| 15 | 范围包络强制执行；初始阈值 | §7.1、§12、附录 A |

### v1.2

| # | 变更 | 位置 |
| --- | --- | --- |
| 1 | 重写 §0：具体失败案例 | §0 |
| 2 | 交付标准重新命名 | 头部 |
| 3 | 终止动作 + 预检检查；引入反向标注 | P5、§4.2、§7.1、§10、§11 |
| 4 | exit 2 调试产物 | §5.1、§10 |
| 5 | 引入豁免机制 | P2、§4.6、§4.5、§7.1、§10 |
| 6 | 刚性模板参考布局；模板溯源 | §4.2、§4.3、§7.2、§11 |
| 7 | UUID + 图页路径标识；宿主类型 | §4.2 |
| 8 | M0.5 Freerouting 预研；证书中记录工具版本 + 输入哈希 | §4.5、§8、§9、§11 |
| 9 | 布局质量指标；route→place 反馈 | §4.5、§5.2、§7.2、§8 M3、§9 |
| 10 | 层叠 / 制程规则 / 禁布区 / 高度输入；修正回流路径的 DRC 声明 | §3.2、§4.3.2、§7.1、§7.3、§7.4 |
| 11 | kicad-cli DRC/ERC；采用有人维护的解析库 | §6、§7.3、§8 M1 |
| 12 | 必声明 vs 可默认属性；旁挂文件；角色↔拓扑 ERC | §4.1 |
| 13 | 重新表述分压器裁定 | §4.1.1 |
| 14 | 自动归属覆盖电源路径上的串联元件 | §4.1.1 |
| 15 | `current_draw` max/typ；M2 FEM 交叉校验 | §4.1、§4.3.2、§7.4、§8 M2 |
| 16 | 统一动作词汇表 | §4.2、§4.3.1 |
| 17 | CLI 标志拆分；退出码 3；`pcbflow verify`；锁定器件保全 | §5、§5.2、§7.5 |
| 18 | infeasibility.json 中的 `suggested_patch` | §3.1、§4.4、§11 |
| 19 | 留出板；质量指标；预填精确率/召回率；误拒跟踪 | §9 |
| 20 | §12 范围包络；附录 A 待定问题 | §12、附录 A |

### v1.1

| # | 变更 | 位置 |
| --- | --- | --- |
| 1 | `belongs_to` 只表达物理服务；网络一致性在交互环节解决 | §4.1 |
| 2 | 循环终止条件 | §5.2、§9、§11 |
| 3 | 设计规则来源：KiCad 默认值 + 板型规则包 | §3.2、§4.3.1、§5、§7.1、§7.3 |
| 4 | `escalation` 中的布线级修复动作 | §4.2、§7.4 |
| 5 | `verification_scope` 字段与边界声明 | §4.5、§10 |