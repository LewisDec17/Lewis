# Last updated：Fri, Dec 4, 2026

# 自用规则。其他人不建议用，因为会根据自己需求不定期修改或删除。
# Please note: These rules are tailored for personal use and may be updated or removed irregularly. External use is not recommended

# RulesetAnchor
AI.list 走美国  
Amazon.list 走直连  
Amazon_Japan.list 走日本  
Direct.list 走直连  
Foreign.list 走跟google一个节点  
Google_China.list 走跟google一个节点  
Talkatone.list 走美国  
TmallJingLing.list 走直连  
WeChat.list 走直连  
ZhiLian.list 走直连  
ZiDingYiGuiZeji.list 走直连  

# 规则类型,写法格式示例,适用场景与说明
# 精确域名 (DOMAIN)
- DOMAIN,ad.example.com,⚔️⛔ 拒绝
- DOMAIN,ad.example.com
- 仅拦截这一个确切的广告子域名，误杀风险最低。

# 域名后缀 (DOMAIN-SUFFIX)
- DOMAIN-SUFFIX,pangolin-sdk-toutiao.com,⚔️⛔ 拒绝  
- DOMAIN-SUFFIX,pangolin-sdk-toutiao.com  
- 拦截该主域名及其所有子域名（如 *.pangolin-sdk-toutiao.com），适合纯广告联盟域名。

# 域名关键字 (DOMAIN-KEYWORD)
- DOMAIN-KEYWORD,adservice,⚔️⛔ 拒绝
- DOMAIN-KEYWORD,adservice
- 拦截所有包含该关键字的域名（慎用，关键字太短容易误伤正常功能）。

# 指定 IP / 网段(IP-CIDR)
- IP-CIDR,47.246.103.9/32,⚔️⛔ 拒绝,no-resolve
- IP-CIDR,47.246.103.9/32,no-resolve
- 针对直接通过 IP 请求、没有域名的广告服务器；务必加上 ,no-resolve 防止触发多余 DNS 解析。

# 组合条件 (AND)
- AND,((SRC-IP-CIDR,192.168.2.122/32),(DOMAIN-SUFFIX,example.com)),⚔️⛔ 拒绝
- AND,((SRC-IP-CIDR,192.168.2.122/32),(DOMAIN-SUFFIX,example.com))
- 仅针对某台设备（如 iPhone 16）拦截特定域名，不影响家里其他设备或电脑。

# 其它
custom_proxy_group=🇭🇰 香港节点`select`(?=.*(香港|HK|Hong Kong|🇭🇰|HongKong))^((?!(游戏|剩余|流量)).)*$
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
"))^((" 排除后面的
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

custom_proxy_group=⭐ 台湾故转`fallback`!!GROUPID=!0!!(台湾|台灣|台|新北|彰化|TW|Taiwan)(?!.*(深港|家宽|游戏|剩余|流量|0.5|0.5倍|0.5x|2.0|2倍|2x|3.0|3倍|3x|4.0|4倍|4x|5.0|5倍|5x|10x))`http://www.gstatic.com/generate_204`300,,50
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
“)(?!.*(” 包含后面的
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


https://github.com/LewisDec17/Lewis/commits/main  
https://github.com/LewisDec17/Lewis/commits/RulesetAnchor  
https://github.com/LewisDec17/Lewis/commits/Shadowrocket  
https://github.com/LewisDec17/Lewis/commits/ziyong  
