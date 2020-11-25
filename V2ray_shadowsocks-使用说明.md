## 服务端安装
[官方安装教学](https://www.v2fly.org/guide/install.html)

### Linux 下安装：
[v2fly/fhs-install-v2ray](https://github.com/v2fly/fhs-install-v2ray)
#### 安裝和更新 V2Ray：
```
// 安裝執行檔和 .dat 資料檔
# bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh)
```
#### 服务端配置：
```base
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

#### 安裝最新發行的 geoip.dat 和 geosite.dat
```
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-dat-release.sh)
```

#### 移除 V2Ray
```
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh) --remove
```


## 客户端安装
[各种平台客户端](https://www.v2ray.com/awesome/tools.html)