---
name: turaidc-plugin-dev
description: 面向 TuraIDC 插件的开发、审查、测试与打包，依据当前插件契约和安全边界执行。
metadata:
  short-description: TuraIDC 插件开发规范
---

# TuraIDC 插件开发

当用户要创建、修改或审查 TuraIDC 插件时使用本技能。

## 规范来源与版本

开始前阅读 [官方插件开发指南](https://docs.turaidc.com/develop/plugins/)。制作独立发行包时再参考[插件包规范](https://docs.turaidc.com/develop/plugins/package-spec)。若目标版本的文档与实现存在差异，以目标 TuraIDC 分支代码、安装器和现有插件测试所体现的运行契约为准，并记录兼容性假设。不要整段复制官方示例，按目标需求实现必要内容。

## 开发流程

1. 确定插件域和目标 TuraIDC 版本，选择目录映射。
   - payment → backend/plugins/gateways
   - verification → backend/plugins/certification
   - captcha → backend/plugins/captcha
   - mail → backend/plugins/mail
   - sms → backend/plugins/sms
   - upstream → backend/plugins/servers
   - addons → backend/plugins/addons
   - social → backend/plugins/social
2. 查看目标仓库中同领域的维护中插件、当前接口及相关测试后再确定实现方式。目录 slug 与 info.slug 保持一致，命名空间按 TuraIDC\Plugins\{StudlyDomain}\{StudlySlug} 约定。
3. 插件根目录至少提供 config.php 和 {Name}Plugin.php。只在需要时添加 lib/、logic/、controller/、src/、依赖描述和测试文件。当前插件体系不使用 .tpl 或 template/，管理端配置页由核心渲染。
4. 入口类提供 execute(array $request): array，具体签名与动作以目标版本为准。第三方协议逻辑留在插件服务或 driver 中，通过平台 adapter 转成业务 DTO 或结果类型。
5. 在清单声明元信息和受控配置 schema。用目标安装器或现有测试辅助方法验证安装和运行行为。
6. 运行受影响范围内的测试或构建。明确报告未运行的检查和原因，不把未执行的命令描述为通过。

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

- 第三方 API 调用放在插件服务、库或 driver 中，不放在 controller 中。
- 由平台 adapter 把插件结果转换为对应 DTO 或结果对象。支付回调、订单履约、账务入账和服务开通仍由平台服务层控制。
- controller/ 中的回调适配类不会自动注册 Laravel 路由。回调路由必须通过平台受控入口，并使用平台的签名校验、幂等、日志和审计机制。
- 插件不得自行注册管理菜单、权限、迁移、任意 API 路由、全局 middleware 或 Laravel Scheduler。
- 插件安装状态与业务场景绑定是两件事。使用平台绑定解析器和相应绑定表，不增加旧式 selection_setting、syncLegacySettings() 或 settings fallback。
- 插件 action 的运行日志由 PluginRuntimeRegistry 管理。不要为同一运行日志另建业务日志表。

## 密钥与诊断信息

凭证、token 等配置使用目标版本支持的 secret => true 或密码字段。敏感值必须走平台加密存储，管理端详情接口不得返回明文密钥。空值是否保留旧密钥按目标版本契约处理。

日志和定时任务摘要不得包含密钥、token、个人信息、完整第三方请求体或原始响应。只记录必要且脱敏的诊断字段。按上游 API 的实际语义处理输入校验、超时、错误映射和幂等。

## 定时任务与 Hook

插件需要调度时，使用清单支持的 info.extra.schedule_hooks 或 info.extra.scheduled_tasks。不要在插件中注册 Laravel Schedule 或系统 Cron，也不要要求核心无条件调度插件命令。

添加周期任务前核对目标版本的 ScheduledTask 契约、全局唯一且稳定的 key()、有效队列、超时、锁 TTL 和触发规则。当前心跳按 15 分钟槽位执行。名称含“一分钟”或“五分钟”的旧 Hook 不表示实际有相应频率。任务处理应幂等，返回精简且安全的摘要。

Hook 使用受支持名称和公开可调用的方法，并实现目标版本要求的契约。验证安装启用时的声明校验和运行时行为。Hook 出错应服从平台定义的隔离策略，不得破坏主调度流程。

## 验证

按改动范围选最小有效检查，并先确认目标分支中测试路径仍然存在。官方指南给出的命令示例包括：

- 后端插件通用行为：cd backend; php artisan test tests/Feature/AdminIntegrationPluginControllerTest.php tests/Feature/PluginRuntimeRegistryIntegrationTest.php
- 调度 Hook 或任务：cd backend; php artisan test tests/Unit/ScheduleHookServiceTest.php tests/Feature/PluginSimulationTest.php
- 邮件插件：cd backend; php artisan test tests/Feature/MultiSmtpRoundRobinPluginTest.php
- 插件生成器：cd backend; php vendor/bin/phpunit tests/Feature/PluginMakeCommandTest.php
- 插件自有测试：按目标仓库 phpunit.xml.dist 执行该插件目录下的用例。
- 管理端改动：cd frontend-admin-v3; pnpm.cmd run build

Manifest 校验、入口调用、错误映射、密钥脱敏、回调边界和调度注册等测试按本次改动择需覆盖。

## 独立发行与文档

制作独立插件仓库时遵循当前[插件包规范](https://docs.turaidc.com/develop/plugins/package-spec)。

- 仓库根目录就是插件包根目录。发行 ZIP 只有一个与 slug 完全同名的顶层目录。
- slug 使用全局唯一的 snake_case 格式。发布前检查内置插件和市场中的同名 slug。
- 版本采用语义化 MAJOR.MINOR.PATCH，manifest info.version 与 v{version} Git tag 对齐。
- 提供精炼的插件 README.md、插件自己的 LICENSE 和适当的测试。说明用途、支持的 TuraIDC 版本、配置、动作、外部服务依赖和限制。
- 不提交 vendor/ 或运行时文件。需要依赖时提供适合发行的依赖描述及锁定信息。独立许可的插件避免复制 TuraIDC 核心实现，许可边界不确定时标明并交由法律专业人士判断。
- 在 TuraIDC 仓库中，可考虑 php artisan plugin:make {domain} {slug} --name="..." 生成骨架。使用 --provider、--task、--force 前先确认目标分支的命令选项；尤其 --force 会覆盖已有目录。
- 若要加入官方市场，先发布 GitHub Release，再按官方索引的审查流程提交仓库、tag，建议附对应 commit SHA。该流程独立于发布本技能仓库。

对尚未验证的 TuraIDC 版本兼容性明确说明。
