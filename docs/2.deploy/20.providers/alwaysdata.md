# Alwaysdata

> 将 Nitro 应用部署到 alwaysdata。

**预设：** `alwaysdata`

:read-more{to="https://alwaysdata.com"}

## 设置应用

### 先决条件

1. 如果你还没有 alwaysdata 平台的个人资料，请[注册一个新的个人资料](https://www.alwaysdata.com/en/register/)。

2. 获取免费的 100MB 套餐来托管你的应用。

::note
你的*账户名称*将用于生成默认 URL，格式为 `account_name.alwaysdata.net`，因此请谨慎选择。你也可以稍后将已有域名关联到你的账户，或者根据需要在个人资料下注册任意数量的账户。
::

### 本地部署

1. 使用 `npm run build -- --preset alwaysdata` 在本地构建你的项目。

2. [上传应用](https://help.alwaysdata.com/en/docs/web-hosting/remote-access/)时，请在账号下为其单独创建目录（例如 `$HOME/www/my-app`）。您可以选择喜欢的协议（SSH、FTP、WebDAV 等）。

3. 在管理面板中，为你的应用[创建一个新站点](https://admin.alwaysdata.com/site/add/)，并配置以下参数：
   - *地址*：`[account_name].alwaysdata.net`
   - *类型*：Node.js
   - *命令*：`node .output/server/index.mjs`
   - *工作目录*：`www/my-app`（根据你的部署路径进行调整）
   - *环境*：

     ```ini
     NITRO_PRESET=alwaysdata
     ```

   - *Node.js 版本*：可以选择 `Default version`，请确保版本不低于 `20.0.0`（您也可以[全局设置 Node.js 版本](https://help.alwaysdata.com/en/docs/web-hosting/languages/nodejs/configuration/#supported-versions)）
   - *热重启*：`SIGHUP`

   :read-more{title="详细了解 alwaysdata 的 Node.js 站点类型" to="https://help.alwaysdata.com/en/docs/web-hosting/languages/nodejs/"}

4. 你的应用现在已在 `http(s)://[account_name].alwaysdata.net` 上线。
