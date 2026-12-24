# qjyy 定制说明

- 基线版本：v0.9.1（upstream Tencent/WeKnora）
- 定制分支：custom/0.9.1
- 定制文件：internal/application/service/user.go

## 改动清单

1. import 引入 `unicode` 包。
2. `fetchOIDCUserInfo`：兼容 `{"code","message","data"}` 包壳响应，剥掉外层后返回 `data` 作为 claims。
3. `sanitizeUsernameCandidate`：用户名允许 Unicode 字母/数字（原为 ASCII `a-z`/`0-9`）。

## 原因

qjyy OIDC userinfo 返回包壳结构，标准解析取不到业务字段；中文名/用户名需保留非 ASCII 字符。

## 升级注意

- 升级到新 tag 时，基于新 tag 建定制分支后重新应用本补丁或 cherry-pick 本提交。
- 标准 OIDC 扁平 JSON（无 `data` 字段）不受改动 2 影响。
- 配置类定制（`.env`、DB/Redis 密码、JWT_SECRET、模型 API Key、prompt 调优值）不进入本仓，部署时从线上备份保留。
