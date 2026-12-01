---
name: "semiconductor-equipment-tender-opportunity-query"
version: "1.0.0"
display_name: "半导体设备招投标商机查询"
display_name_en: "Semiconductor Equipment Tender Opportunity Search"
author: "skill的打造项目"
description_zh: "查询光刻与曝光、刻蚀、薄膜沉积、离子注入、扩散氧化、清洗、CMP、涂胶显影、量测检测等晶圆制造设备，以及划片、固晶、键合、塑封、测试、分选、探针台等封装测试设备的招中标线索，覆盖整机、成套产线、厂务配套、零部件、改造维保和二手翻新设备。默认全国近30天第1页，按需核验工艺工序、适用晶圆尺寸、产能与均匀性缺陷控制、真空洁净、自动化接口、厂务与场地条件、安装调试、工艺验收及价格口径；区分设备采购与芯片、晶圆、材料、EDA软件及设计服务，不把电子整机组装设备、通用实验室仪器或纯耗材采购默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
description_en: "Find tender, award and procurement leads for semiconductor fabrication and packaging tools: lithography, etch, CVD/PVD/ALD deposition, ion implantation, diffusion furnaces, wafer cleaning, CMP, coat and develop, metrology, dicing, bonding, molding, testers, handlers and probe stations. Covers tools, lines, facilities, parts, retrofit, maintenance and used equipment. Default to page one nationwide for the past 30 days. On request, verify process step, wafer size, throughput, uniformity and defects, vacuum, cleanliness, automation interfaces, utility and site conditions, installation, commissioning, acceptance and price basis. Keep equipment purchases distinct from chips, wafers, materials, EDA software, design services and assembly gear. Analysis defaults to six calendar months with sample limits; keyword matches do not prove eligibility or an open opportunity."
description: "查询光刻与曝光、刻蚀、薄膜沉积、离子注入、扩散氧化、清洗、CMP、涂胶显影、量测检测等晶圆制造设备，以及划片、固晶、键合、塑封、测试、分选、探针台等封装测试设备的招中标线索，覆盖整机、成套产线、厂务配套、零部件、改造维保和二手翻新设备。默认全国近30天第1页，按需核验工艺工序、适用晶圆尺寸、产能与均匀性缺陷控制、真空洁净、自动化接口、厂务与场地条件、安装调试、工艺验收及价格口径；区分设备采购与芯片、晶圆、材料、EDA软件及设计服务，不把电子整机组装设备、通用实验室仪器或纯耗材采购默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
examples_zh:
- "查询江苏近30天半导体设备招投标商机，先展示第1页，按前道晶圆制造、后道封装测试和厂务配套分类。"
- "核验我提供的刻蚀机采购公告，整理工艺工序、适用晶圆尺寸、产能与均匀性、真空洁净、自动化接口、厂务条件、安装调试验收和价格口径。"
- "分析半导体设备招中标情况，未指定时间时默认近6个月，区分整机、零部件、厂务配套、改造维保和二手设备，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find semiconductor equipment tender opportunities in Jiangsu from the past 30 days, starting with page one and grouping front-end wafer fab, back-end packaging and test, and facility systems."
- "Check my etcher procurement notice for process step, wafer size, throughput, uniformity and defect control, vacuum and cleanliness, automation interfaces, utility and site conditions, installation, commissioning, acceptance and price basis."
- "Analyze semiconductor equipment tenders and awards, defaulting to the past six calendar months when unspecified, separating complete tools, parts, facility systems, retrofit or maintenance, and used equipment while disclosing sample and amount-comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 半导体设备招投标商机查询

## 定位与能力范围

面向晶圆制造、封装测试、化合物半导体、功率与分立器件、MEMS 及半导体材料相关产线建设单位，查询半导体专用设备采购、产线扩建与技改、厂务配套、维保与中标公告，也可核验用户指定公告或分析有边界的样本。优先处理用户提供的文件或链接；不代替工艺选型、设备选型计算、产能评估、洁净室设计、安全评价或投标资格审查。

- 默认`keyword`为`半导体设备|晶圆制造设备|光刻机|曝光机|刻蚀机|薄膜沉积设备|CVD设备|PVD设备|ALD设备|离子注入机|扩散炉|氧化炉|清洗机|CMP设备|化学机械抛光|涂胶显影|量测设备|检测设备|封装设备|固晶机|引线键合机|塑封机|测试机|分选机|探针台|划片机|晶圆减薄机|半导体生产线|二手半导体设备`。竖线为OR；“清洗机”“测试机”“检测设备”等词可能对应通用工业或实验室设备，必须结合采购标的与工艺用途分类。用户明确工艺环节、地区、晶圆尺寸或排除词时优先，不为补满数量自动翻页或放宽条件。
- 按原文区分前道晶圆制造设备（光刻与曝光、涂胶显影、刻蚀、薄膜沉积、离子注入、扩散氧化与退火、外延、清洗、化学机械抛光、量测与缺陷检测）、后道封装测试设备（晶圆减薄、划片切割、固晶贴片、引线键合或倒装、塑封、测试机、分选机、探针台）以及厂务与自动化配套（真空、超纯水、特气供应、废气处理、洁净室、晶圆搬运与自动化接口）。名称相同但工艺工序、适用晶圆尺寸和配置边界不同的设备不强行归并。
- 区分整机、成套产线、设备模块、零部件与易损件、厂务配套系统、安装改造、备件维保、租赁、二手或翻新设备。公告只写“半导体设备一批”而未列清单时，不自行补齐设备构成。
- 芯片、晶圆、光刻胶、靶材、电子特气等物料或耗材单独采购，EDA 软件与 IP 授权、芯片设计服务、集成电路产品采购，以及 PCB/SMT 电子整机组装设备、通用实验室仪器、普通工业清洗或检测设备，不默认归入半导体设备；用户明确需要时单列场景，并说明与原范围的差别。
- 核验工艺工序与适用晶圆尺寸、设备配置与产能口径、均匀性与缺陷颗粒控制、真空与洁净等级、特气与化学品兼容、自动化与数据接口、防震与场地承重层高、电力超纯水排气等厂务条件、安装就位、工艺验证与验收、备件工具、培训、质保与售后响应。没有原文数据时，不从设备名称反推工艺节点、产能或良率，不从“高精度”“高产能”“智能化”补造参数。
- 分列主机、模块、厂务配套、安装改造、运输吊装、调试验收、工艺验证、培训、税费、备件和维保金额，保留含税/不含税、单机价/成套价和币种。`projectMoney`不自动认定为预算、中标价或合同额；工艺环节、晶圆尺寸、配置边界和交付范围不同不做低价排名。

## 执行模式与默认范围

1. 用户找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；先说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大为全国查询。列表阶段不为补齐技术参数逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 用户要求统计、对比或趋势分析时走分析模式。未指定时间，按Asia/Shanghai从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。没有覆盖全部有效页面时只称“样本分析”，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告ID与发布时间去重；同ID但发布时间不同不自动删除。没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口`scripts/query_bid.py`，需要Python 3.10+标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档v1.112来源已核实，但本包真实API、平台上传安装及真实首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 江苏
python scripts/query_bid.py analysis --area 江苏
python scripts/query_bid.py query --area 江苏 --keyword "刻蚀机|薄膜沉积设备|CMP设备" --dry-run
```

- 凭据仅从`BBIAO_API_KEY`读取，服务地址从`BBIAO_SERVER_URL`读取；未配置服务地址时使用已核实默认域名。`--dry-run`只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用`POST /outer-gateway/bid/SearchProjectForAI`，组合“招标信息,中标信息”；列表日期字段为发布时间。组件验证HTTP与业务状态、页码、记录、`hasNext`及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在“请求10条而响应`pageNumber=0`”的兼容形状。页码、列表、条数、记录与`hasNext`有效时，组件保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别用户要找项目、查中标、核验单项还是做分析；可合理执行时使用上述默认值，不连续追问。
2. 将用户词映射到前道、后道、厂务或配套环节，并保留用户原词。对“半导体设备”“清洗机”“测试机”“检测设备”等歧义词，依据标题、摘要或正文核验采购标的是半导体专用设备而非芯片产品、耗材、软件或通用仪器，不静默归并。
3. 首页先输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、设备类型或工艺环节、证据层级和原文入口。没有正文证据时写“待核验”，不写“公告未披露”。
4. 深度核验时按原文整理工艺工序、晶圆尺寸、产能与均匀性缺陷控制、真空洁净、特气与化学品、自动化接口、厂务与场地条件、安装调试、工艺验证与验收、售后资格和价格构成；更正与主公告冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；前道与后道、整机与零部件、不同晶圆尺寸与配置边界不直接比价。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、下载全部附件或开通监控。

## 推荐输出结构

先简短说明本次地域、实际日期、页次、原始与筛选后条数以及是否仅做列表核验，再给清单：

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 设备范围 | 前道/后道/厂务、工艺工序、整机/成套/模块/零部件/改造维保/二手、证据层级 |
| 技术摘要 | 晶圆尺寸、产能口径、均匀性缺陷控制、真空洁净、自动化接口、厂务条件；未核验写待核验 |
| 商务交付 | 数量、交期、安装场地、调试与工艺验证、验收、质保、金额及口径 |
| 判断边界 | 为什么相关、是否开放参与待核验、关键缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询江苏近30天半导体设备招投标商机，先展示第1页，按前道晶圆制造、后道封装测试和厂务配套分类。
2. 核验我提供的刻蚀机采购公告，整理工艺工序、适用晶圆尺寸、产能与均匀性、真空洁净、自动化接口、厂务条件、安装调试验收和价格口径。
3. 分析半导体设备招中标情况，未指定时间时默认近6个月，区分整机、零部件、厂务配套、改造维保和二手设备，并说明样本覆盖与金额可比性限制。

## 安全与合规

只处理公开或合法授权数据。不把关键词命中、设备类型适配或历史中标当成资格结论、中标保证或技术承诺；不补造工艺节点、晶圆尺寸、产能、均匀性、缺陷颗粒指标、真空洁净等级、自动化接口、厂务条件、验收标准、资格或中标概率。用户准备行动时重新核验有效公告、澄清更正、截止时间、技术附件和资格要求。涉及特气与化学品、真空与高压电气、洁净室与防震、废气废液处理、辐射或激光安全、进出口管制与技术资料保密时，以采购文件、适用法规标准和专业人员意见为准。
