使用 api 进行发布的站点（以 acgnx 为例），一般和其他发布站点有所不同，是使用 api id 和 token 代替掉原来的账户名称和 token，具体如下：

## toml 配置文件

```
[[intro_template]]
site="acgnx_asia"
name="API 中的 UID"
```

## cookies 文件

```
https://share.acgnx.se	token=API 中的 API token; domain=share.acgnx.se; path=/; expires=Mon, 01 Jan 0001 00:00:00 GMT
```