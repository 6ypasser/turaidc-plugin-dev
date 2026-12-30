---
name: turaidc-plugin-dev
description: 面向 TuraIDC 插件的开发、审查、测试与打包，结合官方开发总览、插件契约、后端分层、安全和数据库兼容规范执行。
metadata:
  short-description: TuraIDC 插件开发规范
---

# TuraIDC 插件开发

当用户要创建、修改或审查 TuraIDC 插件时使用本技能。插件工作也应遵循 TuraIDC 开发者总览中的工程、安全、测试和兼容性约束。

## 规范来源与判断顺序

开始前阅读[开发者文档总览](https://docs.turaidc.com/develop/)和[官方插件开发指南](https://docs.turaidc.com/develop/plugins/)。制作独立发行包时再参考[插件包规范](https://docs.turaidc.com/develop/plugins/package-spec)。

遇到规则冲突时按以下顺序核实：

1. 当前运行代码、真实路由和受控测试结果
2. 真实数据库的 information_schema
3. 自动生成的 API 或数据库文档
4. docs/develop 中的规范文字
5. 历史接口习惯和旧蓝图

先记录文档与代码的冲突，再按核实结果实现。自动生成的 docs/develop/database.md 和 docs/develop/api/backend-api-catalog.md 只能通过仓库脚本刷新，不能手工编辑。开发前阅读相关现有插件、接口、测试和工作区状态。保持最小改动，不覆盖用户已有改动。密钥、Token、私钥和生产数据不得进入代码、文档、提交信息或日志。

## 开发流程

1. 确定插件域、目标 TuraIDC 版本和是否涉及前端、数据库、上游协议或调度，选择目录映射。
   - payment → backend/plugins/gateways
   - verification → backend/plugins/certification
   - captcha → backend/plugins/captcha
   - mail → backend/plugins/mail
   - sms → backend/plugins/sms
   - upstream → backend/plugins/servers
   - addons → backend/plugins/addons
   - social → backend/plugins/social
2. 查看目标仓库中同领域的维护中插件、当前接口及相关测试。目录 slug 与 info.slug 保持一致。命名空间按 TuraIDC\Plugins\{StudlyDomain}\{StudlySlug} 约定。
3. 插件根目录至少提供 config.php 和 {Name}Plugin.php。只在需要时添加 lib/、logic/、controller/、src/、依赖描述和测试文件。当前插件体系不使用 .tpl 或 template/，管理端配置页由核心渲染。
4. 入口类提供 execute(array $request): array。具体签名、动作、能力和结果字段以目标版本为准。第三方协议逻辑留在插件 service、library 或 driver 中，通过平台 adapter 转成内部 DTO 或结果类型。
5. 在清单声明元信息和受控配置 schema。用目标安装器、运行时和现有测试辅助方法验证安装和运行行为。
6. 运行受影响范围内的测试或构建。明确报告未运行的检查和原因，不把未执行的命令描述为通过。

## 后端分层与集成边界

- Controller 只负责接收请求、鉴权上下文、调用应用服务和返回响应。第三方请求、复杂业务分支和散落事务放在 Service、Action、Domain Service、Driver 或插件 service。
- 按能力域接口、Provider driver、DTO、统一异常、配置注册和 fake provider 测试替身组织第三方能力。业务 Service 依赖项目内部接口，不依赖 SDK 类型或供应商字段。
- 第三方原始响应必须转换为项目内部 DTO。异常要映射为统一业务异常，用户可见消息使用简体中文，不直接透传供应商原文。
- 回调先经过统一入口完成签名验证、日志、幂等和审计，再分发到具体 provider。日志按项目要求保留 trace_id、provider、能力类型、资源 ID、操作和结果状态，并脱敏。
- 上游 driver 按能力接口逐项声明能力。优先使用 UpstreamDriver 与 Provides* 契约组合，不设计覆盖所有业务的万能接口。Adapter 暴露明确方法，不使用 __call() 动态转发。
- 插件不得注册管理菜单、权限、迁移、任意 API 路由、全局 middleware 或 Laravel Scheduler。controller/ 中的回调适配类不会自动注册路由。
- 安装状态与业务场景绑定是两件事。使用平台绑定解析器和相应绑定表，不增加 selection_setting、syncLegacySettings() 或 settings fallback。
- 插件 action 的运行日志由 PluginRuntimeRegistry 管理。不要为同一运行日志另建业务日志表。

## 清单、加载与配置

标准清单为返回 info 和 config 的 PHP config.php。独立插件包规范也提到可选 plugin.json。只有在目标扫描器与安装器确认支持时才使用 JSON，默认使用 config.php。至少核对以下项目：

- info.domain 属于上面列出的受支持域。
- info.slug 与插件目录名一致，info.key 在对应领域内唯一。
- info.name、info.version、info.entry 有效。入口类存在且有公开的 execute(array $request): array 方法。
- 仅在目标领域契约支持时声明 capabilities 与 driver_binding。
- 配置字段只使用目标管理端和后端校验实际支持的 schema 类型。常见类型包括 text、textarea、number、switch、select、multi_select、radio、checkbox、json、password、url、email、phone、notice、divider 和 readonly。较少使用的字段或条件显示能力应先对照目标版本确认。
- 配置表单只能使用受控组件。不得通过清单注入任意 HTML、JavaScript、Vue、远程组件、iframe、文件上传或富文本内容。

PluginFileLoader 当前会加载 lib/、logic/、controller/，然后加载插件可选的 Composer autoloader、除 config.php 外的根目录 PHP 文件，最后递归加载 src/。声明 interface、trait、enum 的文件先于普通文件加载，但不同文件中的类继承顺序仍可能出问题。大型 PSR-4 插件确有需要时，按目标版本的示例注册只匹配自身命名空间的 autoloader，不接管其他命名空间，也不主动加载业务类。

## 运行与平台集成

入口请求通常包含 domain、slug、key、action、payload、config 和 context。结果通常包含 success、action、message 和 data。实际结构必须从目标版本核实。

- 由平台 adapter 把插件结果转换为对应 DTO 或结果对象。支付回调、订单履约、账务入账和服务开通仍由平台服务层控制。
- 插件的业务配置、全局配置和绑定级覆盖分别遵循平台现有存储边界。不要从旧 settings 推断当前激活 provider。
- 如果插件新增 HTTP API，先确认目标版本的受控路由和 OptionalFeature 机制。插件停用后核心菜单、路由和调度入口不能留下失效引用。
- V2 HTTP API 由平台统一返回 code、简体中文 message、data 和 timestamp。新增接口或核心入口按现有 API 格式和真实路由核对，避免透传第三方结构。

## 密钥、回调与安全

- 签名、HMAC 或令牌密钥为空时，同时拒绝签发和校验。读取、trim() 和“已配置”判断必须使用同一套口径。
- 签名比较使用 hash_equals()，JWT 等令牌校验使用明确的算法白名单。
- 所有回调入口都要验签。传输层无法保证 TLS 时仍需使用 HMAC，并为回调加入时间戳和 nonce 防重放。金额、订单和资源状态以本站已记录数据为准，不无条件信任上游报文。
- WAF 只承担攻击载荷和扫描拦截，不能替代身份认证、授权、越权校验、凭据验证、参数绑定或富文本白名单净化。
- SQL 使用 Eloquent 或查询构造器参数绑定。确需 whereRaw、selectRaw、havingRaw、orderByRaw 或 DB::raw 时，变量走绑定，排序列和方向走白名单。禁止使用 eval、assert、system、passthru、create_function。exec、popen、shell_exec 的变量必须安全转义，unserialize 必须使用 allowed_classes 白名单。
- 凭证、token 等配置使用目标版本支持的 secret => true 或密码字段。敏感值走平台加密存储，管理端详情接口只返回是否已配置和脱敏预览。
- 日志和任务摘要不得包含密钥、token、个人信息、完整第三方请求体或原始响应。只记录必要且脱敏的诊断字段。

## 上游插件专项

- 上游插件使用 domain=upstream，保持供应商 provider key 的独立身份。解析依赖服务、商品绑定和供应商配置，不能把不同协议归并为同一个 provider。
- 新增上游能力时，在插件 service、driver 和 adapter 中分别补充协议实现、能力声明和明确平台方法。至少测试 provider 解析、adapter 方法、关键字段映射和失败降级。
- 以 ZJMF 财务为例，出站插件的 JWT 缓存按 supplier_id + provider_key 隔离，401 按当前 ZjmfAuthManager 规则清理并刷新。该协议与 TuraIDC 的开放 API 是两套独立鉴权，/api/v2/zjmf 和 /api/v2/open 的凭据不可混用。
- 若实现魔方财务上游协议，按该协议的状态语义处理响应。HTTP 200 不等于业务成功，status=200、1001、400、405 各有协议含义，不能套用普通 V2 API 的 code=0 或出站 HTTP 401 语义。
- 上游主动推送并非所有协议都提供。确认目标协议的轮询、回调和 token 生命周期后再实现。
- 任何可能已经在上游创建订单的失败都要落下可幂等检查点，例如账单号、实例号、主机名或不确定标记。按订单加锁并复查，找不到或无法确认时停止自动重试并转人工核实，不能让队列重复下单。

## 数据库和兼容性

插件默认不自行注册迁移。确需改核心数据库时只新增幂等迁移，先检查表、列和索引是否存在，不删除表、列或索引，也不修改或补跑历史迁移。

只要涉及查询、模型、SQL 或迁移，就同时按 MySQL 5.7.44 与 8.x 验证：

- 不使用窗口函数、CTE、JSON_TABLE() 或依赖降序索引的行为。
- 取分组最新行时使用聚合 MAX() 再回连，必要时用主键打破并列。
- 新增首个 TIMESTAMP NOT NULL 列时显式默认值或允许为空。针对旧表更新时防止 MySQL 5.7 的隐式 ON UPDATE 改写。
- 新增索引字段留意 utf8mb4 长度和 5.7 的索引限制。
- 真实表结构以目标环境 information_schema 为准，文档快照只作辅助。

## 前端、配置文案与国际化

只有在插件确实需要前端或用户可见文案时执行本节。管理端使用 Vue 3、TypeScript 和 TDesign Vue Next，官网使用 Element Plus，用户控制台使用 TDesign Vue Next。沿用目标应用已有 API、request/runtime、auth/store 和共享组件，不直接新建 axios 实例，也不直接读写 localStorage 键。

配置 schema、协议字段、状态枚举、动作名、权限码和占位符属于机器契约，不翻译和重命名。纯展示文案按项目 i18n 规则维护，简体中文是词条真源，繁体由既定流程生成，英文人工翻译。含 @ 的 vue-i18n 文案按 linked message 语法处理，邮箱等占位符必须转义或使用既定插值方式。用户可见错误提示使用简体中文，并隐藏第三方原始异常。

## 定时任务与 Hook

插件需要调度时，使用清单支持的 info.extra.schedule_hooks 或 info.extra.scheduled_tasks。不要在插件中注册 Laravel Schedule 或系统 Cron，也不要要求核心无条件调度插件命令。

添加周期任务前核对目标版本的 ScheduledTask 契约、全局唯一且稳定的 key()、有效队列、超时、锁 TTL 和触发规则。当前心跳按 15 分钟槽位执行。名称含“一分钟”或“五分钟”的旧 Hook 不表示实际有相应频率。任务处理应幂等，返回精简且安全的摘要。会产生外部副作用的任务要设计重复执行保护。

Hook 使用受支持名称和公开可调用的方法，并实现目标版本要求的契约。验证安装启用时的声明校验和运行时行为。Hook 出错应服从平台定义的隔离策略，不得破坏主调度流程。

## 验证与本地联调

按改动范围先定向验证，再全量验证。若仓库存在统一入口，优先运行 pnpm run verify:changed，必要时先用 pnpm run verify:changed -- --dry-run 查看选择结果。后端插件行为可使用：

- cd backend; php artisan test tests/Feature/AdminIntegrationPluginControllerTest.php tests/Feature/PluginRuntimeRegistryIntegrationTest.php
- cd backend; php artisan test tests/Unit/ScheduleHookServiceTest.php tests/Feature/PluginSimulationTest.php
- cd backend; php artisan test tests/Feature/MultiSmtpRoundRobinPluginTest.php
- cd backend; php vendor/bin/phpunit tests/Feature/PluginMakeCommandTest.php
- cd backend; php artisan test --testsuite=Plugins --testsuite=Unit
- 插件自有测试按目标仓库 phpunit.xml.dist 执行
- 管理端改动使用 cd frontend-admin-v3; pnpm run build

测试数据库使用 idc_test。先导入目标分支的 database/schema/mysql-schema.sql，再执行 php artisan migrate --env=testing --force。测试命令要确保使用 testing 环境，避免把开发库连接失败误判为代码失败。数据库不可达时，明确报告未覆盖风险。测试顺序建议是后端定向测试、前端构建、本地联调冒烟和人工回归。发布前再跑后端全量测试与受影响前端构建。

本地联调统一使用 127.0.0.1。后端使用 php artisan app:serve，需要调度时按目标分支启动 php artisan app:serve --with-schedule --without-vnc。不要使用 php artisan serve 代替项目入口。记录分支、提交哈希、环境、数据库基线、测试结果和跳过项。

对 manifest 校验、入口调用、错误映射、密钥脱敏、回调边界、调度注册、上游幂等和权限边界按改动择需覆盖。高风险集成优先覆盖成功、参数异常、供应商异常、重复回调、权限不足和不确定失败。

## 独立发行与文档

制作独立插件仓库时遵循当前[插件包规范](https://docs.turaidc.com/develop/plugins/package-spec)。

- 仓库根目录就是插件包根目录。发行 ZIP 只有一个与 slug 完全同名的顶层目录。
- slug 使用全局唯一的 snake_case 格式。发布前检查内置插件和市场中的同名 slug。
- 版本采用语义化 MAJOR.MINOR.PATCH，manifest info.version 与 v{version} Git tag 对齐。
- 提供精炼的插件 README.md、插件自己的 LICENSE 和适当的测试。说明用途、支持的 TuraIDC 版本、配置、动作、外部服务依赖和限制。
- 不提交 vendor/ 或运行时文件。需要依赖时提供适合发行的依赖描述及锁定信息。独立许可的插件避免复制 TuraIDC 核心实现，许可边界不确定时标明并交由法律专业人士判断。
- 在 TuraIDC 仓库中，可考虑 php artisan plugin:make {domain} {slug} --name="..." 生成骨架。使用 --provider、--task、--force 前先确认目标分支的命令选项。--force 会覆盖已有目录。
- 若要加入官方市场，先发布 GitHub Release，再按官方索引的审查流程提交仓库、tag，建议附对应 commit SHA。该流程独立于发布本技能仓库。

对尚未验证的 TuraIDC 版本兼容性明确说明。需要查询安全、数据库、上游联调或测试细节时，读取 references/develop-overview.md 中对应章节。
