## 前言
一般而言，除非真的有需求，要不然不建议套 CF，因为套 CF 中转速度太慢了

使用 Cloudflare 中转的速度相对来说是比较慢的，这个是因为线路的问题，无解。

但是使用移动网络的话，可能会使用 Cloudflare 香港节点，理论上会有不错的速度

只有担心 IP 被墙或者 IP 已经被封了，才建议套 CF 中转流量。

## 安装脚本
如果已安装，跳过此部分

登录你的 VPS；执行下面的命令：
```
bash <(wget -qO- -o- https://git.io/v2ray.sh)
```
如果安装成功，继续

## 准备

注册一个 Cloudflare 账号，有账号的话你就登录啊

添加域名

注册成功后，登录

为方便理解，可以在 Cloudflare 后台将语言切换成简体中文；并点击添加站点

打开：https://dash.cloudflare.com/sign-up

## 添加中转配置
登录你的 VPS

使用 v2ray add ws ai.233boy.com 添加一个 vmess-ws-tls 配置；记得把 ai.233boy.com 改成你的域名

就是刚才添加记录的那个域名，假设你的域名是 233boy.com ，添加的名称是 ai，域名就是 ai.233boy.com

<img width="623" height="325" alt="68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f646865467a516d6f665377376931412e706e67" src="https://github.com/user-attachments/assets/0dc04426-c4f6-42f5-a437-a1760909ccba" />

添加成功的话，会显示类似图片的配置

## 开启中转
在 Cloudflare 后台主页，点击你的域名进去，在左侧选项菜单选择 SSL/TLS

<img width="1085" height="657" alt="68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f74737877364870443272375a5231632e706e67" src="https://github.com/user-attachments/assets/2bc9ff20-566b-4810-99c9-b36dc1b0c83d" />

将 SSL/TLS 加密模式更改为 完全

然后在左侧选项菜单选择 DNS

<img width="1250" height="558" alt="68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f415a383966334259644b4d4a3275582e706e67" src="https://github.com/user-attachments/assets/187db680-4204-40d7-a68c-efceee1d3d52" />

编辑添加的那个记录，把代理状态打开，即是 已代理，云朵图标为点亮状态，然后保存

<img width="1255" height="308" alt="68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f57314d6d56743639735a76517a41752e706e67" src="https://github.com/user-attachments/assets/aad95f8a-07e3-48f0-b484-72fe04cb2ece" />

这是更改后的样子，代理状态，已代理，云朵图标点亮。

## 好了
把云朵点亮之后，流量就是走的 Cloudflare 中转了。

提醒，把云朵点亮就是流量通过 Cloudflare 中转，点灰云朵图标就是直连，不走 Cloudflare 中转。

## 获取真实客户端IP
考虑到有些人会有某些特殊需求，因为套 CF 了默认情况在查看日志的时候会显示客户端 IP 是 CF 的。

如果你需要获取真实的客户端IP，得更改一下 Caddy 的配置

在 /etc/caddy/233boy/xxx.conf 找到你的 caddy 配置文件，（xxx 指的是你的域名）

默认配置类似如下：
```
xxx:443 {
reverse_proxy /56f7be67-809f-4f47-8cae-9bffa908adf5 127.0.0.1:2333
import /etc/caddy/233boy/xxx.conf.add
}
```
最终更改的配置如下：
```
xxx:443 {
reverse_proxy /56f7be67-809f-4f47-8cae-9bffa908adf5 127.0.0.1:2333 {
header_up X-Real-IP {header.CF-Connecting-IP}
header_up X-Forwarded-For {header.CF-Connecting-IP}
}
import /etc/caddy/233boy/xxx.conf.add
}
```
原则上，你仅需要更改增加一下 header_up 选项指定 IP 为 CF 转发就好了，

记得不要瞎改别的啊！

改好了要重启一下 Caddy：```v2ray restart caddy```

## 测速


   [返回主页](https://github.com/lym377/v2ray/wiki)

