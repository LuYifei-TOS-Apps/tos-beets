# Beets for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Copy music to the TOS app's ingest directory, mounted as `/downloads`. Docker Manager shows the corresponding NAS path under the container's bind mounts.

Open the Beets container console and run `beet import /downloads` to import music interactively. Use `beet import -A /downloads` to retain the tags already in the files. The configured library uses `/music`. Open it from the TOS desktop or visit `http://<NAS IP>:19204` on a trusted network. The upstream library browser has no built-in login. Put it behind an authenticated HTTPS reverse proxy if you need remote access.

Settings and the library index reside under `/config`. Stop Beets before backing up the configuration and music folders. The container runs as UID/GID 1000.

[Upstream manual and license](https://beets.io/) · [LinuxServer image](https://docs.linuxserver.io/images/docker-beets/) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在安装了 Docker Engine 的 TOS 7 上选择对应架构的包。将音乐复制到挂载至 `/downloads` 的导入目录。可在 Docker 管理器的绑定挂载中查看 NAS 路径。

在 Beets 容器控制台运行 `beet import /downloads` 交互导入，或用 `beet import -A /downloads` 沿用已有标签。音源库使用 `/music`。从 TOS 桌面打开音乐库，或在可信网络访问 `http://<NAS IP>:19204`。网页没有内置登录。如需远程访问，请使用带身份验证的 HTTPS 反向代理。

[隐私政策](PRIVACY.md)
