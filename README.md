# 飞牛wol应用包
> 基于开源项目 https://github.com/Trugamr/wol

目前需要手动安装

## 安装后配置
1. 修改共享目录下config.yaml配置文件（可能需要手动创建）中要唤醒的设备的MAC地址和IP地址。
2. 重启应用

---
已尝试在脚本中添加了默认配置文件，但一直不生效，暂时先手动添加吧。


配置文件示例：
```yaml
machines:
  - name: PC1
    mac: "11:11:11:11:11:11"
    ip: "192.168.1.123" # Optional, for status checking
  - name: Box2
    mac: "11:11:11:11:11:22"

server:
  listen: ":7777" # Optional, defaults to :7777

ping:
  privileged: true # Optional, set to true if you need privileged ping
```
