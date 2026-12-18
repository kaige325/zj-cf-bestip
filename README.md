# 自己-CF-优选ip（zj-cf-bestip）

## 目前只做了自己（zj）本地移动、电信的定时优选，联通有合适的机器才会上！

测速机在各自运营商网络下定时测速，选最优 IP 自动推送到本仓库，供 Edgetunnel 订阅（ADDAPI）使用。

最多 6 条：总榜前 3 同区域最多 2 条，异区域各补 1 条（速度不低于第 1 名的 50%）；如果全是同一区域，只输出最优的 2 条。

格式为 `IP:443#运营商-区域-速度MB/s-延迟ms`

### 移动优选订阅地址：
```
https://raw.githubusercontent.com/kaige325/zj-cf-bestip/main/cmcc.txt
```
**说明：定时时间为每天 00:30、07:30、12:30、17:30、20:30 测速并更新**

### 电信优选订阅地址：
```
https://raw.githubusercontent.com/kaige325/zj-cf-bestip/main/ctcc.txt
```
**说明：定时时间为每天 00:00、07:00、12:00、17:00、20:00 测速并更新**

#### 纯为个人方便！！！
