# 搬瓦工补货和库存监控：各套餐当前库存，有货自动提醒脚本

**搬瓦工补货没有固定时间；现在缺货的只有各系列最便宜的 20G 档，40G 以上的常规套餐全部有货。** 2026 年 12 月第 2 周核对购买页：64 款里 51 款有货、11 款缺货、2 款要邀请码（限量版 MINIBOX、BIGGERBOX），缺货的入门档 20G KVM PROMO、20G CN2 GIA-E、20G ECOMMERCE SLA 从 10 月底到现在都没补。想等，用下面的脚本设补货提醒；不想等，[40G CN2 GIA-E](https://www.bwg-cn88.com/9.html?f=gh-stock)（$89.99/季）现在能直接下单。

**目录**：[**在售套餐和价格**](#在售套餐缺货的时候先看这三款) · [当前库存](#搬瓦工库存各套餐现在有没有货) · [什么时候补货](#搬瓦工补货缺货的几款什么时候补) · [怎么判断补货了](#怎么判断补货了看购买页是哪一种) · [库存监控脚本](#搬瓦工库存监控三步设好补货提醒) · [限量版](#搬瓦工限量版现在的状态) · [等还是换](#等补货还是换一款) · [常见问题](#常见问题)

## 在售套餐：缺货的时候先看这三款

> [!TIP]
> **拿不准就选线路优先的 40G CN2 GIA-E：CN2 GIA 线路，晚高峰也稳，多个机房能免费换。** 价格优先选 40G KVM PROMO（年付 $99.99）；配置优先选 80G KVM PROMO（4 GB 内存，月付 $19.99）。

<!-- 推荐套餐三张卡：由 businesses/bwg/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">价格优先</th><th width="400" align="center">⭐ 线路优先 · 推荐</th><th width="400" align="center">配置优先</th></tr>
</thead>
<tbody>
<tr><td align="center">40G KVM PROMO</td><td align="center"><b>40G CN2 GIA-E</b></td><td align="center">80G KVM PROMO</td></tr>
<tr><td align="center">$52.99&nbsp;/&nbsp;半年</td><td align="center"><b>$89.99&nbsp;/&nbsp;季</b></td><td align="center">$19.99&nbsp;/&nbsp;月</td></tr>
<tr><td align="center">2 GB 内存 · 40 GB 硬盘</td><td align="center"><b>2 GB 内存 · 40 GB 硬盘</b></td><td align="center">4 GB 内存 · 80 GB 硬盘</td></tr>
<tr><td align="center">普通线路 · 2 TB/月</td><td align="center"><b>CN2 GIA 线路 · 2000 GB/月</b></td><td align="center">普通线路 · 3 TB/月</td></tr>
<tr><td align="center">年付 $99.99，月均 8.3 美元</td><td align="center"><b>晚高峰也稳，可免费换机房</b></td><td align="center">月付 $19.99，不续即停</td></tr>
<tr><td align="center"><a href="https://www.bwg-cn88.com/24.html?f=gh-stock">查看购买页</a></td><td align="center"><b><a href="https://www.bwg-cn88.com/9.html?f=gh-stock">👉 查看购买页</a></b></td><td align="center"><a href="https://www.bwg-cn88.com/25.html?f=gh-stock">查看购买页</a></td></tr>
</tbody>
</table>

价格和库存以购买页为准。要更大的配置，看[全部在售方案](https://www.bwg-cn88.com/all.html?f=gh-stock)。

## 搬瓦工库存：各套餐现在有没有货

**缺货的都是各系列最便宜的 20G 档，40G 以上的常规套餐全部有货。** 搬瓦工库存只分“能下单”和“不能下单”，购买页不写剩余数量。下面是 2026 年 12 月第 2 周用脚本读购买页的结果：

<table>
<thead>
<tr><th width="463" align="left">系列</th><th width="113" align="center">有货</th><th width="387" align="left">缺货的</th></tr>
</thead>
<tbody>
<tr><td align="left">KVM PROMO</td><td align="center">5&nbsp;款</td><td align="left">20G KVM PROMO</td></tr>
<tr><td align="left">CN2 GIA-E</td><td align="center">8&nbsp;款</td><td align="left">20G CN2 GIA-E</td></tr>
<tr><td align="left">香港、东京、大阪、新加坡 CN2 GIA</td><td align="center">各&nbsp;6&nbsp;款</td><td align="left">没有</td></tr>
<tr><td align="left">ECOMMERCE SLA</td><td align="center">8&nbsp;款</td><td align="left">20G ECOMMERCE SLA</td></tr>
<tr><td align="left">迪拜</td><td align="center">6&nbsp;款</td><td align="left">20G 迪拜</td></tr>
<tr><td align="left">限量版</td><td align="center">0&nbsp;款</td><td align="left">7 款缺货，另有 2 款要邀请码</td></tr>
</tbody>
</table>

每一款的状态在仓库的 [stock.csv](https://github.com/bandwagonhost-stock/bandwagonhost-stock-monitor/blob/main/stock.csv) 里；网页版的库存表（每周核对一次）在[搬瓦工库存监控页](https://www.bwhguide.com/tools/stock-monitor/?f=gh-stock)。

## 搬瓦工补货：缺货的几款什么时候补

**搬瓦工补货时间没有公布过，不要按“每月几号补货”去等。** 三款 20G 从 10 月底缺货，到 12 月第 2 周都没补。我们从 2026 年 8 月开始定期核对购买页（现在是每周一次），记到的变化只有这几次：

<table>
<thead>
<tr><th width="197" align="center">时间</th><th width="821" align="left">变化</th></tr>
</thead>
<tbody>
<tr><td align="center">2026 年 10 月底</td><td align="left">20G KVM PROMO、20G CN2 GIA-E、20G ECOMMERCE SLA 同一周变成缺货</td></tr>
<tr><td align="center">2026 年 11 月中</td><td align="left">20G 迪拜变成缺货</td></tr>
<tr><td align="center">到 12 月第 2 周</td><td align="left">上面四款都没有再出现在可下单的列表里</td></tr>
</tbody>
</table>

每周核对一次可能错过补了又很快卖完的情况，想第一时间知道，用下面的脚本自己盯。

## 怎么判断补货了：看购买页是哪一种

**只有打开购买页能选付款周期和机房，才算补货了。** 群里说“补货了”，以自己打开看到的为准；同一个套餐的购买链接，打开只会是三种页面之一：

<table>
<thead>
<tr><th width="448" align="left">打开看到的</th><th width="151" align="center">说明</th><th width="388" align="left">下一步</th></tr>
</thead>
<tbody>
<tr><td align="left">一句 Out of Stock</td><td align="center">缺货</td><td align="left">过一阵再看，或者换一款</td></tr>
<tr><td align="left">能选付款周期和机房的配置页</td><td align="center">有货</td><td align="left">核对价格和周期，下单</td></tr>
<tr><td align="left">写着 Invite code required</td><td align="center">要邀请码</td><td align="left">没有邀请码买不了</td></tr>
</tbody>
</table>

<img src="images/restock-3-pages.svg" alt="打开搬瓦工套餐的购买页会看到三种页面：写着 Out of Stock 是缺货；能选付款周期和机房是有货；写着 Invite code required 是要邀请码" width="100%">

*图：三种页面各说明什么。只有能选付款周期和机房的那种，才是补货了。*

## 搬瓦工库存监控：三步设好补货提醒

**设好以后每半小时查一次，只在缺货变成有货时提醒，不会重复打扰。** 我们把“定时看购买页、补货了就通知”写成了一个脚本，放在这个组织的仓库里：

**[bandwagonhost-stock-monitor](https://github.com/bandwagonhost-stock/bandwagonhost-stock-monitor)**：只用 Node.js 自带的功能，不装依赖；只读公开的购买页，不用登录。三步设好：

<img src="images/monitor-3-steps.svg" alt="三步设好补货提醒：第一步跑一次记下现在的库存，第二步填上自己的通知命令，第三步交给定时任务每半小时运行一次；之后每次运行只在缺货变成有货时提醒" width="100%">

*图：三步设好以后，脚本只在“缺货变成有货”时提醒一次。*

**第一步：跑一次，记下现在的库存。** `--watch` 后面写想等的套餐编号，44 是 20G KVM PROMO，87 是 20G CN2 GIA-E，164 是 20G ECOMMERCE SLA：

```bash
git clone https://github.com/bandwagonhost-stock/bandwagonhost-stock-monitor.git
cd bandwagonhost-stock-monitor
node stock-check.js --watch 44,87,164
```

下面是 2026 年 12 月第 2 周在 Linux 上实际运行的输出：

```text
编号  套餐                        系列              库存
44    20G KVM PROMO               KVM PROMO         缺货
87    20G CN2 GIA-E               CN2 GIA-E         缺货
164   20G ECOMMERCE SLA           ECOMMERCE SLA     缺货

共 3 款：有货 0，缺货 3，不在公开列表但能加入购物车 0
和上一次比，没有补货。
```

**第二步：填上你自己的通知命令。** 写进环境变量 `NOTIFY_CMD`，提醒的内容在 `STOCK_MESSAGE` 里。最简单的是记到一个文件，也可以换成发到群机器人或推送服务的命令：

```bash
NOTIFY_CMD='echo "$STOCK_MESSAGE" >> ~/bwh-restock.log' node stock-check.js --watch 44,87,164
```

**第三步：交给定时任务。** `crontab -e` 加一行，每半小时查一次：

```bash
*/30 * * * * cd /path/to/bandwagonhost-stock-monitor && NOTIFY_CMD='echo "$STOCK_MESSAGE" >> ~/bwh-restock.log' node stock-check.js --watch 44,87,164 >/dev/null
```

补货时脚本会打印一行“搬瓦工补货：套餐名（购买页地址）”，同时执行你的通知命令。想先确认提醒收得到，仓库的说明里有一个不用等补货就能试的办法。

<details>
<summary>不带 --watch 时查全部 64 款的输出（点开看）</summary>

```text
编号  套餐                        系列              库存
44    20G KVM PROMO               KVM PROMO         缺货
45    40G KVM PROMO               KVM PROMO         有货
46    80G KVM PROMO               KVM PROMO         有货
47    160G KVM PROMO              KVM PROMO         有货
48    320G KVM PROMO              KVM PROMO         有货
49    480G KVM PROMO              KVM PROMO         有货
87    20G CN2 GIA-E               CN2 GIA-E         缺货
88    40G CN2 GIA-E               CN2 GIA-E         有货
89    80G CN2 GIA-E               CN2 GIA-E         有货
90    160G CN2 GIA-E              CN2 GIA-E         有货
91    320G CN2 GIA-E              CN2 GIA-E         有货
92    640G CN2 GIA-E              CN2 GIA-E         有货
93    1280G CN2 GIA-E             CN2 GIA-E         有货
160   1280G CN2 GIA-E HIBW 15T    CN2 GIA-E         有货
161   1280G CN2 GIA-E HIBW 20T    CN2 GIA-E         有货
95    40G 香港 CN2 GIA            香港 CN2 GIA      有货
96    80G 香港 CN2 GIA            香港 CN2 GIA      有货
97    160G 香港 CN2 GIA           香港 CN2 GIA      有货
98    320G 香港 CN2 GIA           香港 CN2 GIA      有货
122   640G 香港 CN2 GIA           香港 CN2 GIA      有货
124   1280G 香港 CN2 GIA          香港 CN2 GIA      有货
108   40G 东京 CN2 GIA            东京 CN2 GIA      有货
109   80G 东京 CN2 GIA            东京 CN2 GIA      有货
110   160G 东京 CN2 GIA           东京 CN2 GIA      有货
111   320G 东京 CN2 GIA           东京 CN2 GIA      有货
123   640G 东京 CN2 GIA           东京 CN2 GIA      有货
125   1280G 东京 CN2 GIA          东京 CN2 GIA      有货
134   40G 大阪 CN2 GIA            大阪 CN2 GIA      有货
135   80G 大阪 CN2 GIA            大阪 CN2 GIA      有货
136   160G 大阪 CN2 GIA           大阪 CN2 GIA      有货
137   320G 大阪 CN2 GIA           大阪 CN2 GIA      有货
138   640G 大阪 CN2 GIA           大阪 CN2 GIA      有货
139   1280G 大阪 CN2 GIA          大阪 CN2 GIA      有货
173   40G 新加坡 CN2 GIA          新加坡 CN2 GIA    有货
174   80G 新加坡 CN2 GIA          新加坡 CN2 GIA    有货
175   160G 新加坡 CN2 GIA         新加坡 CN2 GIA    有货
176   320G 新加坡 CN2 GIA         新加坡 CN2 GIA    有货
177   640G 新加坡 CN2 GIA         新加坡 CN2 GIA    有货
178   1280G 新加坡 CN2 GIA        新加坡 CN2 GIA    有货
164   20G ECOMMERCE SLA           ECOMMERCE SLA     缺货
165   40G ECOMMERCE SLA           ECOMMERCE SLA     有货
166   80G ECOMMERCE SLA           ECOMMERCE SLA     有货
167   160G ECOMMERCE SLA          ECOMMERCE SLA     有货
168   320G ECOMMERCE SLA          ECOMMERCE SLA     有货
169   640G ECOMMERCE SLA          ECOMMERCE SLA     有货
170   1280G ECOMMERCE SLA         ECOMMERCE SLA     有货
171   1280G ECOMMERCE HIBW 15T    ECOMMERCE SLA     有货
172   1280G ECOMMERCE HIBW 20T    ECOMMERCE SLA     有货
114   20G 迪拜                    迪拜              缺货
115   40G 迪拜                    迪拜              有货
116   80G 迪拜                    迪拜              有货
117   160G 迪拜                   迪拜              有货
118   320G 迪拜                   迪拜              有货
119   640G 迪拜                   迪拜              有货
120   1280G 迪拜                  迪拜              有货
94    传家宝 CN2 GIA-E            限量版套餐        缺货
149   The DC6 Plan                限量版套餐        缺货
151   MINIBOX                     限量版套餐        不在公开列表，能加入购物车
152   BIGGERBOX                   限量版套餐        不在公开列表，能加入购物车
153   POWERBOX                    限量版套餐        缺货
154   SAKURABOX                   限量版套餐        缺货
156   BIGGERBOX-PRO               限量版套餐        缺货
157   MEGABOX-PRO                 限量版套餐        缺货
163   Tokyo Plan v2               限量版套餐        缺货

共 64 款：有货 51，缺货 11，不在公开列表但能加入购物车 2
第一次运行，已记下现在的库存；下次运行开始比较。
```

</details>

## 搬瓦工限量版：现在的状态

**9 款搬瓦工限量版现在都不能直接买：7 款缺货，MINIBOX 和 BIGGERBOX 要邀请码。** 限量版是以前短期开放过的特价套餐，不在公开的套餐列表里。下面是 12 月第 2 周逐个打开购买页的结果：

<table>
<thead>
<tr><th width="655" align="left">限量版</th><th width="359" align="left">状态</th></tr>
</thead>
<tbody>
<tr><td align="left">传家宝 CN2 GIA-E、The DC6 Plan、Tokyo Plan v2</td><td align="left">缺货</td></tr>
<tr><td align="left">POWERBOX、SAKURABOX、BIGGERBOX-PRO、MEGABOX-PRO</td><td align="left">缺货</td></tr>
<tr><td align="left">MINIBOX（$29/年）、BIGGERBOX（$37/年）</td><td align="left">能加入购物车，结账要邀请码</td></tr>
</tbody>
</table>

- **邀请码**：购买页写着 Invite code required，没有公开的申请入口。怎么拿邀请码，购买页没有说。
- **THE PLAN**：公开的套餐列表里已经没有这一款，现在买不到。
- 想等限量版补货，把它的编号加进脚本的 `--watch`：传家宝是 94，The DC6 Plan 是 149，Tokyo Plan v2 是 163。

## 等补货还是换一款

**要马上用就别等：40G 档全部有货，内存和硬盘都是 20G 档的两倍。** 按情况选：

- **价格优先**：40G KVM PROMO，年付 $99.99（半年付 $52.99），月均约 8.3 美元。
- **线路优先**：等 20G CN2 GIA-E 不如直接买 40G CN2 GIA-E，同一条线路，$89.99/季。
- **就要 20G、不赶时间**：设好上面的脚本等提醒；补货的量和时间都没有公布，给自己定一个等到什么时候为止。

三款的配置和购买入口在[在售套餐](#在售套餐缺货的时候先看这三款)。拿不准选哪款，用[套餐选择器](https://www.bwhguide.com/tools/vps-selector/?f=gh-stock)按用途和预算筛一遍。

## 常见问题

### 搬瓦工补货了吗？

**20G 档还没补，40G 以上的常规套餐都有货。** 到 2026 年 12 月第 2 周，20G KVM PROMO、20G CN2 GIA-E、20G ECOMMERCE SLA 和 20G 迪拜都还缺货。

### 搬瓦工一般什么时候补货？

**没有固定时间。** 搬瓦工没有公布过补货时间表；我们从 2026 年 8 月起定期核对购买页，三款 20G 在 10 月底缺货以后没有再看到补货。

### 库存监控脚本多久查一次合适？

**半小时一次就够。** 补货时间没有规律，查得更密只是多发请求。

### 脚本提醒补货了，点过去还是缺货？

**这一批已经卖完了。** 以打开购买页看到的为准；脚本下一次运行会重新记成缺货，再补货时还会提醒。

### 搬瓦工限量版还能买到吗？

**现在都不能直接买。** 9 款里 7 款缺货，MINIBOX 和 BIGGERBOX 要邀请码；能直接买的里面最便宜的是 40G KVM PROMO，$99.99/年。

回到[在售套餐和价格](#在售套餐缺货的时候先看这三款)。
