通过 Docker 搭建了开源的 showdoc, 通过这个来管理文档，方便客户查看及后台编辑。
### 访问地址
[https://doc.vicrab.com](https://doc.vicrab.com)  之后将此地址会集成到系统中。

登录地址控制台
[https://doc.vicrab.com/web/#/user/login](https://doc.vicrab.com/web/#/user/login)
### 账号和密码
系统管理员账号

```
username: showdoc
password: ZhuangXulin2003
```

文档所有者账号
```
username: support
password: ZhuangXulin2003
```

### 部署介绍
容器所在目录
```
web 服务器: /opt/containerd
```

代码和数据所在目录
```
/opt/vicrab-doc/html
```
### 开源代码
已经将代码 fork 到 vicrab 中，地址如下： [https://github.com/vicrab/showdoc](https://github.com/vicrab/showdoc)
### 下一步工作

需要对代码进行优化后重新，将风格修改成为 VICRAB 类似

### 注意事项
在修改代码过程中，涉及到重新部署时，务必备份服务器上的数据
