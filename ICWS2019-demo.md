# L2L
## 部署
@bqzhu
- 浏览器访问地址：
  - `用户`: admin
  - `密码`：test

*   [vm06.soaringlab.top:9001](http://vm06.soaringlab.top:9001)
*   [vm06.soaringlab.top:9011](http://vm06.soaringlab.top:9011)
*   [vm06.soaringlab.top:9021](http://vm06.soaringlab.top:9021)
*   [vm06.soaringlab.top:9031](http://vm06.soaringlab.top:9031)
*   [vm06.soaringlab.top:8000](http://vm06.soaringlab.top:8000)

- `登录vm06虚拟机`:
```
ssh vm06.soaringlab.top
```
- `联网`：可以检测下：
```
ping baidu.com
```
```
bash /home/bqzhu/net-connect/fd-net-auth.sh
```

- `启动`:
进入L2L目录下
```
cd /home/bqzhu/L2L
./deploy
```
- `查看状态`: htop,如果cpu基本没被占用，就启动完成

- `停止`:进入L2L目录下./shutdown
```
cd /home/bqzhu/L2L/
shutdown
```

## 配置host
打开/etc/hosts
添加:
```
echo '
10.141.209.196 ssp-vessel-iot
10.141.209.196 ssp-vessel
10.141.209.196 ssp-manager
10.141.209.196 ssp-supplier
10.141.209.196 ssp-logistics
10.141.209.196 ssp-vmc
10.141.209.196 ssp-msc
10.141.209.196 ssp-slc
10.141.209.196 ssp-lvc
10.141.209.196 collaboration-monitor
' | sudo tee -a /etc/hosts
```
## error msg
@lzhang

# Logistics
@qlxie

## error msg
@lzhang