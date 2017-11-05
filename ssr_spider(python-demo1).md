#！/usr/bin/env python
# -*- coding:utf-8 -*-
#author：x-f

from urllib import request
import re
#  网址
first_url = "https://ss.ishadowx.net"
#打开网址读出源码
html = request.urlopen(first_url).read().decode('utf-8')
#封装成字典
info = { }
#IP地址匹配
info['ip_address'] = re.findall(r'<div class="hover-text">.*?<span id="ipssra">(.*?)</span>',html,re.S)
#密码匹配
info['pwssord'] = re.findall(r'<div class="hover-text">.*?<span id="pwssra">(.*?)</span>',html,re.S)
#打印信息
print(info)

