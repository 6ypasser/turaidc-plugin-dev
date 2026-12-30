# TuraIDC 开发者总览补充

本参考文件只在任务涉及对应主题时读取。主入口文件保留了会改变插件实现决策的约束。

## 事实与生成物

来源是[开发者文档总览](https://docs.turaidc.com/develop/)。判断顺序为运行代码、真实路由和测试，真实数据库 information_schema，自动生成文档，开发规范文字，历史接口习惯。数据库快照和 API 清单由仓库脚本生成，不能手工编辑。

## 后端集成

来源是[后端工程规范](https://docs.turaidc.com/develop/backend)。第三方能力按能力域接口、Provider driver、DTO、统一异常和 fake provider 组织。业务层依赖项目内部接口，插件把供应商响应和异常转换为内部模型。回调统一做鉴权、日志、幂等和审计。

## 安全核对

来源是[安全开发规范](https://docs.turaidc.com/develop/security)和[工程踩坑记录](https://docs.turaidc.com/develop/pitfalls)。

- 空密钥必须拒绝签发和校验，并保持所有读取路径的 trim 与已配置判断一致。
- 回调签名要防重放。无法依赖 TLS 时，HMAC、时间戳和 nonce 仍然是必要控制。
- WAF 不能代替认证和授权。SQL 使用参数绑定，危险函数遵守平台限制。
- 可能已经创建上游订单时，记录幂等检查点，锁定订单并复查。无法确认状态时停止自动重试。

## 数据库

来源是[MySQL 版本兼容基线](https://docs.turaidc.com/develop/mysql-compatibility)。数据库改动同时验证 MySQL 5.7.44 和 8.x。禁止窗口函数、CTE、JSON_TABLE() 和依赖降序索引。迁移只增不删且幂等。5.7 的首个 TIMESTAMP NOT NULL 列需要显式默认值或允许为空。

## 上游对接

来源是[本地对接说明](https://docs.turaidc.com/develop/integrations/local-integration)和[魔方上游协议](https://docs.turaidc.com/develop/integrations/zjmf-upstream-api)。ZJMF provider key 应保持 zjmf_finance_api 的独立身份，JWT 缓存按供应商和 provider 隔离。ZJMF /api/v2/zjmf 与开放 API /api/v2/open 的凭据不能混用。状态码 1001 等协议业务状态要按协议映射，不能套普通 V2 API 的 code=0。

## 验证与联调

来源是[测试指南](https://docs.turaidc.com/develop/testing)和[本地启动指南](https://docs.turaidc.com/develop/local-development)。优先运行 pnpm run verify:changed，必要时使用 --dry-run。插件后端按影响范围运行 PHPUnit 或 php artisan test。测试库使用 idc_test，先导入 schema 再 migrate。联调使用 127.0.0.1 和 php artisan app:serve，不要用 php artisan serve 替代项目入口。
