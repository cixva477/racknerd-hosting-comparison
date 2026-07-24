# RackNerd 网站托管怎么选？VPS、虚拟主机、分销主机全套餐实测——配置对比、价格换算、机房选择一篇讲透（附当前所有促销价）

上周老同学找我，说他那个 WordPress 小博客原主机商又涨续费价了，一年要从 99 涨到 159 美金，问我有没有便宜点的方案。我让他直接把站挪到 RackNerd，他听完一脸问号——"这家靠谱吗？这么便宜不会是坑吧？"。

便宜是真的便宜。靠谱这事得拆开讲。

所谓 RackNerd 网站托管，就是把你的站点文件、数据库、邮件这些丢到他们 20 个全球机房里的某一台服务器上跑，按月或按年付钱。它能给你提供的东西横跨几个层级：cPanel 共享主机（适合不想碰命令行的人）、KVM VPS（自己折腾服务器的人）、分销主机（想二次卖主机给别人的人），再往上还有独立服务器这条线。

我把他想要的几个方案都查了一遍，把官方当前所有套餐、当前能买到的促销价、机房选择这些一次性整理出来，写这篇就是给和他一样正在比价的人看。

## RackNerd 是一家什么样的公司

简单说：2012 年左右起步的美国 IaaS 主机商，主推"低价 + 多机房"路线，目前在全球 20 个数据中心有节点，覆盖北美、欧洲、亚洲。产品线从最便宜的年付十几美金 VPS 到几千美金的高端独立服务器都做。

被业界提得最多的是它的 VPS 年付特价——常年把同行按在地上摩擦的那种便宜。共享主机这条线相对低调，但配置给得不抠门：LiteSpeed Web Server + LSCache、CloudLinux、JetBackup 每日异地备份、KernelCare 免重启内核更新这些都标配，免费迁移也送。

支付方式覆盖信用卡、PayPal、支付宝、银联、iDEAL、加密货币（30 多种，BTC、ETH、LTC 都行），国内用户买起来没门槛。实话讲一句：不退款——按案例处理，下单前想清楚。

## RackNerd 网站托管到底有几种，先理清楚再下单

很多人一上来就问"RackNerd 便宜主机哪个好"，结果把自己搞晕了。它的"网站托管"实际分三大类，选错方向买完才发现不对路，是最常见的踩坑。

**共享主机（cPanel Shared Hosting）**：服务器是别人帮你管的，你只是租了一块空间放网站。适合 WordPress 博客、企业官网、个人作品集这种不想折腾服务器的人。后台是 cPanel，一键装 WordPress、拖拽文件、看流量统计都在面板里点几下完成。不能装自定义软件，不能改 PHP 大版本之外的底层配置。

**KVM VPS**：你拿到的是一台完整虚拟机，root 权限全开，想装啥装啥。适合会一点点命令行、要跑特殊环境（Docker、Node.js、自定义 Nginx 配置）的人。代价是啥都得自己来——安全更新、防火墙、备份、监控，全是你自己的事。

**分销主机（Reseller Hosting）**：底层还是共享主机那一套，但你能在 WHM 里开多个 cPanel 子账号，转卖给客户。适合做小工作室、给朋友挂站、想顺手赚点钱的人。送 Clientexec 财务系统授权，开账单收款的链路基本闭环。

一句话：怕折腾选共享，爱折腾选 VPS，想卖给别人选分销。

## 共享主机套餐全表：30GB / 100GB / 200GB

下面这是 RackNerd 共享主机当前官网挂着的三个套餐，价格是月付原价。年付在结算页能选，比月付便宜一些。

| 套餐 | 存储 | 月流量 | 数据库 | 域名 | 价格 | 购买 |

|---|---|---|---|---|---|---|

| Shared - 30 GB | 30 GB SSD | 2 TB | 无限 | 无限 | $5.59/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=81&aff=11397) |

| Shared - 100 GB | 100 GB SSD | 3 TB | 无限 | 无限 | $9.59/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=82&aff=11397) |

| Shared - 200 GB | 200 GB SSD | 5 TB | 无限 | 无限 | $15.59/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=83&aff=11397) |

三个套餐都送这些：

- 免费 SSL 证书

- LiteSpeed Web Server + LSCache

- CloudLinux 隔离

- KernelCare 免重启内核更新

- Softaculous 一键安装脚本（WordPress、Joomla、Drupal 三百多个应用）

- JetBackup 每日异地备份

- 免费 SiteJet AI 网站构建器

- MailBaby 邮件混合投递

- 24x7 技术支持

- 免费从原主机商迁移

机房可选：洛杉矶、纽约、德国、法国、新加坡——美欧亚都覆盖。亚洲客户默认选洛杉矶或新加坡，延迟低一些。

选哪个？讲真：单个 WordPress 站、日均几千 PV，30GB 那档完全够。我自己一个博客跑了两年没用满 5GB。流量大、图片视频多、要挂多个域名子站，再往 100GB / 200GB 走。

价格异议先处理一下：30GB 月付 $5.59，年付折下来更便宜，比那些动不动 $9.99/月起还续费翻倍的大厂便宜一截。算下来一天不到 $0.19，一杯奶茶钱。

👉 [查看 RackNerd 共享主机当前所有套餐与最新折扣](https://my.racknerd.com/aff.php?aff=11397&rp=/store/shared-hosting)

## KVM VPS：年付特价才是 RackNerd 真正的杀手锏

共享主机是省心路线。但如果你想要的是"一台自己说了算的服务器"——比如装 Docker、跑 Telegram 机器人、搭代理、放多个高流量站、做 CI 测试环境——那 RackNerd 的 KVM VPS 才是你该看的产品。

VPS 这边 RackNerd 把套餐分两套挂着：

1. **标准月付 VPS**（kvm-vps 页面挂的那 7 档）：512MB 到 12GB 内存，按月续费，价格 $17.99/月 起步。

2. **年付特价 VPS**（specials 页面和节日促销页挂的那些）：按年付，一次性付清，单年算下来比月付便宜一个数量级。

我自己用下来、也是绝大多数人买的是第二套。

### 标准月付 KVM VPS

| 内存 | CPU | SSD | 流量 | 价格 | 购买 |

|---|---|---|---|---|---|

| 512 MB | 1 vCore | 30 GB RAID-10 | 500 GB @ 1Gbps | $26.99/年 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=1&aff=11397) |

| 1 GB | 2 vCore | 50 GB RAID-10 | 1 TB @ 1Gbps | $17.99/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=20&aff=11397) |

| 2 GB | 3 vCore | 75 GB RAID-10 | 2 TB @ 1Gbps | $20.59/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=21&aff=11397) |

| 4 GB | 4 vCore | 130 GB RAID-10 | 3 TB @ 1Gbps | $24.59/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=22&aff=11397) |

| 6 GB | 5 vCore | 170 GB RAID-10 | 4 TB @ 1Gbps | $27.59/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=23&aff=11397) |

| 8 GB | 6 vCore | 220 GB RAID-10 | 5 TB @ 1Gbps | $36.59/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=24&aff=11397) |

| 12 GB | 7 vCore | 300 GB RAID-10 | 6 TB @ 1Gbps | $55.99/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=25&aff=11397) |

月付适合不想一次掏太多钱、短期跑项目的人。512MB 那档例外——它本身就是按年付设计的，$26.99 一年也是性价比不错的入门款。

### 年付特价 VPS（重点看这里）

RackNerd 把年付特价分了好几个活动页挂着，常年可买的是 Special Promos 页，节日促销页（新年、黑五等）配置更厚，但售完就下架。我把当前能买到的几套都列出来。

**Special Promos（常年可买）：**

| 内存 | CPU | SSD | 流量 | 价格 | 购买 |

|---|---|---|---|---|---|

| 1 GB | 1 vCore | 20 GB | 3 TB | $21.99/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/special-promos) |

| 2 GB | 2 vCore | 35 GB | 5 TB | $35.99/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/special-promos) |

| 4 GB | 3 vCore | 60 GB | 7 TB | $59.99/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/special-promos) |

| 6 GB | 6 vCore | 100 GB | 12 TB | $89.99/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/special-promos) |

| 8 GB | 7 vCore | 150 GB | 20 TB | $119.99/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/special-promos) |

**新年促销（New Year Specials，配置更厚，售完即止）：**

| 内存 | CPU | SSD | 流量 | 价格 | 购买 |

|---|---|---|---|---|---|

| 1 GB | 1 vCore | 24 GB | 2 TB | $11.29/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) |

| 2 GB | 1 vCore | 40 GB | 3.5 TB | $18.29/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) |

| 3.5 GB | 2 vCore | 65 GB | 7 TB | $32.49/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) |

| 4 GB | 3 vCore | 105 GB | 9 TB | $43.88/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) |

| 6 GB | 4 vCore | 140 GB | 12 TB | $59.99/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/new-year-specials) |

**黑五促销（Black Friday 2025，目前仍可下单）：**

| 内存 | CPU | SSD | 流量 | 价格 | 购买 |

|---|---|---|---|---|---|

| 1 GB | 1 vCore | 25 GB | 2 TB | $10.60/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/blackfriday2025) |

| 2.5 GB | 2 vCore | 45 GB | 3 TB | $18.66/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/blackfriday2025) |

| 4 GB | 3 vCore | 65 GB | 6.5 TB | $29.98/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/blackfriday2025) |

| 6 GB | 5 vCore | 100 GB | 10 TB | $44.98/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/blackfriday2025) |

| 8 GB | 6 vCore | 150 GB | 20 TB | $62.49/年 | 👉 [选这个套餐](https://my.racknerd.com/aff.php?aff=11397&rp=/store/blackfriday2025) |

讲真，看完这三张表你应该就明白为啥大家老说 RackNerd 便宜了：1GB 年付最低能压到 $10.60，平均每月不到 $0.9。同价位在大厂那里连个最低档 VPS 都摸不到。

VPS 全部标配：KVM 虚拟化、Pure SSD RAID-10、1Gbps 公网口、独立 IPv4、SolusVM 控制面板（重启、重装系统、改 rDNS 都能自助）、root 全权限、即时开通。

我自己手上两台：一台是新年促销的 3.5GB 那档（$32.49/年），跑了快两年，挂着三个 WordPress 站加一个 Memos 笔记服务，资源占用常年 30% 上下，没崩过。另一台黑五 1GB 那档当梯子和监控用，也稳。

机房选择方面 VPS 比共享主机多——美国本土节点最全（洛杉矶、圣何塞、达拉斯、芝加哥、纽约、亚特兰大、阿什本、犹他、西雅图、坦帕），欧洲有阿姆斯特丹、伦敦、都柏林、斯特拉斯堡，亚洲有新加坡，加拿大有多伦多、蒙特利尔。中国用户首选洛杉矶，CN2 直连线路延迟表现最稳。

异议处理一下：便宜是不是有坑？老实说，年付特价续费不涨价——这是 RackNerd 一直的承诺，我手上两台续费都按原价走的。短板也有：标准月付 VPS 不支持一键升级到上一档，得开新机迁移；洛杉矶之外的部分机房 IPv6 还要工单申请。这些是事实，不是黑点也不是吹点。

👉 [对比所有 RackNerd VPS 套餐，选最适合你的方案](https://my.racknerd.com/aff.php?aff=11397&rp=/store/special-promos)

## 分销主机：想卖主机给别人看的这里

如果你是做小工作室的，或者就是要给身边几个朋友挂站顺带收点钱，分销主机比共享主机划算——一次买个大池子，自己切着分。

| 套餐 | 存储 | 流量 | cPanel 账号数 | 价格 | 购买 |

|---|---|---|---|---|---|

| Reseller - 40 GB | 40 GB SSD | 2 TB | 20 | $14.59/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=659&aff=11397) |

| Reseller - 100 GB | 100 GB SSD | 无限 | 40 | $22.59/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=660&aff=11397) |

| Reseller - 200 GB | 200 GB SSD | 无限 | 60 | $36.59/月 | 👉 [选这个套餐](https://my.racknerd.com/cart.php?a=add&pid=661&aff=11397) |

全部送：cPanel & WHM 控制台、白标主机名和命名服务器（客户那边看不出 RackNerd 字样）、Softaculous、LiteSpeed、JetBackup 每日备份、免费迁移、Clientexec 财务系统授权（开账单、收 PayPal / 信用卡、自动化开通都覆盖）、MailBaby 邮件投递。

加 cPanel 账号按 $0.5/月 或 $6/年 单加，超出预设数量时不用换套餐。

机房和共享主机一致：洛杉矶、纽约、德国、法国、新加坡。

## 自己用下来几句实在话

写了这么多结构化内容，到这一节我想稍微松一点，把用过 RackNerd 几年下来几个真实感受说一下，不绕弯子。

性能中规中矩。不是飞快那种，但也没拖过后腿。WordPress 站装上 LiteSpeed Cache 插件、配 Cloudflare CDN，国内访问延迟还能接受。图片多的话务必配 CDN，不然打开会慢。

客服响应可以。半夜发工单，二十几分钟到一小时内有回复，回复的是真人不是机器人，能直接给方案不是模板话。这点比一些大厂的"7×24 实际是 7×24 机器人"强。

稳定性过得去。我手上几台加起来跑了两三年，加起来真正掉线时间不超过几小时，外部监控记录的可用性很高，没掉过几次线。

不退款这件事是真的，下单前想清楚。年付特价便宜的代价就是它不玩那种"30 天无理由退款"的营销，按案例处理。我自己从来没退过，但听到的反馈是支持工单沟通后偶尔有部分退款。

续费不涨价这事也是真的。这是 RackNerd 区别于很多低价主机的核心承诺——很多便宜 VPS 第一年白菜价、第二年续费直接翻三倍，RackNerd 没这套戏法。

## 从下单到上线，几个动作就走完

如果你看完上面已经决定要试，流程很简单：

1. **进对应活动页选套餐**：年付特价走 Special Promos 或节日促销页，月付 VPS 走标准 KVM VPS 页，共享主机走 shared-hosting 页。

2. **选机房位置**：亚洲用户首选洛杉矶，欧洲用户选阿姆斯特丹或伦敦，国内华南可考虑新加坡。

3. **选计费周期**：年付特价默认按年付；月付套餐结算时可勾选年付，比月付划算。

4. **填账号信息 + 选支付方式**：信用卡、PayPal、支付宝、银联、加密货币都行。

5. **付款完成即时开通**：共享主机和 VPS 全部自动开通，不用等人工审核。

6. **开始用**：共享主机用 Softaculous 一键装 WordPress；VPS 用 SolusVM 重装系统，CentOS、Debian、Ubuntu、AlmaLinux、Rocky Linux 模板都现成。

## 不同人怎么选，给个直接建议

懒得自己看了，直接给方案：

1. **新手挂一个 WordPress 博客 / 企业官网**：共享主机 30GB 月付 $5.59 起步，怕折腾、不会命令行的，这是最稳的入口。

2. **会一点 Linux、要跑多个站或自定义环境**：黑五促销的 2.5GB 年付 $18.66，性价比天花板，2 vCore + 45GB SSD 跑两三个站完全够。

3. **预算极紧、就挂一个小站或做监控**：黑五促销的 1GB 年付 $10.60，平均每月不到 $0.9，能跑就行的场景里没对手。

4. **中流量站、要做 CI 测试或跑 Docker**：黑五促销的 4GB 年付 $29.98 或新年促销的 3.5GB 年付 $32.49，前者硬盘大、后者带宽多，看你优先哪个。

5. **小工作室、给客户挂站、要白标**：分销主机 40GB 月付 $14.59，20 个 cPanel 账号够用，送 Clientexec 直接能开账单。

6. **数据多、流量大、要挂一堆子域名**：共享主机 200GB 或分销主机 200GB，看你是不是要分账号管理。

我自己最常推荐的是黑五那套 2.5GB $18.66/年——给朋友推荐过不下十次，反馈没翻车的。

👉 [前往 RackNerd 查看当前所有最新促销方案](https://bit.ly/RacKnerd)

## FAQ：买之前你可能想问的几个问题

**RackNerd 网站托管适合放 WordPress 吗？**

适合，而且针对 WordPress 做过专门优化。共享主机用 LiteSpeed Web Server + LSCache，Softaculous 一键装 WordPress，配 LiteSpeed Cache 插件后页面加载表现明显比 Apache 环境快。VPS 跑 WordPress 就更自由，自己装 Nginx + PHP-FPM + MariaDB 这套，性能上限更高但要自己运维。

**支持支付宝付款吗？**

支持。RackNerd 接受了支付宝、银联、PayPal、信用卡、iDEAL、加密货币（30+ 种，包括 BTC、ETH、LTC 等）。国内买不需要翻墙支付。

**机房选哪个对国内访问最快？**

洛杉矶是首选，CN2 直连线路到国内三网延迟表现最稳。新加坡机房对华南用户延迟更低。纽约机房延迟会高一些但稳定性没问题，欧洲机房对国内访问延迟较高，不建议。

**续费会涨价吗？**

不会。RackNerd 的年付特价套餐续费保持原价，这是它和很多低价 VPS 厂商的核心区别。下单时是 $10.60/年，明年续费还是 $10.60/年。

**买错了能退款吗？**

按官方政策不提供无理由退款。开支持工单说明情况，有按案例部分退款的反馈。年付特价因为已经很便宜，建议下单前用月付套餐或共享主机的小档先试一个月再决定要不要上长期。

**VPS 装系统方便吗？**

方便。SolusVM 控制面板里一键重装，CentOS、Debian、Ubuntu、AlmaLinux、Rocky Linux 这些主流发行版都有模板。换系统是几分钟的事，不用工单。

**支持 IPv6 吗？**

洛杉矶和法国机房默认可申请最多 100 个免费 IPv6 地址，下单后开支持工单要就行。其他机房陆续在加，下单前可以先问客服确认。

**能升级套餐吗？**

共享主机和分销主机支持在客户端面板一键升级。VPS 月付套餐支持升到上一档，年付特价套餐不直接支持一键升级，需要的话开新机迁移。

---

写到最后再说一句：RackNerd 不是"完美主机"，它的标准月付 VPS 价格在行业里不算最低，欧洲机房对国内访问也不算快。但它的年付特价、20 机房覆盖、续费不涨价这三件事，是同价位段里很难同时找到对手的组合。

要不要上车，看你需求。要是你看完还在犹豫选哪个套餐，黑五那套 2.5GB $18.66/年 是我目前最常推荐的——配置够用、价格地板、续费不涨。

👉 [直接去 RackNerd 看当前最新促销价](https://bit.ly/RacKnerd)
