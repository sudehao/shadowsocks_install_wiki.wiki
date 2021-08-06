## 1.使用pip安装virtualenv虚拟环境管理
```
$ pip install virtualenv
```

## 2.使用virtualenv创建一个虚拟运行环境
```
$ virtualenv [venv_name]   # 如：virtualenv venv
```

## 3.激活virtualenv虚拟环境
```
$ cd venv
$ source ./bin/activate
```

## 4.退出virtualenv虚拟环境
```
$ deactivate
```

## 5.删除virtualenv虚拟环境
没有使用virtualenvwrapper前，可以直接删除venv文件夹来删除环境（详见virtualenvwrapper相关内容）

## 6.使用virtualenv虚拟环境
进入环境后，一切操作和正常使用python一样 安装包使用pip install 包