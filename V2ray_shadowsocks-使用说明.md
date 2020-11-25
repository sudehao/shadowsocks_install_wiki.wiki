## 服务端安装
[官方安装教学](https://www.v2fly.org/guide/install.html)

### Linux 下安装：
[v2fly/fhs-install-v2ray](https://github.com/v2fly/fhs-install-v2ray)
#### 安裝和更新 V2Ray：
```
// 安装执行程序和 .dat 数据档
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh)
```
shadowsocks协议的服务端配置：
```js
{
  "inbounds": [
    {
      "port": 1024, // 监听端口
      "protocol": "shadowsocks",
      "settings": {
        "method": "aes-128-gcm",
        "ota": false, // 是否开启 OTA
        "password": "sspasswd"
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",  
      "settings": {}
    }
  ]
}
```
目前仅推荐使用AEAD算法：
```
//不同的AEAD算法根据硬件和软件库的支持不同，而效率不一样。
chacha20-IETF-poly1305  //不了解的情况使用这个
AES-256-GCM
AES-192-GCM
AES-128-GCM
```
管理v2ray进程服务：
```
systemctl start v2ray
systemctl stop v2ray
systemctl status v2ray
systemctl enable v2ray
```

#### 安裝最新发行的 geoip.dat 和 geosite.dat
```
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-dat-release.sh)
```

#### 移除 V2Ray
```
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh) --remove
```


## 客户端安装
[各种平台客户端](https://www.v2ray.com/awesome/tools.html)

shadowsocks协议的客户端配置：
```js
{
  "inbounds": [
    {
      "port": 1080, // 监听端口
      "protocol": "socks", // 入口协议为 SOCKS 5
      "sniffing": {
        "enabled": true,
        "destOverride": ["http", "tls"]
      },
      "settings": {
        "auth": "noauth"  // 不认证
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "shadowsocks",
      "settings": {
        "servers": [
          {
            "address": "serveraddr.com", // Shadowsocks 的服务器地址
            "method": "aes-128-gcm", // Shadowsocks 的加密方式
            "ota": false, // 是否开启 OTA，true 为开启
            "password": "sspasswd", // Shadowsocks 的密码
            "port": 1024  
          }
        ]
      }
    }
  ]
}
```
[配置来源](https://toutyrater.github.io/basic/Shadowsocks.html)