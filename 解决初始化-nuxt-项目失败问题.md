# 原因

国内环境下，解析 raw.githubusercontent.com 域名的 DNS 服务有问题，简单来说就是被墙，即使使用科学上网也不行

# 解决

1. 去这个[网站](https://www.ipaddress.com/)查询域名的 ip

![image](https://github.com/ReinerLau/rtc-player/assets/103234074/342ce4f2-a7fa-4434-88f3-221f04f4b2d9)

2. mac 打开 hosts 文件

```shell
sudo vi /ect/hosts
```

3. 修改 hosts 文件并保存

```
185.199.108.133 raw.githubusercontent.com
185.199.109.133 raw.githubusercontent.com
185.199.110.133 raw.githubusercontent.com
185.199.111.133 raw.githubusercontent.com
```

4. 初始化项目

```shell
pnpm dlx nuxi@latest init rtc-player
```
