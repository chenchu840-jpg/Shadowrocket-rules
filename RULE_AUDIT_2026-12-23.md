# Shadowrocket 规则审计（2026-12-23）

范围：Shadowrocket-rules 与 apple-2 的全部 28 个 `.list` 文件。FlClash 只有下载链接，不在本次规则审计范围。

## 已实施

- 此阶段只删除同一文件内完全相同的规则；保留所有不同的 DOMAIN、DOMAIN-SUFFIX、IP-CIDR、IP-ASN、USER-AGENT 等规则，不做覆盖式精简、不合并、不扩大规则范围。
- 各文件按 IP-CIDR → IP-ASN → DOMAIN → DOMAIN-SUFFIX → USER-AGENT → DOMAIN-WILDCARD → DOMAIN-KEYWORD 稳定排序，组内原顺序保持。
- 不改文件名、外部策略组、Raw URL 或参数。
- 合计 3510 → 3505 条规则，删除 5 条完全重复项；17 个文件有内容或顺序修改。

| 文件 | 删除的重复规则 | 原行号 | 保留原行号 |
|---|---|---:|---:|
| Shadowrocket-rules/PROTON.list | `DOMAIN,lumo.proton.me` | 7 | 3 |
| apple-2/DIRECT.list | `DOMAIN,raccoon.antbank.hk` | 520 | 9 |
| apple-2/DIRECT.list | `DOMAIN,m.etax.chinatax.gov.cn` | 710 | 708 |
| apple-2/DIRECT.list | `DOMAIN,api-sams.walmartmobile.cn` | 721 | 75 |
| apple-2/DIRECT.list | `DOMAIN,cnlogs.umeng.com` | 724 | 192 |

## 跨文件匹配冲突（等待主配置确认）

这些规则集文件没有策略字段，实际策略由主配置的 RULE-SET 绑定及排列决定。不能仅凭文件名将共享接口固定到某一代理；同策略跨文件重复也可能是为独立使用而保留。以下是潜在冲突，不代表实测故障。

### 完全相同的跨文件匹配：38 组

| 规则 | 所在文件（原始行号） |
|---|---|
| `DOMAIN,humb.apple.com` | Shadowrocket-rules/AI.list:53；Shadowrocket-rules/apple.list:116 |
| `DOMAIN,register.appattest.apple.com` | Shadowrocket-rules/AI.list:54；Shadowrocket-rules/apple.list:185 |
| `DOMAIN,dlied5.qq.com` | Shadowrocket-rules/K.list:47；apple-2/HKA.list:18 |
| `DOMAIN,sg.tux.qq.com` | Shadowrocket-rules/K.list:48；apple-2/HKA.list:46 |
| `DOMAIN,galileotelemetry.tencent.com` | Shadowrocket-rules/K.list:49；apple-2/HKA.list:20 |
| `DOMAIN,sg.galileotelemetry.tencent.com` | Shadowrocket-rules/K.list:50；apple-2/HKA.list:45 |
| `DOMAIN,googleads.g.doubleclick.net` | Shadowrocket-rules/LINE.list:74；Shadowrocket-rules/youtube.list:16 |
| `DOMAIN,www.google.com` | Shadowrocket-rules/LINE.list:76；Shadowrocket-rules/youtube.list:47 |
| `DOMAIN,securepubads.g.doubleclick.net` | Shadowrocket-rules/LINE.list:81；Shadowrocket-rules/youtube.list:34 |
| `DOMAIN,h64.online-metrix.net` | Shadowrocket-rules/OCBC.list:25；apple-2/DIRECT.list:280 |
| `DOMAIN,license.vod2.myqcloud.com` | Shadowrocket-rules/OCBC.list:31；apple-2/DIRECT.list:362 |
| `DOMAIN-SUFFIX,online-metrix.net` | Shadowrocket-rules/OCBC.list:79；apple-2/DIRECT.list:995 |
| `DOMAIN-SUFFIX,ksosoft.com` | Shadowrocket-rules/WPS.list:23；apple-2/DIRECT.list:942 |
| `DOMAIN-SUFFIX,paypal.com` | Shadowrocket-rules/apple.list:274；apple-2/HKA.list:95 |
| `DOMAIN,encrypted-tbn0.gstatic.com` | Shadowrocket-rules/google.list:54；Shadowrocket-rules/youtube.list:13 |
| `DOMAIN,tpc.googlesyndication.com` | Shadowrocket-rules/google.list:169；Shadowrocket-rules/youtube.list:42 |
| `DOMAIN-SUFFIX,doubleclick.net` | Shadowrocket-rules/google.list:203；Shadowrocket-rules/youtube.list:56 |
| `DOMAIN-SUFFIX,ggpht.com` | Shadowrocket-rules/google.list:211；Shadowrocket-rules/youtube.list:57 |
| `DOMAIN-SUFFIX,googleadservices.com` | Shadowrocket-rules/google.list:224；Shadowrocket-rules/youtube.list:58 |
| `DOMAIN-SUFFIX,googlesyndication.com` | Shadowrocket-rules/google.list:234；Shadowrocket-rules/youtube.list:59 |
| `DOMAIN-SUFFIX,googletagservices.com` | Shadowrocket-rules/google.list:238；Shadowrocket-rules/youtube.list:60 |
| `DOMAIN-SUFFIX,googleusercontent.com` | Shadowrocket-rules/google.list:240；Shadowrocket-rules/youtube.list:61 |
| `DOMAIN,ir-sdk.guardease.com` | Shadowrocket-rules/meta.list:17；apple-2/DIRECT.list:340 |
| `DOMAIN,datagw-edge.alipay.com` | Shadowrocket-rules/wechat.list:18；apple-2/DIRECT.list:210 |
| `DOMAIN,mdn.alipayobjects.com` | Shadowrocket-rules/wechat.list:55；apple-2/DIRECT.list:404 |
| `DOMAIN,shortconn.im.qcloud.com` | Shadowrocket-rules/wechat.list:107；apple-2/DIRECT.list:562 |
| `DOMAIN,rmonitor.qq.com` | Shadowrocket-rules/wechat.list:109；apple-2/DIRECT.list:532 |
| `DOMAIN,file-igamecj.akamaized.net` | apple-2/DIRECT.list:251；apple-2/USA.list:6 |
| `DOMAIN,www.paypalobjects.com` | apple-2/DIRECT.list:678；apple-2/HKA.list:55 |
| `DOMAIN-SUFFIX,bdstatic.com` | apple-2/DIRECT.list:790；apple-2/HKA.list:70 |
| `IP-ASN,13335,no-resolve` | apple-2/HK.list:3；apple-2/US.list:15 |
| `IP-ASN,15169,no-resolve` | apple-2/HK.list:7；apple-2/SG.list:6；apple-2/US.list:25 |
| `IP-ASN,16509,no-resolve` | apple-2/HK.list:9；apple-2/SG.list:8；apple-2/US.list:28 |
| `DOMAIN-SUFFIX,datadoghq.com` | apple-2/HKA.list:79；apple-2/USA.list:26 |
| `IP-ASN,2914,no-resolve` | apple-2/JP.list:14；apple-2/US.list:54 |
| `IP-ASN,14061,no-resolve` | apple-2/SG.list:5；apple-2/US.list:19 |
| `IP-ASN,45102,no-resolve` | apple-2/SG.list:13；apple-2/US.list:86 |
| `IP-ASN,8075,no-resolve` | apple-2/SG.list:25；apple-2/US.list:118 |

### ASN 同一编号、不同参数

| ASN | 所在文件（原始内容） |
|---|---|
| 10099 | apple-2/DIRECT.list：IP-ASN,10099；apple-2/HK.list：IP-ASN,10099,no-resolve |
| 45102 | apple-2/DIRECT.list：IP-ASN,45102；apple-2/SG.list：IP-ASN,45102,no-resolve；apple-2/US.list：IP-ASN,45102,no-resolve |
| 4809 | apple-2/DIRECT.list：IP-ASN,4809；apple-2/HK.list：IP-ASN,4809,no-resolve |

特别注意：AS13335、AS15169、AS16509、AS8075 等跨多个地域，不能仅根据 ASN 认定目标 IP 所在国家或地区。需结合目标 IP 的 GEOIP 和主配置优先级核实；暂不更改现行线路。

### 高风险的广泛匹配（保留，待确认）

- `wechat.list` 的 `USER-AGENT,Dart*`、`DOMAIN-SUFFIX,qq.com`、`DOMAIN-SUFFIX,myqcloud.com` 可能覆盖其他应用。
- `x.list` 的 `USER-AGENT,X*` 和 `tiktok.list` 的通用 Cronet UA 可能覆盖非目标应用。
- `apple.list` 的 `DOMAIN-KEYWORD,apple`、`google.list` 的 `DOMAIN-KEYWORD,translate`、`DIRECT.list` 的 `DOMAIN-KEYWORD,189` 匹配范围很广。
- `JP.list` 的 `DOMAIN-SUFFIX,my` 匹配马来西亚国家域名，而非日本。可能是手动指定的代理出口，暂不改变。
- `DIRECT.list` 的 `224.32.32.214/4` 若按 CIDR 网络掩码解释，与 `224.0.0.0/4` 同网段。若原意是单 IP，应该用 `/32`；不推测用户意图，暂保留原值。

### DOMAIN 与同名 DOMAIN-SUFFIX 跨文件：7 组

| 名称 | 所在文件及规则 |
|---|---|
| dlied5.qq.com | Shadowrocket-rules/K.list:47 (DOMAIN)；Shadowrocket-rules/K.list:57 (DOMAIN-SUFFIX)；apple-2/HKA.list:18 (DOMAIN) |
| sg.tux.qq.com | Shadowrocket-rules/K.list:48 (DOMAIN)；Shadowrocket-rules/K.list:95 (DOMAIN-SUFFIX)；apple-2/HKA.list:46 (DOMAIN) |
| galileotelemetry.tencent.com | Shadowrocket-rules/K.list:49 (DOMAIN)；Shadowrocket-rules/K.list:61 (DOMAIN-SUFFIX)；apple-2/HKA.list:20 (DOMAIN) |
| sg.galileotelemetry.tencent.com | Shadowrocket-rules/K.list:50 (DOMAIN)；Shadowrocket-rules/K.list:93 (DOMAIN-SUFFIX)；apple-2/HKA.list:45 (DOMAIN) |
| cgi.connect.qq.com | Shadowrocket-rules/K.list:55 (DOMAIN-SUFFIX)；apple-2/HKA.list:16 (DOMAIN) |
| ogdb-cdn.intlgame.cn | Shadowrocket-rules/K.list:87 (DOMAIN-SUFFIX)；apple-2/HKA.list:38 (DOMAIN) |
| graph.microsoft.com | Shadowrocket-rules/Microsoft.list:61 (DOMAIN-SUFFIX)；apple-2/SGA.list:16 (DOMAIN) |

### 精准域名/子后缀与另一个文件后缀覆盖：335 对

下列覆盖关系不是重复，两个原规则均保留。

| 更精准规则 | 覆盖规则 |
|---|---|
| Shadowrocket-rules/AI.list:22 `DOMAIN,challenges.cloudflare.com` | apple-2/USA.list:23 `DOMAIN-SUFFIX,cloudflare.com` |
| Shadowrocket-rules/AI.list:38 `DOMAIN,js.stripe.com` | apple-2/USA.list:28 `DOMAIN-SUFFIX,stripe.com` |
| Shadowrocket-rules/AI.list:43 `DOMAIN,production-openaicom-storage.azureedge.net` | Shadowrocket-rules/Microsoft.list:52 `DOMAIN-SUFFIX,azureedge.net` |
| Shadowrocket-rules/AI.list:44 `DOMAIN,openaicom-api-bdcpf8c6d2e9atf6.z01.azurefd.net` | Shadowrocket-rules/Microsoft.list:53 `DOMAIN-SUFFIX,azurefd.net` |
| Shadowrocket-rules/AI.list:53 `DOMAIN,humb.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| Shadowrocket-rules/AI.list:54 `DOMAIN,register.appattest.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| Shadowrocket-rules/AI.list:79 `DOMAIN-SUFFIX,openaiapi-site.azureedge.net` | Shadowrocket-rules/Microsoft.list:52 `DOMAIN-SUFFIX,azureedge.net` |
| Shadowrocket-rules/IBKR.list:24 `DOMAIN-SUFFIX,ibkr.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| Shadowrocket-rules/IBKR.list:28 `DOMAIN-SUFFIX,ibllc.com.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/IBKR.list:28 `DOMAIN-SUFFIX,ibllc.com.cn` | apple-2/DIRECT.list:837 `DOMAIN-SUFFIX,com.cn` |
| Shadowrocket-rules/K.list:10 `DOMAIN,game-image-1310456400.cos.ap-singapore.myqcloud.com` | Shadowrocket-rules/wechat.list:119 `DOMAIN-SUFFIX,myqcloud.com` |
| Shadowrocket-rules/K.list:26 `DOMAIN,i-resv.meituan.com` | apple-2/DIRECT.list:970 `DOMAIN-SUFFIX,meituan.com` |
| Shadowrocket-rules/K.list:27 `DOMAIN,i.byteoversea.com` | Shadowrocket-rules/tiktok.list:60 `DOMAIN-SUFFIX,byteoversea.com` |
| Shadowrocket-rules/K.list:31 `DOMAIN,log.byteoversea.com` | Shadowrocket-rules/tiktok.list:60 `DOMAIN-SUFFIX,byteoversea.com` |
| Shadowrocket-rules/K.list:32 `DOMAIN,m.facebook.com` | Shadowrocket-rules/meta.list:51 `DOMAIN-SUFFIX,facebook.com` |
| Shadowrocket-rules/K.list:37 `DOMAIN,platform-lookaside.fbsbx.com` | Shadowrocket-rules/meta.list:62 `DOMAIN-SUFFIX,fbsbx.com` |
| Shadowrocket-rules/K.list:47 `DOMAIN,dlied5.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/K.list:48 `DOMAIN,sg.tux.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/K.list:49 `DOMAIN,galileotelemetry.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| Shadowrocket-rules/K.list:50 `DOMAIN,sg.galileotelemetry.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| Shadowrocket-rules/K.list:55 `DOMAIN-SUFFIX,cgi.connect.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/K.list:57 `DOMAIN-SUFFIX,dlied5.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/K.list:61 `DOMAIN-SUFFIX,galileotelemetry.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| Shadowrocket-rules/K.list:83 `DOMAIN-SUFFIX,lipass-steam-1320306881.cos.ap-singapore.myqcloud.com` | Shadowrocket-rules/wechat.list:119 `DOMAIN-SUFFIX,myqcloud.com` |
| Shadowrocket-rules/K.list:86 `DOMAIN-SUFFIX,msdk.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/K.list:87 `DOMAIN-SUFFIX,ogdb-cdn.intlgame.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/K.list:93 `DOMAIN-SUFFIX,sg.galileotelemetry.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| Shadowrocket-rules/K.list:95 `DOMAIN-SUFFIX,sg.tux.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/K.list:98 `DOMAIN-SUFFIX,smoba.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/K.list:99 `DOMAIN-SUFFIX,ssl.msdk.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/K.list:100 `DOMAIN-SUFFIX,tdm.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/K.list:102 `DOMAIN-SUFFIX,tgpa.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/K.list:103 `DOMAIN-SUFFIX,tiem-cdn.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| Shadowrocket-rules/LINE.list:30 `DOMAIN,impression.appsflyer.com` | Shadowrocket-rules/raddit.list:34 `DOMAIN-SUFFIX,appsflyer.com` |
| Shadowrocket-rules/LINE.list:39 `DOMAIN,ly.my.sentry.io` | Shadowrocket-rules/AI.list:69 `DOMAIN-SUFFIX,sentry.io` |
| Shadowrocket-rules/LINE.list:41 `DOMAIN,media.buletintv3.my` | apple-2/JP.list:3 `DOMAIN-SUFFIX,my` |
| Shadowrocket-rules/LINE.list:43 `DOMAIN,media.xtra.com.my` | apple-2/JP.list:3 `DOMAIN-SUFFIX,my` |
| Shadowrocket-rules/LINE.list:73 `DOMAIN,yads.c.yimg.jp` | apple-2/JP.list:2 `DOMAIN-SUFFIX,jp` |
| Shadowrocket-rules/LINE.list:74 `DOMAIN,googleads.g.doubleclick.net` | Shadowrocket-rules/google.list:203 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/LINE.list:74 `DOMAIN,googleads.g.doubleclick.net` | Shadowrocket-rules/youtube.list:56 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/LINE.list:76 `DOMAIN,www.google.com` | Shadowrocket-rules/google.list:220 `DOMAIN-SUFFIX,google.com` |
| Shadowrocket-rules/LINE.list:78 `DOMAIN,p.rfihub.com` | Shadowrocket-rules/tiktok.list:65 `DOMAIN-SUFFIX,rfihub.com` |
| Shadowrocket-rules/LINE.list:80 `DOMAIN,attester.gateway.icloud.com` | Shadowrocket-rules/apple.list:261 `DOMAIN-SUFFIX,icloud.com` |
| Shadowrocket-rules/LINE.list:81 `DOMAIN,securepubads.g.doubleclick.net` | Shadowrocket-rules/google.list:203 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/LINE.list:81 `DOMAIN,securepubads.g.doubleclick.net` | Shadowrocket-rules/youtube.list:56 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/LINE.list:82 `DOMAIN,92c0887480b22709a8ac84f1db33c9fc.safeframe.googlesyndication.com` | Shadowrocket-rules/google.list:234 `DOMAIN-SUFFIX,googlesyndication.com` |
| Shadowrocket-rules/LINE.list:82 `DOMAIN,92c0887480b22709a8ac84f1db33c9fc.safeframe.googlesyndication.com` | Shadowrocket-rules/youtube.list:59 `DOMAIN-SUFFIX,googlesyndication.com` |
| Shadowrocket-rules/LINE.list:84 `DOMAIN,cm.g.doubleclick.net` | Shadowrocket-rules/google.list:203 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/LINE.list:84 `DOMAIN,cm.g.doubleclick.net` | Shadowrocket-rules/youtube.list:56 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/LINE.list:165 `DOMAIN-SUFFIX,buletintv3.my` | apple-2/JP.list:3 `DOMAIN-SUFFIX,my` |
| Shadowrocket-rules/LINE.list:167 `DOMAIN-SUFFIX,gd2.line.naver.jp` | apple-2/JP.list:2 `DOMAIN-SUFFIX,jp` |
| Shadowrocket-rules/LINE.list:168 `DOMAIN-SUFFIX,gw.line.naver.jp` | apple-2/JP.list:2 `DOMAIN-SUFFIX,jp` |
| Shadowrocket-rules/LINE.list:175 `DOMAIN-SUFFIX,line.naver.jp` | apple-2/JP.list:2 `DOMAIN-SUFFIX,jp` |
| Shadowrocket-rules/Microsoft.list:58 `DOMAIN-SUFFIX,chinacloudapi.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/Microsoft.list:59 `DOMAIN-SUFFIX,chinacloudsites.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/OCBC.list:3 `DOMAIN,apply.cimb.com.sg` | apple-2/SGA.list:58 `DOMAIN-SUFFIX,sg` |
| Shadowrocket-rules/OCBC.list:25 `DOMAIN,h64.online-metrix.net` | apple-2/DIRECT.list:995 `DOMAIN-SUFFIX,online-metrix.net` |
| Shadowrocket-rules/OCBC.list:31 `DOMAIN,license.vod2.myqcloud.com` | Shadowrocket-rules/wechat.list:119 `DOMAIN-SUFFIX,myqcloud.com` |
| Shadowrocket-rules/OCBC.list:35 `DOMAIN,mobile.cimbclicks.com.sg` | apple-2/SGA.list:58 `DOMAIN-SUFFIX,sg` |
| Shadowrocket-rules/OCBC.list:41 `DOMAIN,promote-image-1251001049.cos.accelerate.myqcloud.com` | Shadowrocket-rules/wechat.list:119 `DOMAIN-SUFFIX,myqcloud.com` |
| Shadowrocket-rules/OCBC.list:42 `DOMAIN,pubimg-10000538.picsh.myqcloud.com` | Shadowrocket-rules/wechat.list:119 `DOMAIN-SUFFIX,myqcloud.com` |
| Shadowrocket-rules/OCBC.list:49 `DOMAIN,trtc.time.tencent-cloud.com` | Shadowrocket-rules/wechat.list:127 `DOMAIN-SUFFIX,tencent-cloud.com` |
| Shadowrocket-rules/OCBC.list:77 `DOMAIN-SUFFIX,ocbc.com.sg` | apple-2/SGA.list:58 `DOMAIN-SUFFIX,sg` |
| Shadowrocket-rules/WISE.list:10 `DOMAIN,ep1.facebook.com` | Shadowrocket-rules/meta.list:51 `DOMAIN-SUFFIX,facebook.com` |
| Shadowrocket-rules/WISE.list:11 `DOMAIN,ep2.facebook.com` | Shadowrocket-rules/meta.list:51 `DOMAIN-SUFFIX,facebook.com` |
| Shadowrocket-rules/WISE.list:12 `DOMAIN,ep3.facebook.com` | Shadowrocket-rules/meta.list:51 `DOMAIN-SUFFIX,facebook.com` |
| Shadowrocket-rules/WPS.list:8 `DOMAIN,mo.res.wpscdn.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:10 `DOMAIN,tam.cdn-go.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:11 `DOMAIN,tiance.wpscdn.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:12 `DOMAIN,vasvip-pub.wpscdn.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:13 `DOMAIN-SUFFIX,account.kdocs.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:14 `DOMAIN-SUFFIX,clouddoc.wps.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:16 `DOMAIN-SUFFIX,docer.wps.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:17 `DOMAIN-SUFFIX,drive.kdocs.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:18 `DOMAIN-SUFFIX,f-api.kdocs.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:19 `DOMAIN-SUFFIX,f.kdocs.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:20 `DOMAIN-SUFFIX,kdocs.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:25 `DOMAIN-SUFFIX,vipapi.kdocs.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:26 `DOMAIN-SUFFIX,wps.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/WPS.list:28 `DOMAIN-SUFFIX,wpscdn.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/apple.list:39 `DOMAIN,api.smoot.apple.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/apple.list:50 `DOMAIN,apple-relay.cloudflare.com` | apple-2/USA.list:23 `DOMAIN-SUFFIX,cloudflare.com` |
| Shadowrocket-rules/apple.list:62 `DOMAIN,auth-cdn.oaistatic.com` | Shadowrocket-rules/AI.list:59 `DOMAIN-SUFFIX,oaistatic.com` |
| Shadowrocket-rules/apple.list:86 `DOMAIN,developer.apple.com.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/apple.list:86 `DOMAIN,developer.apple.com.cn` | apple-2/DIRECT.list:837 `DOMAIN-SUFFIX,com.cn` |
| Shadowrocket-rules/apple.list:92 `DOMAIN,direction2.is.autonavi.com` | apple-2/DIRECT.list:776 `DOMAIN-SUFFIX,autonavi.com` |
| Shadowrocket-rules/apple.list:93 `DOMAIN,dispatcher.is.autonavi.com` | apple-2/DIRECT.list:776 `DOMAIN-SUFFIX,autonavi.com` |
| Shadowrocket-rules/apple.list:184 `DOMAIN,rap.is.autonavi.com` | apple-2/DIRECT.list:776 `DOMAIN-SUFFIX,autonavi.com` |
| Shadowrocket-rules/apple.list:189 `DOMAIN,sdmntprwestus.oaiusercontent.com` | Shadowrocket-rules/AI.list:58 `DOMAIN-SUFFIX,oaiusercontent.com` |
| Shadowrocket-rules/apple.list:210 `DOMAIN,store.is.autonavi.com` | apple-2/DIRECT.list:776 `DOMAIN-SUFFIX,autonavi.com` |
| Shadowrocket-rules/apple.list:245 `DOMAIN-SUFFIX,apple.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/apple.list:248 `DOMAIN-SUFFIX,apple.com.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/apple.list:248 `DOMAIN-SUFFIX,apple.com.cn` | apple-2/DIRECT.list:837 `DOMAIN-SUFFIX,com.cn` |
| Shadowrocket-rules/apple.list:263 `DOMAIN-SUFFIX,icloud.com.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/apple.list:263 `DOMAIN-SUFFIX,icloud.com.cn` | apple-2/DIRECT.list:837 `DOMAIN-SUFFIX,com.cn` |
| Shadowrocket-rules/google.list:4 `DOMAIN,accounts.google.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| Shadowrocket-rules/google.list:5 `DOMAIN,accounts.google.com.sg` | apple-2/SGA.list:58 `DOMAIN-SUFFIX,sg` |
| Shadowrocket-rules/google.list:10 `DOMAIN,adservice.google.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| Shadowrocket-rules/google.list:11 `DOMAIN,adservice.google.com.sg` | apple-2/SGA.list:58 `DOMAIN-SUFFIX,sg` |
| Shadowrocket-rules/google.list:29 `DOMAIN,ci3.googleusercontent.com` | Shadowrocket-rules/youtube.list:61 `DOMAIN-SUFFIX,googleusercontent.com` |
| Shadowrocket-rules/google.list:49 `DOMAIN,drive-thirdparty.googleusercontent.com` | Shadowrocket-rules/youtube.list:61 `DOMAIN-SUFFIX,googleusercontent.com` |
| Shadowrocket-rules/google.list:90 `DOMAIN,lh3.googleusercontent.com` | Shadowrocket-rules/youtube.list:61 `DOMAIN-SUFFIX,googleusercontent.com` |
| Shadowrocket-rules/google.list:97 `DOMAIN,mail.googleusercontent.com` | Shadowrocket-rules/youtube.list:61 `DOMAIN-SUFFIX,googleusercontent.com` |
| Shadowrocket-rules/google.list:115 `DOMAIN,newsstand.googleusercontent.com` | Shadowrocket-rules/youtube.list:61 `DOMAIN-SUFFIX,googleusercontent.com` |
| Shadowrocket-rules/google.list:153 `DOMAIN,sp1.googleusercontent.com` | Shadowrocket-rules/youtube.list:61 `DOMAIN-SUFFIX,googleusercontent.com` |
| Shadowrocket-rules/google.list:169 `DOMAIN,tpc.googlesyndication.com` | Shadowrocket-rules/youtube.list:59 `DOMAIN-SUFFIX,googlesyndication.com` |
| Shadowrocket-rules/google.list:178 `DOMAIN,www.google.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/google.list:179 `DOMAIN,www.google.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| Shadowrocket-rules/google.list:180 `DOMAIN,www.googleadservices.com` | Shadowrocket-rules/youtube.list:58 `DOMAIN-SUFFIX,googleadservices.com` |
| Shadowrocket-rules/google.list:210 `DOMAIN-SUFFIX,ggpht.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/google.list:217 `DOMAIN-SUFFIX,google.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/google.list:218 `DOMAIN-SUFFIX,google.co.jp` | apple-2/JP.list:2 `DOMAIN-SUFFIX,jp` |
| Shadowrocket-rules/google.list:221 `DOMAIN-SUFFIX,google.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| Shadowrocket-rules/google.list:222 `DOMAIN-SUFFIX,google.com.sg` | apple-2/SGA.list:58 `DOMAIN-SUFFIX,sg` |
| Shadowrocket-rules/google.list:239 `DOMAIN-SUFFIX,googleusercontent.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/meta.list:17 `DOMAIN,ir-sdk.guardease.com` | apple-2/DIRECT.list:883 `DOMAIN-SUFFIX,guardease.com` |
| Shadowrocket-rules/raddit.list:30 `DOMAIN,www.recaptcha.net` | Shadowrocket-rules/google.list:257 `DOMAIN-SUFFIX,recaptcha.net` |
| Shadowrocket-rules/tiktok.list:17 `DOMAIN,cdnjs.cloudflare.com` | apple-2/USA.list:23 `DOMAIN-SUFFIX,cloudflare.com` |
| Shadowrocket-rules/tiktok.list:52 `DOMAIN,webcast-ws16-normal-useast8.tiktokv.us` | apple-2/USA.list:29 `DOMAIN-SUFFIX,us` |
| Shadowrocket-rules/tiktok.list:79 `DOMAIN-SUFFIX,tiktokv.us` | apple-2/USA.list:29 `DOMAIN-SUFFIX,us` |
| Shadowrocket-rules/wechat.list:10 `DOMAIN,asearch.alicdn.com` | apple-2/DIRECT.list:757 `DOMAIN-SUFFIX,alicdn.com` |
| Shadowrocket-rules/wechat.list:11 `DOMAIN,audid-api.taobao.com` | apple-2/DIRECT.list:1047 `DOMAIN-SUFFIX,taobao.com` |
| Shadowrocket-rules/wechat.list:14 `DOMAIN,bcvideo.qpic.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:15 `DOMAIN,cdn.dcloud.net.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:15 `DOMAIN,cdn.dcloud.net.cn` | apple-2/DIRECT.list:990 `DOMAIN-SUFFIX,net.cn` |
| Shadowrocket-rules/wechat.list:16 `DOMAIN,cloud.tgpa.qq.com` | Shadowrocket-rules/K.list:102 `DOMAIN-SUFFIX,tgpa.qq.com` |
| Shadowrocket-rules/wechat.list:18 `DOMAIN,datagw-edge.alipay.com` | apple-2/DIRECT.list:762 `DOMAIN-SUFFIX,alipay.com` |
| Shadowrocket-rules/wechat.list:21 `DOMAIN,dns.weixin.qq.com.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:21 `DOMAIN,dns.weixin.qq.com.cn` | apple-2/DIRECT.list:837 `DOMAIN-SUFFIX,com.cn` |
| Shadowrocket-rules/wechat.list:35 `DOMAIN,gtimg.wechatpay.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:35 `DOMAIN,gtimg.wechatpay.cn` | apple-2/DIRECT.list:1091 `DOMAIN-SUFFIX,wechatpay.cn` |
| Shadowrocket-rules/wechat.list:42 `DOMAIN,hkshort.mixpay.wechatpay.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:42 `DOMAIN,hkshort.mixpay.wechatpay.cn` | apple-2/DIRECT.list:1091 `DOMAIN-SUFFIX,wechatpay.cn` |
| Shadowrocket-rules/wechat.list:44 `DOMAIN,hkshort.snspay.wechatpay.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:44 `DOMAIN,hkshort.snspay.wechatpay.cn` | apple-2/DIRECT.list:1091 `DOMAIN-SUFFIX,wechatpay.cn` |
| Shadowrocket-rules/wechat.list:47 `DOMAIN,imageadv.ccb.com` | apple-2/DIRECT.list:807 `DOMAIN-SUFFIX,ccb.com` |
| Shadowrocket-rules/wechat.list:48 `DOMAIN,img01.yzcdn.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:50 `DOMAIN,kf.wxpapp.wechatpay.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:50 `DOMAIN,kf.wxpapp.wechatpay.cn` | apple-2/DIRECT.list:1091 `DOMAIN-SUFFIX,wechatpay.cn` |
| Shadowrocket-rules/wechat.list:51 `DOMAIN,launchwxacode.wxqcloud.qq.com.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:51 `DOMAIN,launchwxacode.wxqcloud.qq.com.cn` | apple-2/DIRECT.list:837 `DOMAIN-SUFFIX,com.cn` |
| Shadowrocket-rules/wechat.list:52 `DOMAIN,liteappcdn.wechatpay.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:52 `DOMAIN,liteappcdn.wechatpay.cn` | apple-2/DIRECT.list:1091 `DOMAIN-SUFFIX,wechatpay.cn` |
| Shadowrocket-rules/wechat.list:53 `DOMAIN,log.wechatpay.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:53 `DOMAIN,log.wechatpay.cn` | apple-2/DIRECT.list:1091 `DOMAIN-SUFFIX,wechatpay.cn` |
| Shadowrocket-rules/wechat.list:54 `DOMAIN,mdn-hs.alipayobjects.com` | apple-2/DIRECT.list:766 `DOMAIN-SUFFIX,alipayobjects.com` |
| Shadowrocket-rules/wechat.list:55 `DOMAIN,mdn.alipayobjects.com` | apple-2/DIRECT.list:766 `DOMAIN-SUFFIX,alipayobjects.com` |
| Shadowrocket-rules/wechat.list:56 `DOMAIN,mgw.alipay.com` | apple-2/DIRECT.list:762 `DOMAIN-SUFFIX,alipay.com` |
| Shadowrocket-rules/wechat.list:58 `DOMAIN,mmbiz.qlogo.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:59 `DOMAIN,mmbiz.qpic.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:61 `DOMAIN,mmecoa.qpic.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:62 `DOMAIN,mmsns.qpic.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:68 `DOMAIN,payapp.wechatpay.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:68 `DOMAIN,payapp.wechatpay.cn` | apple-2/DIRECT.list:1091 `DOMAIN-SUFFIX,wechatpay.cn` |
| Shadowrocket-rules/wechat.list:71 `DOMAIN,prewxacode.wxqcloud.qq.com.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:71 `DOMAIN,prewxacode.wxqcloud.qq.com.cn` | apple-2/DIRECT.list:837 `DOMAIN-SUFFIX,com.cn` |
| Shadowrocket-rules/wechat.list:74 `DOMAIN,res.wxqcloud.qq.com.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:74 `DOMAIN,res.wxqcloud.qq.com.cn` | apple-2/DIRECT.list:837 `DOMAIN-SUFFIX,com.cn` |
| Shadowrocket-rules/wechat.list:75 `DOMAIN,restapi.amap.com` | apple-2/DIRECT.list:770 `DOMAIN-SUFFIX,amap.com` |
| Shadowrocket-rules/wechat.list:79 `DOMAIN,shmmsns.qpic.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:80 `DOMAIN,short.mixpay.wechatpay.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:80 `DOMAIN,short.mixpay.wechatpay.cn` | apple-2/DIRECT.list:1091 `DOMAIN-SUFFIX,wechatpay.cn` |
| Shadowrocket-rules/wechat.list:86 `DOMAIN,webapi.amap.com` | apple-2/DIRECT.list:770 `DOMAIN-SUFFIX,amap.com` |
| Shadowrocket-rules/wechat.list:92 `DOMAIN,wx.qlogo.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:96 `DOMAIN,wxpay_oversea.cdn-go.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:97 `DOMAIN,wxpaylogo.qpic.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:123 `DOMAIN-SUFFIX,qlogo.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:124 `DOMAIN-SUFFIX,qpic.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:131 `DOMAIN-SUFFIX,url.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/wechat.list:140 `DOMAIN-SUFFIX,wx.qlogo.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| Shadowrocket-rules/x.list:37 `DOMAIN-SUFFIX,twitterstat.us` | apple-2/USA.list:29 `DOMAIN-SUFFIX,us` |
| Shadowrocket-rules/youtube.list:2 `DOMAIN,accountcapabilities-pa.googleapis.com` | Shadowrocket-rules/google.list:227 `DOMAIN-SUFFIX,googleapis.com` |
| Shadowrocket-rules/youtube.list:4 `DOMAIN,ad.doubleclick.net` | Shadowrocket-rules/google.list:203 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/youtube.list:11 `DOMAIN,crashlyticsreports-pa.googleapis.com` | Shadowrocket-rules/google.list:227 `DOMAIN-SUFFIX,googleapis.com` |
| Shadowrocket-rules/youtube.list:13 `DOMAIN,encrypted-tbn0.gstatic.com` | Shadowrocket-rules/google.list:244 `DOMAIN-SUFFIX,gstatic.com` |
| Shadowrocket-rules/youtube.list:14 `DOMAIN,encrypted-tbn2.gstatic.com` | Shadowrocket-rules/google.list:244 `DOMAIN-SUFFIX,gstatic.com` |
| Shadowrocket-rules/youtube.list:16 `DOMAIN,googleads.g.doubleclick.net` | Shadowrocket-rules/google.list:203 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/youtube.list:17 `DOMAIN,growth-pa.googleapis.com` | Shadowrocket-rules/google.list:227 `DOMAIN-SUFFIX,googleapis.com` |
| Shadowrocket-rules/youtube.list:20 `DOMAIN,iosantiabuse-pa.googleapis.com` | Shadowrocket-rules/google.list:227 `DOMAIN-SUFFIX,googleapis.com` |
| Shadowrocket-rules/youtube.list:26 `DOMAIN,notifications-pa.googleapis.com` | Shadowrocket-rules/google.list:227 `DOMAIN-SUFFIX,googleapis.com` |
| Shadowrocket-rules/youtube.list:27 `DOMAIN,pagead-googlehosted.l.google.com` | Shadowrocket-rules/google.list:220 `DOMAIN-SUFFIX,google.com` |
| Shadowrocket-rules/youtube.list:28 `DOMAIN,pagead2.googlesyndication.com` | Shadowrocket-rules/google.list:234 `DOMAIN-SUFFIX,googlesyndication.com` |
| Shadowrocket-rules/youtube.list:29 `DOMAIN,pubads.g.doubleclick.net` | Shadowrocket-rules/google.list:203 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/youtube.list:34 `DOMAIN,securepubads.g.doubleclick.net` | Shadowrocket-rules/google.list:203 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/youtube.list:37 `DOMAIN,static.doubleclick.net` | Shadowrocket-rules/google.list:203 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/youtube.list:38 `DOMAIN,stats.g.doubleclick.net` | Shadowrocket-rules/google.list:203 `DOMAIN-SUFFIX,doubleclick.net` |
| Shadowrocket-rules/youtube.list:40 `DOMAIN,suggestqueries.google.com` | Shadowrocket-rules/google.list:220 `DOMAIN-SUFFIX,google.com` |
| Shadowrocket-rules/youtube.list:42 `DOMAIN,tpc.googlesyndication.com` | Shadowrocket-rules/google.list:234 `DOMAIN-SUFFIX,googlesyndication.com` |
| Shadowrocket-rules/youtube.list:45 `DOMAIN,video-stats.l.google.com` | Shadowrocket-rules/google.list:220 `DOMAIN-SUFFIX,google.com` |
| Shadowrocket-rules/youtube.list:46 `DOMAIN,video.google.com` | Shadowrocket-rules/google.list:220 `DOMAIN-SUFFIX,google.com` |
| Shadowrocket-rules/youtube.list:47 `DOMAIN,www.google.com` | Shadowrocket-rules/google.list:220 `DOMAIN-SUFFIX,google.com` |
| Shadowrocket-rules/youtube.list:52 `DOMAIN,youtube.googleapis.com` | Shadowrocket-rules/google.list:227 `DOMAIN-SUFFIX,googleapis.com` |
| Shadowrocket-rules/youtube.list:53 `DOMAIN,youtubei.googleapis.com` | Shadowrocket-rules/google.list:227 `DOMAIN-SUFFIX,googleapis.com` |
| Shadowrocket-rules/youtube.list:54 `DOMAIN,ytimg.l.google.com` | Shadowrocket-rules/google.list:220 `DOMAIN-SUFFIX,google.com` |
| Shadowrocket-rules/youtube.list:55 `DOMAIN,ytstatic.l.google.com` | Shadowrocket-rules/google.list:220 `DOMAIN-SUFFIX,google.com` |
| apple-2/DIRECT.list:8 `DOMAIN,imgs.alipay.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:9 `DOMAIN,raccoon.antbank.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:34 `DOMAIN,71wx.baosteel.com` | Shadowrocket-rules/wechat.list:113 `DOMAIN-SUFFIX,baosteel.com` |
| apple-2/DIRECT.list:37 `DOMAIN,aa.online-metrix.net` | Shadowrocket-rules/OCBC.list:79 `DOMAIN-SUFFIX,online-metrix.net` |
| apple-2/DIRECT.list:42 `DOMAIN,access1.tpns.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| apple-2/DIRECT.list:80 `DOMAIN,api.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:85 `DOMAIN,api.paypal.com` | Shadowrocket-rules/apple.list:274 `DOMAIN-SUFFIX,paypal.com` |
| apple-2/DIRECT.list:85 `DOMAIN,api.paypal.com` | apple-2/HKA.list:95 `DOMAIN-SUFFIX,paypal.com` |
| apple-2/DIRECT.list:91 `DOMAIN,apis.map.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:110 `DOMAIN,apple-pay-gateway.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:112 `DOMAIN,applepay.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:125 `DOMAIN,asset.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:129 `DOMAIN,auth.alipay.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:147 `DOMAIN,bochk01.etnet.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:149 `DOMAIN,bochk02.etnet.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:150 `DOMAIN,bochkapp01.etnet.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:157 `DOMAIN,canvas-cdn.gdt.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:180 `DOMAIN,cdnbc-wup.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:181 `DOMAIN,cdnhsbcrhostorage.azureedge.net` | Shadowrocket-rules/Microsoft.list:52 `DOMAIN-SUFFIX,azureedge.net` |
| apple-2/DIRECT.list:183 `DOMAIN,cdntm.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:187 `DOMAIN,cl3.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:202 `DOMAIN,courier.push.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:202 `DOMAIN,courier.push.apple.com` | Shadowrocket-rules/apple.list:276 `DOMAIN-SUFFIX,push.apple.com` |
| apple-2/DIRECT.list:222 `DOMAIN,down-30005.sz.gfp.tencent-cloud.com` | Shadowrocket-rules/wechat.list:127 `DOMAIN-SUFFIX,tencent-cloud.com` |
| apple-2/DIRECT.list:267 `DOMAIN,gs-loc-cn.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:273 `DOMAIN,h.trace.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:280 `DOMAIN,h64.online-metrix.net` | Shadowrocket-rules/OCBC.list:79 `DOMAIN-SUFFIX,online-metrix.net` |
| apple-2/DIRECT.list:282 `DOMAIN,hc.tdm.qq.com` | Shadowrocket-rules/K.list:100 `DOMAIN-SUFFIX,tdm.qq.com` |
| apple-2/DIRECT.list:282 `DOMAIN,hc.tdm.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:302 `DOMAIN,ifs-wpc-device.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:335 `DOMAIN,investments4.personal-banking.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:336 `DOMAIN,ios.bugly.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:338 `DOMAIN,ipv6.kg.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:347 `DOMAIN,js.adsrvr.org` | Shadowrocket-rules/LINE.list:139 `DOMAIN-SUFFIX,adsrvr.org` |
| apple-2/DIRECT.list:361 `DOMAIN,learn.baowugroup.com` | Shadowrocket-rules/wechat.list:114 `DOMAIN-SUFFIX,baowugroup.com` |
| apple-2/DIRECT.list:362 `DOMAIN,license.vod2.myqcloud.com` | Shadowrocket-rules/wechat.list:119 `DOMAIN-SUFFIX,myqcloud.com` |
| apple-2/DIRECT.list:379 `DOMAIN,m.mobilex-static.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:386 `DOMAIN,map.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:387 `DOMAIN,mapapi.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:407 `DOMAIN,meeting.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| apple-2/DIRECT.list:444 `DOMAIN,nc-pod9-smp-device.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:463 `DOMAIN,odin-signals.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:466 `DOMAIN,online-banking.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:467 `DOMAIN,open.alipay.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:485 `DOMAIN,pass.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:486 `DOMAIN,pay.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:489 `DOMAIN,payment.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:497 `DOMAIN,pingjs.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:502 `DOMAIN,portal.payme.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:503 `DOMAIN,pr.map.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:509 `DOMAIN,probe.icloud.com` | Shadowrocket-rules/apple.list:261 `DOMAIN-SUFFIX,icloud.com` |
| apple-2/DIRECT.list:520 `DOMAIN,raccoon.antbank.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:521 `DOMAIN,rbwm-api.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:522 `DOMAIN,rdelivery.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:523 `DOMAIN,receiver.tdm.qq.com` | Shadowrocket-rules/K.list:100 `DOMAIN-SUFFIX,tdm.qq.com` |
| apple-2/DIRECT.list:523 `DOMAIN,receiver.tdm.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:532 `DOMAIN,rmonitor.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:543 `DOMAIN,sdk.e.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:546 `DOMAIN,sdkreport.e.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:550 `DOMAIN,security.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:562 `DOMAIN,shortconn.im.qcloud.com` | Shadowrocket-rules/wechat.list:121 `DOMAIN-SUFFIX,qcloud.com` |
| apple-2/DIRECT.list:569 `DOMAIN,smp-paymentservices.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:578 `DOMAIN,sp.analytics.yahoo.com` | Shadowrocket-rules/LINE.list:127 `DOMAIN-SUFFIX,yahoo.com` |
| apple-2/DIRECT.list:603 `DOMAIN,tangram.e.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:611 `DOMAIN,tj-pod1-smp-device.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:613 `DOMAIN,tmead.y.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:614 `DOMAIN,tmeadcomm.y.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:615 `DOMAIN,tmeadcommquic.y.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:618 `DOMAIN,tp2p.kg.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:634 `DOMAIN,us.l.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:639 `DOMAIN,v.gdt.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:652 `DOMAIN,wallet.apple.com` | Shadowrocket-rules/apple.list:246 `DOMAIN-SUFFIX,apple.com` |
| apple-2/DIRECT.list:665 `DOMAIN,wst.wxapp.tc.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:675 `DOMAIN,www.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:678 `DOMAIN,www.paypalobjects.com` | Shadowrocket-rules/apple.list:275 `DOMAIN-SUFFIX,paypalobjects.com` |
| apple-2/DIRECT.list:681 `DOMAIN,www.redhotoffers.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:687 `DOMAIN,xs.gdt.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:689 `DOMAIN,y.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:715 `DOMAIN,pro.bugly.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:716 `DOMAIN,oth.str.mdt.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:717 `DOMAIN,mazu.m.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:720 `DOMAIN,gatherer.m.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:722 `DOMAIN,browsertdidticket.m.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:723 `DOMAIN,thirdwx.qlogo.cn` | Shadowrocket-rules/wechat.list:123 `DOMAIN-SUFFIX,qlogo.cn` |
| apple-2/DIRECT.list:750 `DOMAIN-SUFFIX,about.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:763 `DOMAIN-SUFFIX,alipay.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:764 `DOMAIN-SUFFIX,alipay.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:801 `DOMAIN-SUFFIX,bochk.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:802 `DOMAIN-SUFFIX,bugly.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:872 `DOMAIN-SUFFIX,etnet.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:895 `DOMAIN-SUFFIX,hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:916 `DOMAIN-SUFFIX,jd.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:967 `DOMAIN-SUFFIX,mastercard.us` | apple-2/USA.list:29 `DOMAIN-SUFFIX,us` |
| apple-2/DIRECT.list:1003 `DOMAIN-SUFFIX,payme.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:1020 `DOMAIN-SUFFIX,redhotoffers.hsbc.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:1063 `DOMAIN-SUFFIX,tmall.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:1080 `DOMAIN-SUFFIX,visa.com.hk` | apple-2/HKA.list:87 `DOMAIN-SUFFIX,hk` |
| apple-2/DIRECT.list:1097 `DOMAIN-SUFFIX,weixinpay.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:1100 `DOMAIN-SUFFIX,wxpay.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/DIRECT.list:1113 `DOMAIN-SUFFIX,y.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/HKA.list:16 `DOMAIN,cgi.connect.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/HKA.list:18 `DOMAIN,dlied5.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/HKA.list:20 `DOMAIN,galileotelemetry.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| apple-2/HKA.list:32 `DOMAIN,img1.baidu.com` | apple-2/DIRECT.list:778 `DOMAIN-SUFFIX,baidu.com` |
| apple-2/HKA.list:35 `DOMAIN,it.hinews.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| apple-2/HKA.list:38 `DOMAIN,ogdb-cdn.intlgame.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| apple-2/HKA.list:40 `DOMAIN,pic.rmb.bdstatic.com` | apple-2/DIRECT.list:790 `DOMAIN-SUFFIX,bdstatic.com` |
| apple-2/HKA.list:45 `DOMAIN,sg.galileotelemetry.tencent.com` | Shadowrocket-rules/K.list:61 `DOMAIN-SUFFIX,galileotelemetry.tencent.com` |
| apple-2/HKA.list:45 `DOMAIN,sg.galileotelemetry.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| apple-2/HKA.list:46 `DOMAIN,sg.tux.qq.com` | Shadowrocket-rules/wechat.list:125 `DOMAIN-SUFFIX,qq.com` |
| apple-2/HKA.list:50 `DOMAIN,ww1.sinaimg.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| apple-2/HKA.list:54 `DOMAIN,www.hualigs.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| apple-2/HKA.list:55 `DOMAIN,www.paypalobjects.com` | Shadowrocket-rules/apple.list:275 `DOMAIN-SUFFIX,paypalobjects.com` |
| apple-2/HKA.list:56 `DOMAIN,youke.xn--y7xa690gmna.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| apple-2/HKA.list:57 `DOMAIN,youke1.picui.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| apple-2/HKA.list:86 `DOMAIN-SUFFIX,hinews.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| apple-2/HKA.list:98 `DOMAIN-SUFFIX,picui.cn` | apple-2/DIRECT.list:834 `DOMAIN-SUFFIX,cn` |
| apple-2/OK.list:2 `DOMAIN,gzaegis-1323700071.cos.ap-guangzhou.myqcloud.com` | Shadowrocket-rules/wechat.list:119 `DOMAIN-SUFFIX,myqcloud.com` |
| apple-2/OK.list:5 `DOMAIN,okcloud-aegis.oss-ap-southeast-1.aliyuncs.com` | apple-2/DIRECT.list:769 `DOMAIN-SUFFIX,aliyuncs.com` |
| apple-2/OK.list:8 `DOMAIN,shaegis-1323700071.cos.ap-shanghai.myqcloud.com` | Shadowrocket-rules/wechat.list:119 `DOMAIN-SUFFIX,myqcloud.com` |
| apple-2/SGA.list:3 `DOMAIN,api.onedrive.com` | Shadowrocket-rules/Microsoft.list:82 `DOMAIN-SUFFIX,onedrive.com` |
| apple-2/SGA.list:5 `DOMAIN,apps-api.microsofttranslator.com` | Shadowrocket-rules/Microsoft.list:71 `DOMAIN-SUFFIX,microsofttranslator.com` |
| apple-2/SGA.list:8 `DOMAIN,config.teams.microsoft.com` | Shadowrocket-rules/Microsoft.list:67 `DOMAIN-SUFFIX,microsoft.com` |
| apple-2/SGA.list:8 `DOMAIN,config.teams.microsoft.com` | Shadowrocket-rules/Microsoft.list:94 `DOMAIN-SUFFIX,teams.microsoft.com` |
| apple-2/SGA.list:13 `DOMAIN,experimental-api.asm.skype.com` | Shadowrocket-rules/Microsoft.list:90 `DOMAIN-SUFFIX,skype.com` |
| apple-2/SGA.list:14 `DOMAIN,firebaselogging-pa.googleapis.com` | Shadowrocket-rules/google.list:227 `DOMAIN-SUFFIX,googleapis.com` |
| apple-2/SGA.list:15 `DOMAIN,firebaseremoteconfigrealtime.googleapis.com` | Shadowrocket-rules/google.list:227 `DOMAIN-SUFFIX,googleapis.com` |
| apple-2/SGA.list:16 `DOMAIN,graph.microsoft.com` | Shadowrocket-rules/Microsoft.list:67 `DOMAIN-SUFFIX,microsoft.com` |
| apple-2/SGA.list:17 `DOMAIN,ic3.events.data.microsoft.com` | Shadowrocket-rules/Microsoft.list:67 `DOMAIN-SUFFIX,microsoft.com` |
| apple-2/SGA.list:26 `DOMAIN,self.events.data.microsoft.com` | Shadowrocket-rules/Microsoft.list:67 `DOMAIN-SUFFIX,microsoft.com` |
| apple-2/SGA.list:28 `DOMAIN,shortsgp.im.qcloud.com` | Shadowrocket-rules/wechat.list:121 `DOMAIN-SUFFIX,qcloud.com` |
| apple-2/SGA.list:32 `DOMAIN,teams.events.data.microsoft.com` | Shadowrocket-rules/Microsoft.list:67 `DOMAIN-SUFFIX,microsoft.com` |
| apple-2/SGA.list:34 `DOMAIN,time1.cloud.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| apple-2/SGA.list:35 `DOMAIN,time2.cloud.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| apple-2/SGA.list:36 `DOMAIN,time3.cloud.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| apple-2/SGA.list:37 `DOMAIN,time4.cloud.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| apple-2/SGA.list:38 `DOMAIN,time5.cloud.tencent.com` | Shadowrocket-rules/wechat.list:129 `DOMAIN-SUFFIX,tencent.com` |
| apple-2/SGA.list:41 `DOMAIN,westus2-2.in.applicationinsights.azure.com` | Shadowrocket-rules/Microsoft.list:49 `DOMAIN-SUFFIX,applicationinsights.azure.com` |
| apple-2/USA.list:1 `DOMAIN,a.thumbs.redditmedia.com` | Shadowrocket-rules/raddit.list:42 `DOMAIN-SUFFIX,redditmedia.com` |
| apple-2/USA.list:9 `DOMAIN,nexus-websocket-a.intercom.io` | Shadowrocket-rules/AI.list:71 `DOMAIN-SUFFIX,intercom.io` |

### 关键词或通配符与其他文件域名重叠：82 对

| 域名规则 | 关键词/通配符 |
|---|---|
| Shadowrocket-rules/AI.list:53 `DOMAIN,humb.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| Shadowrocket-rules/AI.list:54 `DOMAIN,register.appattest.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| Shadowrocket-rules/google.list:21 `DOMAIN,applecommerce-pa.googleapis.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:109 `DOMAIN,apple-interp.masternetchina.net` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:110 `DOMAIN,apple-pay-gateway.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:111 `DOMAIN,applecsb.crm.189.cn` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:112 `DOMAIN,applepay.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:187 `DOMAIN,cl3.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:202 `DOMAIN,courier.push.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:267 `DOMAIN,gs-loc-cn.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:302 `DOMAIN,ifs-wpc-device.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:444 `DOMAIN,nc-pod9-smp-device.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:463 `DOMAIN,odin-signals.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:485 `DOMAIN,pass.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:486 `DOMAIN,pay.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:488 `DOMAIN,payapplet.kunlunjyk.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:489 `DOMAIN,payment.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:569 `DOMAIN,smp-paymentservices.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:611 `DOMAIN,tj-pod1-smp-device.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| apple-2/DIRECT.list:652 `DOMAIN,wallet.apple.com` | Shadowrocket-rules/apple.list:278 `DOMAIN-KEYWORD,apple` |
| Shadowrocket-rules/LINE.list:80 `DOMAIN,attester.gateway.icloud.com` | Shadowrocket-rules/apple.list:282 `DOMAIN-KEYWORD,icloud` |
| apple-2/DIRECT.list:509 `DOMAIN,probe.icloud.com` | Shadowrocket-rules/apple.list:282 `DOMAIN-KEYWORD,icloud` |
| apple-2/DIRECT.list:758 `DOMAIN-SUFFIX,alicloud.com` | Shadowrocket-rules/apple.list:282 `DOMAIN-KEYWORD,icloud` |
| apple-2/DIRECT.list:891 `DOMAIN-SUFFIX,hicloud.com` | Shadowrocket-rules/apple.list:282 `DOMAIN-KEYWORD,icloud` |
| apple-2/DIRECT.list:897 `DOMAIN-SUFFIX,huaweicloud.com` | Shadowrocket-rules/apple.list:282 `DOMAIN-KEYWORD,icloud` |
| Shadowrocket-rules/LINE.list:74 `DOMAIN,googleads.g.doubleclick.net` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/LINE.list:76 `DOMAIN,www.google.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/LINE.list:82 `DOMAIN,92c0887480b22709a8ac84f1db33c9fc.safeframe.googlesyndication.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:2 `DOMAIN,accountcapabilities-pa.googleapis.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:11 `DOMAIN,crashlyticsreports-pa.googleapis.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:16 `DOMAIN,googleads.g.doubleclick.net` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:17 `DOMAIN,growth-pa.googleapis.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:20 `DOMAIN,iosantiabuse-pa.googleapis.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:24 `DOMAIN,manifest.googlevideo.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:26 `DOMAIN,notifications-pa.googleapis.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:27 `DOMAIN,pagead-googlehosted.l.google.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:28 `DOMAIN,pagead2.googlesyndication.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:30 `DOMAIN,r.googlevideo.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:31 `DOMAIN,redirector.googlevideo.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:40 `DOMAIN,suggestqueries.google.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:42 `DOMAIN,tpc.googlesyndication.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:45 `DOMAIN,video-stats.l.google.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:46 `DOMAIN,video.google.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:47 `DOMAIN,www.google.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:52 `DOMAIN,youtube.googleapis.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:53 `DOMAIN,youtubei.googleapis.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:54 `DOMAIN,ytimg.l.google.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:55 `DOMAIN,ytstatic.l.google.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:58 `DOMAIN-SUFFIX,googleadservices.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:59 `DOMAIN-SUFFIX,googlesyndication.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:60 `DOMAIN-SUFFIX,googletagservices.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:61 `DOMAIN-SUFFIX,googleusercontent.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:62 `DOMAIN-SUFFIX,googlevideo.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| apple-2/SGA.list:14 `DOMAIN,firebaselogging-pa.googleapis.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| apple-2/SGA.list:15 `DOMAIN,firebaseremoteconfigrealtime.googleapis.com` | Shadowrocket-rules/google.list:262 `DOMAIN-KEYWORD,google` |
| Shadowrocket-rules/youtube.list:2 `DOMAIN,accountcapabilities-pa.googleapis.com` | Shadowrocket-rules/google.list:263 `DOMAIN-KEYWORD,googleapis` |
| Shadowrocket-rules/youtube.list:11 `DOMAIN,crashlyticsreports-pa.googleapis.com` | Shadowrocket-rules/google.list:263 `DOMAIN-KEYWORD,googleapis` |
| Shadowrocket-rules/youtube.list:17 `DOMAIN,growth-pa.googleapis.com` | Shadowrocket-rules/google.list:263 `DOMAIN-KEYWORD,googleapis` |
| Shadowrocket-rules/youtube.list:20 `DOMAIN,iosantiabuse-pa.googleapis.com` | Shadowrocket-rules/google.list:263 `DOMAIN-KEYWORD,googleapis` |
| Shadowrocket-rules/youtube.list:26 `DOMAIN,notifications-pa.googleapis.com` | Shadowrocket-rules/google.list:263 `DOMAIN-KEYWORD,googleapis` |
| Shadowrocket-rules/youtube.list:52 `DOMAIN,youtube.googleapis.com` | Shadowrocket-rules/google.list:263 `DOMAIN-KEYWORD,googleapis` |
| Shadowrocket-rules/youtube.list:53 `DOMAIN,youtubei.googleapis.com` | Shadowrocket-rules/google.list:263 `DOMAIN-KEYWORD,googleapis` |
| apple-2/SGA.list:14 `DOMAIN,firebaselogging-pa.googleapis.com` | Shadowrocket-rules/google.list:263 `DOMAIN-KEYWORD,googleapis` |
| apple-2/SGA.list:15 `DOMAIN,firebaseremoteconfigrealtime.googleapis.com` | Shadowrocket-rules/google.list:263 `DOMAIN-KEYWORD,googleapis` |
| Shadowrocket-rules/youtube.list:61 `DOMAIN-SUFFIX,googleusercontent.com` | Shadowrocket-rules/google.list:264 `DOMAIN-KEYWORD,googleusercontent` |
| Shadowrocket-rules/youtube.list:13 `DOMAIN,encrypted-tbn0.gstatic.com` | Shadowrocket-rules/google.list:265 `DOMAIN-KEYWORD,gstatic` |
| Shadowrocket-rules/youtube.list:14 `DOMAIN,encrypted-tbn2.gstatic.com` | Shadowrocket-rules/google.list:265 `DOMAIN-KEYWORD,gstatic` |
| apple-2/DIRECT.list:674 `DOMAIN,www.gstatic.cn` | Shadowrocket-rules/google.list:265 `DOMAIN-KEYWORD,gstatic` |
| Shadowrocket-rules/apple.list:40 `DOMAIN,api.translate.apple.com` | Shadowrocket-rules/google.list:267 `DOMAIN-KEYWORD,translate` |
| Shadowrocket-rules/apple.list:220 `DOMAIN,translate.apple.com` | Shadowrocket-rules/google.list:267 `DOMAIN-KEYWORD,translate` |
| apple-2/HKA.list:10 `DOMAIN,annotranslate.files.wordpress.com` | Shadowrocket-rules/google.list:267 `DOMAIN-KEYWORD,translate` |
| Shadowrocket-rules/LINE.list:82 `DOMAIN,92c0887480b22709a8ac84f1db33c9fc.safeframe.googlesyndication.com` | Shadowrocket-rules/google.list:268 `DOMAIN-WILDCARD,*.safeframe.googlesyndication.com` |
| Shadowrocket-rules/youtube.list:13 `DOMAIN,encrypted-tbn0.gstatic.com` | Shadowrocket-rules/google.list:271 `DOMAIN-WILDCARD,encrypted-tbn*.gstatic.com` |
| Shadowrocket-rules/youtube.list:14 `DOMAIN,encrypted-tbn2.gstatic.com` | Shadowrocket-rules/google.list:271 `DOMAIN-WILDCARD,encrypted-tbn*.gstatic.com` |
| apple-2/USA.list:1 `DOMAIN,a.thumbs.redditmedia.com` | Shadowrocket-rules/raddit.list:47 `DOMAIN-KEYWORD,reddit` |
| apple-2/DIRECT.list:1100 `DOMAIN-SUFFIX,wxpay.qq.com` | Shadowrocket-rules/wechat.list:142 `DOMAIN-WILDCARD,wx*.qq.com` |
| apple-2/DIRECT.list:361 `DOMAIN,learn.baowugroup.com` | Shadowrocket-rules/wechat.list:157 `DOMAIN-KEYWORD,baowu` |
| Shadowrocket-rules/google.list:90 `DOMAIN,lh3.googleusercontent.com` | Shadowrocket-rules/youtube.list:76 `DOMAIN-WILDCARD,lh*.googleusercontent.com` |
| Shadowrocket-rules/apple.list:201 `DOMAIN,smp-device-content.apple.com` | apple-2/DIRECT.list:1143 `DOMAIN-KEYWORD,smp-device` |
| Shadowrocket-rules/AI.list:33 `DOMAIN,browser-intake-datadoghq.com` | apple-2/HKA.list:111 `DOMAIN-KEYWORD,datadoghq` |
| Shadowrocket-rules/AI.list:34 `DOMAIN,rum.browser-intake-datadoghq.com` | apple-2/HKA.list:111 `DOMAIN-KEYWORD,datadoghq` |
| apple-2/USA.list:26 `DOMAIN-SUFFIX,datadoghq.com` | apple-2/HKA.list:111 `DOMAIN-KEYWORD,datadoghq` |

## 下一步

获取当前 Shadowrocket 主配置（可删除订阅链接、节点密码）后，核对各 RULE-SET 实际策略、优先级、IP 地理归属和兜底规则。先验证银行、微信、支付直连例外，再验证应用专组与地区组，最后检查地理与兜底。

本审计为静态文本检查，未执行实机网络测试。
