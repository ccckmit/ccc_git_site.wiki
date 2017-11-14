# Linux

* [內建Linux子系統，Windows 10將可執行Ubuntu與Bash工具 ＃更新1](http://www.pcdiy.com.tw/detail/3780)


## linux 運維

http://study.oldboyedu.com/sysConfigItem/selectDetail/164962

```
xshell
sudo visudo

用戶權限管理

sed 字串取代
  awk, grep

Ansible : python 陣營的組態設定工具
  = puppet, salt, chef

cobbler http://werewolftj.blog.51cto.com/1606482/1673779

boot2docker

vpn 連線協定 pptp, l2tp , ipsec,

ntp 時間協定

memcached, redis

iptable = linux 防火牆

MHA 資料庫自動備援平衡 -- slave 備援
master http://www.178linux.com/60808

lvs (linux virtual server) 群集平衡

lvs + MHA + openstack

memcached https://zh.wikipedia.org/wiki/Memcached

function get_foo (int userid) {
result = memcached_fetch("userrow:" + userid);
if (!result) {
result = db_select("SELECT * FROM users WHERE userid = ?", userid);
memcached_add("userrow:" + userid, result);
}
return result;
}
```