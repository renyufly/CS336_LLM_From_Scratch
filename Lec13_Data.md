Data is the most important thing to get right in training language models. 

开源model也会对使用的data source保密，

因为：

1. Competitive dynamics 
2. Copyright liability

之前，数据工作意味着对标记数据进行大量标注，以用于监督学习。

现在的 data 标注（annotation）较少，但是 curation and cleaning（筛选与清洗）还很重要。

数据本质上是一个长尾问题，其规模取决于人类的努力程度。

- 预训练：使用原始文本（例如，来自网络的文档）进行训练
- 训练中期：使用更多高质量数据进行训练以增强能力
- 训练后：使用聊天记录或强化学习进行训练



Base model：预训练后 + 中期训练后

Instruct/chat model：after post-training

> 越来越多的 Base Model 不再发布



## 数据来源

需要 **crawler（爬虫程序）** 来 发现网页（从一组种子网页开始）、下载已发现的网页。

但是 也不能直接运行爬虫程序下载互联网上的所有网页。

- 许多网页是 Dynamic content：需要点击按钮并提交表单才能访问内容

  > Discord

- 一些网页需要  Authentication：登录账号（通常还需要付费）

  > Facebook、X、纽约时报

- 根据 robots.txt 文件，禁止下载某些内容。

- 网站可能会使用 Cloudflare 来检测和阻止机器人活动（例如启用验证码  CAPTCHAs）

- 网站可能会屏蔽某些 IP 地址/国家/地区

- 法律限制：服务条款可能禁止使用机器人下载。

对爬虫的限制措施随着时间的推移而不断加强。

但存在 Shadow libraries：如 Z-Library。可以无视版权并绕过付费墙，但从法律角度来看，这属于盗版和侵犯版权。



