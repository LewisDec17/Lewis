# Last updated：Fri, Dec 4, 2026

# 自用规则。其他人不建议用，因为会根据自己需求不定期修改或删除。
# Please note: These rules are tailored for personal use and may be updated or removed irregularly. External use is not recommended

# RulesetAnchor

AI.list 走美国
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Amazon.list 走直连
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
#  Amazon_Japan.list 走日本
#  Direct.list 走直连
# Foreign.list 走跟google一个节点
# Google_China.list 走跟google一个节点
# Talkatone.list 走美国
# TmallJingLing.list 走直连
# WeChat.list 走直连
# ZhiLian.list 走直连
# ZiDingYiGuiZeji.list 走直连


custom_proxy_group=🇭🇰 香港节点`select`(?=.*(香港|HK|Hong Kong|🇭🇰|HongKong))^((?!(游戏|剩余|流量)).)*$
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
"))^((" 排除后面的
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

custom_proxy_group=⭐ 台湾故转`fallback`!!GROUPID=!0!!(台湾|台灣|台|新北|彰化|TW|Taiwan)(?!.*(深港|家宽|游戏|剩余|流量|0.5|0.5倍|0.5x|2.0|2倍|2x|3.0|3倍|3x|4.0|4倍|4x|5.0|5倍|5x|10x))`http://www.gstatic.com/generate_204`300,,50
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
“)(?!.*(” 包含后面的
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
