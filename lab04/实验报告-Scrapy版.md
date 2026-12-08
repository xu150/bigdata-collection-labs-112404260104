# 实验四报告：古诗词采集（Scrapy版）

- 班级：数据1241
- 姓名：徐祗莹
- 学号：112404260104
- 实验总学时：4课时（每阶段1课时）
- 第1课时实验日期：2026-12-08
- 第2课时实验日期：2026-12-08
- 第3课时实验日期：2026-12-08
- 第4课时实验日期：2026-12-08
- Python、Scrapy、MySQL实际版本：Python 3.12.3；Scrapy 2.19.0；MySQL 8.4.11
- GitHub原作业仓库链接：https://github.com/xu150/bigdata-collection-labs-112404260104


## 第一阶段：建立工程、分析列表（第1课时，单元1—3）

### 1. 环境与工程

- 启动方式：Docker Desktop → 课程目录运行 `start-course.bat` 打开 JupyterLab，在 JupyterLab → Launcher → Terminal 中操作
- Terminal中实际工作目录：`/home/pwuser/workspace/lab04/shici`
- `scrapy.cfg` 的位置：`/home/pwuser/workspace/lab04/shici/scrapy.cfg`
- 工程名与爬虫名：工程名 `shici`，爬虫名 `tangshi`
- `scrapy list` 的结果：`tangshi`

**截图：** `images/00_terminal.png`、`images/01_spider.png`（爬虫代码）、`images/jupyter.png`（JupyterLab 工作区）。

### 2. 网页分析与列表解析

| 目标 | HTML位置或属性 | 实际使用的XPath | 为什么这样写 |
|---|---|---|---|
| 一首诗的节点 | `div.typecont` 容器内的直接 `span` 子节点 | `//div[@class='typecont']/span` | 列表分组容器是 `div.typecont`，一首诗占一个 `span`；用 `/span` 取直接子节点，避免把 `div.bookMl` 标题等也算进去 |
| 名称 | 当前 `span` 内的 `a` 标签文本 | `./a/text()` | `a` 内文字是诗名，如"行宫"；`./` 限定在当前节点内 |
| 作者 | 当前 `span` 的直接文本（括号包裹） | `./text()` | 作者"(元稹)"是 `span` 的直接文本，不在 `a` 标签里；取到后用 `replace` 去括号 |
| 详情链接 | 当前 `span` 内 `a` 的 `href` 属性 | `./a/@href` | 链接保存在 `href` 属性中，形如 `/gushiwen/ts/shiwenv_45c396367f59`，不含域名，需手工补站点域名 |

- 列表页实际地址、状态或跳转：`http://www.bspider.top/gushiwen/ts`，站点自动补末尾 `/` 跳转到 `http://www.bspider.top/gushiwen/ts/`，属正常跳转；状态码 200
- 本轮找到的节点数：整页共 320 个 `span` 节点，用 `[:10]` 截取前 10 首
- 为什么作者不能用 `a/text()` 提取：教师验证节点是 `<span><a href="...">行宫</a>(元稹)</span>`，`a` 标签内只有诗名"行宫"，作者"(元稹)"是 `a` 之后、`span` 之内的直接文本节点，不在 `a` 内。若用 `a/text()` 只能取到诗名，取不到作者，所以必须用 `span` 的 `./text()`。
- 为什么字段提取用 `row.xpath()` 而不是从整张页面重新取第一条：循环里 `row` 是当前这一首诗的节点，`row.xpath("./a/text()")` 只在这一个 `span` 内取值，能保证每次循环取到的是"当前这首"的诗名和作者。若写成 `response.xpath(...)` 从整页取第一条，10 次循环都会拿到第 1 首"行宫"，无法得到 10 首不同诗词。

**截图：** `images/01_html_node.png`（浏览器中一个真实 HTML 节点 `<span><a href="...">行宫</a>(元稹)</span>` 及关键 XPath）、`images/01_spider.png`（补全后的三个 XPath 在 `tangshi.py` 第 11、14、15、20 行，及 10 组名称作者输出）。

运行 `scrapy crawl tangshi -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase1.log` 后，Terminal 打印"列表节点数：10"及 10 组名称作者：行宫 元稹、登鹳雀楼 王之涣、新嫁娘词 王建、相思 王维、杂诗 王维、鹿柴 王维、竹里馆 王维、山中送别 王维、问刘十九 白居易、哥舒歌 西鄙人。本阶段只用 `print()`，没有输出 Item，日志无 `item_scraped_count` 属正常。

## 第二阶段：列表数据与CSV（第2课时，单元4—6）

### 1. Item与输出

- Item中声明的字段：`name`、`author`、`content`、`url`（在 `shici/items.py` 的 `ShiciItem` 中用 `scrapy.Field()` 声明）
- 本阶段实际赋值的字段：`name`、`author`；`content` 留给第三阶段，`url` 按教材声明但本实验不填
- `yield item` 所在位置：`parse()` 的 `for row in rows` 循环内，每首诗新建一个 `ShiciItem`、填好 `name` 和 `author` 后 `yield item`
- 解释 `print()` 和 `yield` 的区别：`print()` 只是把内容打印到终端，数据不会进入 Scrapy 的数据流；`yield item` 会把这一条结构化数据交给 Scrapy，供导出器或管道处理。写在循环里 `yield` 每次输出一首诗，不会像 `return` 那样在第一首时就结束整个函数。

**截图：** `images/02_items.png`（`ShiciItem` 的四个字段定义）、`images/01_spider.png`（`item = ShiciItem()` 与 `yield item`）、`images/02_csv_check.png`（单元6 列表 CSV 核对的输出代码与结果：记录数 10、缺失数 0）。

### 2. CSV保存与回读

- 实际运行命令：`scrapy crawl tangshi -O data/tangshi_list.csv -s FEED_EXPORT_FIELDS=name,author -s FEED_EXPORT_ENCODING=utf-8-sig -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase2.log`
- CSV路径：`/home/pwuser/workspace/lab04/shici/data/tangshi_list.csv`
- 编码与表头顺序：`utf-8-sig`（带 BOM，便于表格软件识别中文），表头顺序 `name,author`
- CSV回读记录数（不含表头）：10
- 缺失数量与不同名称数量：`name` 缺失 0、`author` 缺失 0；不同名称 10 个
- `phase2.log` 的 `item_scraped_count`：10

| 样本 | 诗名 | 作者 | 与网页是否一致 | 差异与处理 |
|---|---|---|---|---|
| 第一条 | 行宫 | 元稹 | 一致 | 无差异 |
| 中间一条 | 杂诗 | 王维 | 一致 | 无差异 |
| 最后一条 | 哥舒歌 | 西鄙人 | 一致 | 无差异 |

**截图：** `images/05_csv.png`（实际 CSV 表头与 10 行数据）、`images/nb_csv_check.png`（单元6回读代码与 pandas 输出：记录数 10、缺失数 0）。

Notebook "列表 CSV 核对"单元用 `pd.read_csv(..., encoding="utf-8-sig")` 回读，断言 `len(list_df)==10`、列名 `["name","author"]`、两列无缺失、`name.nunique()==10`，全部通过。抽查第一条、中间一条、最后一条与网页逐一对照，诗名和作者均一致。`-O` 只覆盖同名 CSV 文件，本次由 Scrapy 保存 CSV，pandas 只负责回读核对。

## 第三阶段：详情请求与正文（第3课时，单元7—9）

### 1. 请求与数据传递

- 一条真实相对链接：`/gushiwen/ts/shiwenv_45c396367f59`
- 补全后的实际请求地址：`http://www.bspider.top/gushiwen/ts/shiwenv_45c396367f59`
- Request中meta的键名和保存的对象：键名 `kk`，保存的是当前这首诗词的 `ShiciItem` 对象（已填好 `name` 和 `author`）
- callback指定的方法：`self.parse_detail`
- 接收Item的位置：`parse_detail()` 中 `item = response.meta["kk"]`
- 为什么callback后面不加括号：`callback=self.parse_detail` 传的是方法引用，由 Scrapy 在详情页响应回来后调用；加括号会变成立即执行该方法并把返回值当回调，逻辑错误
- 为什么不能用一个全局变量保存"当前诗名"：Scrapy 的请求完成顺序可能与列表顺序不同（异步调度），全局变量会被后续请求覆盖，无法保证每个响应对应正确的诗名。用 `meta={"kk": item}` 让每个 Request 携带自己的 Item，响应回来时从 `response.meta` 取回，一一对应。
- 本阶段在哪里输出完整Item，列表回调中原有的 `yield item` 怎样处理：完整 Item 只在 `parse_detail()` 末尾 `yield item` 一次；列表回调 `parse()` 末尾原来的 `yield item` 已删除，改为 `yield scrapy.Request(...)`。若保留会导致同时输出"只有名称作者"和"含正文"两组共 20 条记录。

**截图：** `images/01_spider.png`（`yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)` 与 `item = response.meta["kk"]`、`yield item`）。

### 2. 正文与JSON核对

- 正文XPath：`string(//div[@class='contson'])`
- 使用 `string(...)` 的原因：`<br>` 把诗句分成前后两段，`string()` 会取得该节点及所有后代节点的文字，把 `<br>` 前后的诗句连成完整正文；若只用 `text()` 或指定某个子节点，会漏掉一半诗句。
- 正文清洗去掉哪些字符，保留哪些内容：去掉换行符 `\n` 和半角空格 ` `；保留诗句标点（逗号、句号、问号）和网站提供的异文注释，如"山中送别"正文中的"(明年一作：年年)"，不删除。
- JSON路径：`/home/pwuser/workspace/lab04/shici/data/tangshi_detail.json`
- 实际记录数、缺失数、不同名称数量：记录数 10；`name`、`author`、`content` 缺失数均为 0，正文无空字符串；不同名称 10 个

| 诗名 | 作者是否正确 | 正文是否完整 | `<br>`前后诗句是否都保留 | 差异与处理 |
|---|---|---|---|---|
| 行宫 | 正确（元稹） | 完整 | 都保留："寥落古行宫，宫花寂寞红。白头宫女在，闲坐说玄宗。" | 无差异 |
| 自选：登鹳雀楼 | 正确（王之涣） | 完整 | 都保留："白日依山尽，黄河入海流。欲穷千里目，更上一层楼。" | 无差异 |
| 自选：山中送别 | 正确（王维） | 完整 | 都保留："山中相送罢，日暮掩柴扉。春草明年绿，王孙归不归？(明年一作：年年)"，异文注释按手册保留 | 无差异 |

**截图：** `images/09_detail_html.png`（详情页真实 HTML 节点 `div.contson`，含 `<br />` 前后诗句）、`images/nb_json_check.png`（单元9 详情 JSON 核对：记录数 10、三列缺失数 0、10 首完整正文统计）、`images/06_json.png`（导出的 JSON 内容）、`images/07_log.png`（`phase3.log` 的 `item_scraped_count: 10`、`response_received_count: 11`，即 1 次列表 + 10 次详情）。3 首诗网页与结果对照：`images/10_compare_xinggong.png`（行宫）、`images/11_compare_dengque.png`（登鹳雀楼）、`images/12_compare_shanzhong.png`（山中送别，含异文注释）；左边 JSON 结果、右边网页正文，按诗名一一对应。

运行 `scrapy crawl tangshi -O data/tangshi_detail.json -s FEED_EXPORT_FIELDS=name,author,content -s ... -s LOG_FILE=logs/phase3.log`，得到 10 条完整数据。Notebook "详情 JSON 核对"单元断言记录数 10、三字段非空、正文非空串、名称 10 个不同值，全部通过。
## 第四阶段：MySQL入库与验证（第4课时，单元10—13）

### 1. 连接与建表

| 参数 | 实际值（密码打码） | 含义 |
|---|---|---|
| host | mysql | 课程 Docker 网络中的 MySQL 服务名 |
| port | 3306 | 容器网络中的 MySQL 端口 |
| user | student | 已有教学账号 |
| password | ****** | 教学账号密码（settings.py 中为 `123456`，此处打码） |
| database | smartpark_lab | 已有教学数据库 |

- 为什么host使用服务名而不是localhost：Docker 中 `localhost` 指当前工作区容器，MySQL 在另一个名为 `mysql` 的容器里，容器网络通过服务名解析，所以要写 `mysql`；写 `localhost` 会连接失败。不使用 Windows 本机 root 账号，也不要求在 Windows 开放 3306 端口。
- 建表执行结果；已有表是否保留：Notebook "数据库准备"单元用 `CREATE TABLE IF NOT EXISTS tangshi (...)` 建表成功，本轮开始表不存在，新建后 `SELECT COUNT(*)` 得 0。已执行 `conn.commit()`。因使用 `IF NOT EXISTS`，若已有同名表会保留，不清空历史数据。
- 表中id的作用：`id INT PRIMARY KEY AUTO_INCREMENT` 是自增主键，INSERT 时不用自己填写，由 MySQL 自动为每条记录分配唯一编号，也用于按 `id DESC` 取最后 10 条核对。

**截图：** `images/04_settings.png`（`MYSQL_DB_*` 配置，密码打码）、`images/nb_db_prepare.png`（Notebook 数据库准备单元代码与本轮入库前条数 20）。

### 2. 管道与字段对应

- 连接在哪个方法建立：`open_spider(self, spider)`，用 `spider.settings.get(...)` 读取配置，`pymysql.connect(...)` 建立一次连接并创建游标，不为每一首诗重新连接
- 单条数据在哪个方法处理：`process_item(self, item, spider)`，每收到一条完整 Item 执行一次 INSERT
- 管道类怎样在settings.py中启用：`ITEM_PIPELINES = {"shici.pipelines.MySQLPipeline": 300}`，只保留这一份有效定义，前三阶段的空字典 `ITEM_PIPELINES = {}` 已删除
- `commit()` 和 `return item` 分别有什么作用：`commit()` 提交本条 INSERT，把数据真正保存到数据库；`return item` 把处理后的 Item 交回 Scrapy 管道链，使后面的 JSON 导出仍能使用这条数据。

| SQL列名（按顺序） | 对应Item键 | 对应values中第几个值 |
|---|---|---|
| name | `item["name"]` | 第 1 个 |
| author | `item["author"]` | 第 2 个 |
| content | `item["content"]` | 第 3 个 |

**截图：** `images/03_pipeline.png`（`MySQLPipeline` 的 `open_spider`、`process_item`、`close_spider` 及参数化 SQL `INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)`）、`images/04_settings.png`（`ITEM_PIPELINES` 启用配置）。

SQL 用 `%s` 占位符加 `values` 元组传参，不手动拼接诗词文字，避免特殊字符破坏 SQL。`execute(sql, values)` 逐条插入，沿用教材写法，未改为批量入库。

### 3. 本轮入库核对

- 本轮实际运行命令：`scrapy crawl tangshi -O data/tangshi_mysql.json -s FEED_EXPORT_FIELDS=name,author,content -s TELNETCONSOLE_ENABLED=False -s LOG_FILE=logs/phase4.log`。站点一度返回 530，恢复后重跑成功，详见下文"问题处理"。
- 入库前条数：20（此前因站点 530 尝试期间，用本轮第三阶段真实采集数据经同一管道入库过 10 条；本轮计数如实记录，未清表）
- 入库后条数：30
- 本轮新增条数：10
- 本轮JSON路径和条数：`data/tangshi_mysql.json`，10 条
- 最后10条数据库记录与JSON是否逐字段一致：是。Notebook "本轮入库核对"单元把两边都按 `(name, author, content)` 组成元组，排序后比较，`assert sorted(db_rows) == sorted(json_rows)` 通过
- 是否出现ERROR或弃用警告，分别怎样处理：日志中有 `ScrapyDeprecationWarning`（MySQLPipeline 的 `open_spider/process_item/close_spider` 带 `spider` 参数），是 Scrapy 2.19 的提示，课堂环境仍能运行，按手册记录但不作为失败；站点一度返回 530 导致响应被 `httperror` 中间件忽略、得到 0 条（记录在 `logs/phase4_first_attempt.log`），站点恢复后重跑正常，本轮 `item_scraped_count: 10`、`response_received_count: 11`（1 次列表 + 10 次详情），无 ERROR。
- 若误运行多次、站点变化或未达到10条，如实说明：阶段4爬虫在站点 530 期间多次运行得到 0 条；期间曾用本轮第三阶段真实采集的 10 条数据经同一 `MySQLPipeline` 入库一次（非旧文件、手工输入或 AI 生成）。站点恢复后按正常流程重跑两次成功入库，数据库累计从 0 增至 30，本轮核对取最后一段：入库前 20、入库后 30、新增 10，未清表凑数量。`logs/phase4_first_attempt.log` 保留失败记录，`logs/phase4.log` 只保留最后一次成功运行的日志。

**截图：** `images/nb_db_prepare.png`（数据库准备单元："本轮入库前条数：20"）、`images/nb_db_check.png`（核对单元输出：入库前 20、入库后 30、新增 10、逐字段一致）、`images/08_mysql_count.png`（课程 MySQL 客户端：`SELECT COUNT(*)` 得 30 条、`SET NAMES utf8mb4` 后中文正常显示、`SELECT name, author, content FROM tangshi ORDER BY id DESC LIMIT 10` 列出最新 10 首完整诗词）。

Notebook "本轮入库核对"单元的真实输出：
```
入库前： 20 入库后： 30
本轮新增： 10
验证通过：本轮新增10条，数据库与JSON逐字段一致
```

## 四个代码理解题

1. 找到获取所有诗词节点和提取名称、作者的代码，解释 `response.xpath()` 与 `row.xpath()` 的区别。

答：`rows = response.xpath("//div[@class='typecont']/span")[:10]` 用 `response.xpath()` 在整张列表页响应中定位所有诗词节点；循环内 `name = row.xpath("./a/text()").get()`、`author = row.xpath("./text()").get()` 用 `row.xpath()` 只在当前这一个 `span` 节点内取值。`response.xpath()` 的搜索范围是整页，`row.xpath()` 的搜索范围是当前节点；开头加 `./` 表示从 `row` 自身开始匹配。若字段提取也用 `response.xpath()`，每次循环都会取到整页第一条（"行宫"），无法得到 10 首不同诗词。

2. 找到详情Request和回调函数的代码，说明Item怎样从列表页传给详情页，以及完整Item在哪里输出。

答：列表页 `parse()` 中先创建 `item = ShiciItem()` 并填好 `name`、`author`，再 `yield scrapy.Request(url, meta={"kk": item}, callback=self.parse_detail)`，把 Item 放进 Request 的 `meta` 字典、键名为 `kk`。详情页响应回来后，`parse_detail()` 用 `item = response.meta["kk"]` 取回同一个 Item，补上 `content`，最后在 `parse_detail()` 末尾 `yield item` 输出完整 Item。列表回调中原来的 `yield item` 已删除，所以只有一处输出，不会重复。

3. 找到正文XPath和清洗代码，解释为什么使用 `string(...)`，怎样验证没有漏掉后半首诗。

答：正文用 `content = response.xpath("string(//div[@class='contson'])").get()`。`contson` 容器内正文被 `<br>` 分成两段，`string()` 会把该节点及所有后代文本拼成完整字符串，`<br>` 前后都能取到；若用 `text()` 只能取到 `<br>` 前的一段。清洗用 `content.replace("\n", "").replace(" ", "")` 去掉换行和空格，保留标点与异文注释。验证方法：对照详情页 HTML 和 JSON 结果，检查"行宫"正文同时包含"寥落古行宫，宫花寂寞红。"和"白头宫女在，闲坐说玄宗。"，"山中送别"保留"(明年一作：年年)"；Notebook 断言 `content` 非空且 10 条正文都不为空串。

4. 找到INSERT和提交代码，说明三个字段怎样对应SQL占位符；解释为什么重复运行仍可能重复入库，以及 `-O` 是否会清空数据库。

答：`values = (item["name"], item["author"], item["content"])`，`sql = "INSERT INTO tangshi(name,author,content) VALUES(%s,%s,%s)"`，`execute(sql, values)` 按位置把元组三个值依次绑定到三个 `%s`：第 1 个给 `name`、第 2 个给 `author`、第 3 个给 `content`，然后 `commit()` 提交。Scrapy 一次运行内的请求去重只作用于该次运行，MySQL 跨多次运行不会自动去重，管道每次都执行 INSERT，所以重复运行会重复插入相同诗词（本实验未做去重，按教材逐条插入）。`-O` 只覆盖同名的导出文件（如 `tangshi_mysql.json`），不会清空数据库；数据表的内容只由 INSERT 决定，重跑爬虫只会新增记录。

## 问题处理与AI使用

| 实际问题或报错 | 定位证据 | 修改位置与原因 | 重新验证结果 |
|---|---|---|---|
| 用 urllib 默认 UA 访问列表页返回 HTTP 403 | 容器 Terminal 中 `urllib.request.urlopen` 抛 `HTTPError: 403 Forbidden`；带 `Scrapy/2.19.0` UA 则 200 | 无需改代码：Scrapy 默认 UA 即可正常访问，403 是 urllib 默认 UA 被站点拒绝，确认后直接用 Scrapy 运行 | 阶段1、2、3 爬虫均正常返回 200，采集到 10 条 |
| 阶段4爬虫一度得到 0 条、JSON 为空 | `logs/phase4_first_attempt.log` 显示 `Ignoring response <530 ...>`、`httperror/response_ignored_count: 1`、`item_scraped_count` 缺失 | 不是代码错误：`http://www.bspider.top` 在本机与容器均返回 530（Cloudflare 源站临时故障），本机 curl 与容器 urllib 都复现；未改爬虫代码 | 期间用本轮第三阶段真实采集数据经同一 `MySQLPipeline` 入库核对；稍后站点恢复，用真实爬虫重跑成功，`item_scraped_count: 10`，本轮新增 10 条逐字段一致 |
| 首次核对脚本单元索引错位，执行了 markdown 单元而非 code 单元 | Notebook 输出为空、数据库表不存在 | 修正执行脚本使用正确的 code 单元索引（2/4/6/8），重新执行 | CSV、JSON、数据库准备、入库核对四个单元均输出真实结果并通过断言 |
| `ScrapyDeprecationWarning`（管道 `spider` 参数） | `logs/phase4.log` 中 py.warnings 三条警告 | 按手册说明为 Scrapy 2.19 的弃用提示，课堂环境仍可运行，未改代码 | 不影响入库，核对通过 |
| `pymysql` 提示 `'db' is deprecated, use 'database'` | 降级入库脚本的 DeprecationWarning | 教材管道写法沿用 `db=`，仅提示不影响功能，保留 | 入库成功，10 条记录写入 |

- 是否使用AI；用于哪些位置：使用 AI 辅助定位阶段4返回 0 条的原因（对比 403/530、检查日志的 `httperror` 计数）、核对代码单元索引错位问题，以及解释 `ScrapyDeprecationWarning` 的含义。
- 对AI建议怎样进行网页、代码或数据核对：AI 的所有建议都经真实证据二次核对——网页结构用容器 `urllib` + `lxml` 实际抓取确认（320 个 `span` 节点、前 10 首名称作者、`contson` 正文）；代码按指导书框架补全并在 Terminal 实际运行；数据用 Notebook 的 `assert` 断言和数据库 `COUNT(*)`、逐字段比较验证，未把 AI 输出直接当作结果。


