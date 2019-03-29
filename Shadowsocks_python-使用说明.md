## 服务端
### 安装

##### Debian / Ubuntu:

```
apt-get install python-pip
pip install shadowsocks
```

##### CentOS:

```
yum install python-setuptools && easy_install pip
pip install shadowsocks
```

### 使用
```
ssserver -p 443 -k password -m rc4-md5
```

###### 如果要后台运行：
```
sudo ssserver -p 443 -k password -m rc4-md5 --user nobody -d start
```

###### 如果要停止：
```
sudo ssserver -d stop
```

###### 如果要检查日志：
```
sudo less /var/log/shadowsocks.log
```
###### 用 -h 查看所有参数。你也可以使用 [配置文件](https://github.com/shadowsocks/shadowsocks/wiki/Configuration-via-Config-File) 进行配置。
###### 更新新的协议
```
pip install --upgrade git+https://github.com/shadowsocks/shadowsocks.git@master
```

### 多用户文件配置格式
###### 建立配置文件
```
vi /etc/shadowsocks.json
```
```
{
    "server":"0.0.0.0",
    "port_password":{
        "8838":"password",
        "8839":"password"
    },
    "timeout":600,
    "method":"aes-256-cfb",
    "fast_open":true
}

```
###### 在后台运行（使用配置文件）
```
ssserver -c /etc/shadowsocks.json -d start
ssserver -c /etc/shadowsocks.json -d stop
```