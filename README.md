# Zen Cart ≤ v2.2.2 — zc_install 未授权代码注入 → 远程命令执行（PoC）

> **状态：保密（DO NOT DISTRIBUTE）**
> GHSA-gxxr-8fgm-3fg9（draft，Zen Cart Security Team 已确认，计划于 v2.2.3 修复）。
> 本仓库在 **Zen Cart v2.2.3 与官方 advisory 正式发布前保持 Private**，发布后转公开。

## 影响范围

- Zen Cart ≤ v2.2.2（含最新版）
- 触发前提：发行包自带的 `/zc_install/` 保留在 web 根（默认包含，官方仅提示手工删除，无强制校验）；
  nginx / IIS 等无 `.htaccess` 防护的环境全部暴露（FOFA `body="Powered by Zen Cart"` 部署面约 2,529 条）

## 漏洞原理

1. 匿名 `POST /zc_install/index.php?main_page=admin_setup` 触发 `zcConfigureFileWriter($_POST)`，
   把 POST 值经 `str_replace` 原样写入 `includes/configure.php`；
2. `zen_sanitize_request()` 的 `addslashes` 封死引号逃逸，但 `installer_method` 占位符位于文件头
   PHP `/* */` 注释内，闭合符 `*/` 不受转义影响——`installer_method=X*/ system(end($_GET)); /*x`
   写入后文件头变为 `* File Built by X*/ system(end($_GET)); /*x ...`，转义出注释；
3. 任意页面加载 `configure.php` 且 URL 带查询串时，`system(end($_GET))` 以 web 服务身份执行命令
   （PoC 采用两段式：命令重定向到 web 根下文件，再 GET 回读输出）；
4. 同一无锁状态还支持：重写 `DB_HOST` 指向攻击者数据库并经 completion 重置管理员口令、
   经 `ajaxAdminSetup` 匿名改名 admin 目录锁死真实管理员——未认证整店接管。

## 用法（仅限自有/授权环境）

```bash
python poc_zc_install_rce.py --base http://127.0.0.1:20003 --cmd whoami
python poc_zc_install_rce.py --base http://127.0.0.1:20003 --cmd "cat /etc/passwd"
```

依赖：`pip install requests`

注意：注入请求会**真实改写目标 `includes/configure.php`**（含安装表单里的数据库参数），
仅在自建实验环境（如 docker php:8.2-apache + mysql:8.0 安装官方 v2.2.2 tag）使用。

## 验证记录

- 2026-12-03，自建实例（官方 v2.2.2 tag，php:8.2-apache + mysql:8.0）验证成功：
  注入请求 200 → 触发请求 200 → 回读输出 `www-data`（uid=33），`cat /etc/passwd` 可完整回读（18 个账户）。
- 提示：若目标经反向代理访问，注入/触发的 POST 可能被防护拦截（502/403），
  建议在服务器本地以 `127.0.0.1` 目标执行验证。

## 修复建议

1. 安装完成引入技术性完成锁（`configure.php` 有效且可连库且管理员存在 → 拒绝执行安装/写入）；
2. `installer_method` 参数白名单校验；
3. 发行包将 `zc_install` 移出 web 根，或安装完成后强制删除并加入管理后台强校验提醒。

## 时间线（coordinated disclosure）

| 日期 | 事件 |
|---|---|
| 2026-12-01 | 报告 Zen Cart Security Team（SQLi + 本 RCE） |
| 2026-12-03 | 官方确认本 RCE 为新漏洞，开 GHSA 草稿；SQLi 判重复 |
| 2027-03-01 前 | 官方承诺发布 v2.2.3 + advisory（90 天） |

## Credit

ShiJie Li
