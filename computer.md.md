# 電腦

## 直播

Facebook + OBS 進行螢幕畫面直播

* 進入此頁 https://www.facebook.com/live/create
  * 按下建立直播串流影片
  * 進入後剪貼串流金鑰
* 開啟 OBS
  * 點選『設置/流』，將金鑰剪貼上去
  * 點選『來源/+』，加入『顯示捕獲』
  * 點選『開始推流』
* 回到剛才 facebook 的直播頁
  * 點播放窗，看到直播串流影片之後，按下開始直播。

YouTube + OBS 直播螢幕畫面

* 進入此頁 https://www.youtube.com/live_dashboard
  * 複製串流金鑰
* 開啟 OBS
  * 點選『設置/流』，將金鑰剪貼上去
  * 點選『來源/+』，加入『顯示捕獲』
  * 點選『開始推流』
* 回到剛才 youtube 的直播頁
  * 點播放窗，看到直播串流影片之後，按下開始直播。

注意： YouTube 的直播金鑰是固定的，記得別洩漏。

## 演講中的發問討論

* https://www.sli.do/
* [演講中有人想發問怎麼辦？用 sli.do 聽見參加者的心聲！！](https://blog.accupass.com/use-sli-do-give-voice-to-your-audience.html)

## git 架站

* 展示 :  <https://rawgit.com/cccnqu/ccc/master/pub.html#main.md>
* 特定版本：  <https://cdn.rawgit.com/cccnqu/ccc/0ed60ef/pub.html#main.md>
* 經由：  <https://rawgit.com/>

## MAC

螢幕快照： https://support.apple.com/zh-tw/HT201361

1. 按下 Shift-Command-4。指標會變為十字線。
2. 將十字線移至想要開始拍攝螢幕快照之處，然後拖移以選擇區域。
    * 拖移時，可以按住 Shift、Option 或空白鍵以更改所選區域的移動方式。

## ERP

* https://www.ecounterp.com/
  * [ECOUNT Taiwan](https://www.ecount.com.tw/)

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