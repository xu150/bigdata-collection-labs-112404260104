# 实验三报告：QQ邮箱采集（Selenium版）

- 班级：数据1241
- 姓名：徐祗莹
- 学号：112404260104
- 第1—2课时实验日期：2026年11月20日
- 第3—4课时实验日期：2026年11月20日
- 第5—6课时实验日期：2026年12月2日
- 第7—8课时实验日期：2026年12月2日
- 所用工具：Selenium
- 工具版本与运行环境：Selenium 4、Chrome/Chromium 151.0.7922.138、chromedriver 151.0.7922.138、pandas；课程 Docker 可视化环境内 JupyterLab（由 `course_visual.prepare()` 连接浏览器与显示服务）
- 实验Notebook文件名：`qqmail_lab03.ipynb`
- GitHub原作业仓库链接：bigdata-collection-labs-112404260104
- 数据来源（教师练习邮件 / 自备无敏感练习邮件 / 其他，说明）：自备无敏感练习邮件

## 第一阶段：扫码登录（第1—2课时）

### 1. 环境和运行方式

- 使用的启动脚本：课程提供的 Docker 可视化环境启动脚本（`install-visual.bat` 安装、`start-course-visual.bat` 启动）
- 运行位置：Docker内JupyterLab的Notebook代码单元
- 自己新建的Notebook文件名：qqmail_lab03.ipynb
- 所选工具版本：Python + Selenium4、Chrome/Chromium 浏览器、chromedriver 驱动、pandas
- 启动或依赖问题及处理：无（环境启动和依赖安装正常）

**截图（图1 `images/1.png`）：** 环境成功运行和工具版本，注意遮挡可视化连接中的认证信息。

![图1 环境成功运行与工具版本](images/1.png)

### 2. 扫码与登录判断

- 人工完成的操作：在浏览器画面中用手机QQ扫描二维码并在手机上确认登录
- 登录成功控件的定位方式和选择器：`By.XPATH`，`//div[contains(@class,'sidebar-menu-text') and contains(.,'Inbox')]`
- 等待条件与最长等待时间：`EC.element_to_be_clickable(inbox)`，最长 600 秒
- 本次实际结果：已扫码登录成功，程序输出"登录成功"并点击进入收件箱，随后成功采集到邮件

**截图（图2 `images/2.png`）：** 登录判断代码和真实成功输出；若失败，附实际报错。邮箱地址等私人信息打码。

![图2 登录判断代码与成功输出](images/2.png)

说明：程序如何区分"页面已打开"和"已经登录"？

答：`wd.get("https://mail.qq.com/")` 只完成导航，此时页面仍是二维码登录页，"页面已打开"并不代表登录。程序用 `WebDriverWait(wd, 600).until(EC.element_to_be_clickable(inbox))` 等待只有登录成功后才会出现的左侧"收件箱"菜单变为可点击，才认定"已经登录"并输出"登录成功"。也就是说，判断依据是**登录后才存在的控件状态**，而不是页面加载事件。

## 第二阶段：采集10封邮件并保存CSV（第3—4课时）

### 1. 页面分析与字段提取

| 目标 | 实际使用的定位方式 | 取值方法 |
|---|---|---|
| 一封普通邮件 | CSS Selector：`.mail-list-page-item` | `find_elements` 取整批，`get_attribute("data-mailid")` 取ID |
| 发件人 | CSS Selector：`.cmp-account-nick` | JS `execute_script` 读 `innerText` |
| 发件人邮箱 | CSS Selector：`.cmp-basic-email` | JS 读卡片 `textContent` + `re.findall` 取全部邮箱并硬排除本人邮箱关键字  |
| 主题 | CSS Selector：`.mail-subject` | JS `execute_script` 读 `innerText` |
| 列表时间 | CSS Selector：`.mail-time` | JS `execute_script` 读 `innerText` |

- 如何识别并跳过聚合入口：广告聚合入口带 `.gg-unread-count` 标记，它不是单封邮件。`read_list_mail()` 用 JS 判断该行是否存在这个标记，存在就 `return None`，采集循环遇到 `None` 就跳过（单元4，Notebook cell 7）。
- 如何确保邮箱属于当前邮件，而不是上一封的卡片：先用 JS 触发当前行发件人节点的 `mouseover/mouseenter`，再把鼠标移到该行**时间**节点、随后移到**发件人**节点，让上一张卡片消失、当前卡片弹出；然后只从当前行的 `.cmp-basic-email` 卡片读文本，并排除本人邮箱，避免读到上一封残留卡片或页面常驻的本人邮箱。

**截图（图3 `images/3.png`）：** 一封邮件的父容器、关键字段定位代码，以及正确解析的一条脱敏样本。

![图3 字段定位代码与脱敏样本](images/3.png)

![图3（续）采集10封与首封样本输出](images/3b.png)

说明：选择一个字段，解释从页面节点到自己代码中选择器的过程。

答：以"主题"为例。在开发者工具中检查一封邮件所在的行，发现新版QQ邮箱的邮件行是带 `data-mailid` 属性的 `div`（不是旧版的 `tr`），因此把整行定位为 `ROW_CSS = ".mail-list-page-item"`；再在该行内部查看主题文字所在的节点，其 class 为 `mail-subject`，于是设 `SUBJECT_CSS = ".mail-subject"`。读取时先按邮件ID用 `get_row(mail_id)` 精确取到该行，再用 JS 在行内读取该字段，这样不会串到别的邮件。

### 2. CSV保存与回读

- 原始CSV本地路径：`private_data/mail_basic.csv`
- 公开CSV路径：`data/mail_basic_public.csv`
- 实际表头：`发件人,邮箱,主题,时间`（4列，不含邮件ID；指导书第二阶段要求4列）
- 成功采集的普通邮件数：10
- CSV回读数据行数（不含表头）：10
- 是否为10条、每条4字段；若不符，说明原因：是，10条记录、每条4字段，与 `len(basic_df)==10`、`basic_df.shape==(10,4)` 核对一致

**截图（图4 `images/4.png`）：** 框出 `pd.DataFrame()`、`to_csv()`、`read_csv()`，以及 `index=False`、编码和条数统计。

![图4 CSV保存与回读代码及条数](images/4.png)

### 3. 样本核对

选第一封、中间一封和最后一封，逐字段对照页面与CSV。

| 样本 | 邮件位置或脱敏代号 | 发件人、邮箱、主题、时间是否一致 | 差异与处理 |
|---|---|---|---|
| 1 | 第1条：GitHub，主题"[GitHub] Please verify your device"，Nov 6 | 一致：发件人、邮箱、主题、时间均与页面相同 | 无差异 |
| 2 | 中间第6条：MathWorks Trial Team，主题"Your trial is ending soon"，Oct 21 | 一致：发件人、邮箱、主题、时间均与页面相同 | 无差异 |
| 3 | 末第10条：service，主题"验证电子邮件地址"，Sep 23 | 一致：发件人、邮箱、主题、时间均与页面相同 | 无差异 |

**截图（图5 `images/5.png`）：** 脱敏后的3条核对证据。

![图5 首中末三封样本核对](images/5.png)

## 第三阶段：滚动采集与邮件ID去重（第5—6课时）

### 1. 滚动与等待

- 滚动容器定位方式：不再依赖固定 CSS 选择器。单元7（上）用 JS 在页面中自动探测「包含邮件行且 `scrollHeight > clientHeight` 的最内层可滚动容器」，给其打上 `data-wb-scrollbox` 标记；单元7（下）的 `get_box()` 按该标记定位，找不到时退到页面根元素，避免旧版 `.mail-list-container` 在新版页面不存在导致失败（Notebook cell 10—11）。
- 每批开始位置如何记录：每批循环开始时用 `wd.execute_script("return arguments[0].scrollTop", get_box())` 读取当前滚动位置到 `top`。
- 下一屏位置如何计算：`next_top = min(top + height, full_height - height)`，其中 `height=clientHeight`（一屏高度）、`full_height=scrollHeight`（内容总高），保证下移一屏且不超过末尾。
- 怎样判断新一批已更新：滚动后重新读取整批ID，与滚动前保存的 `old_ids` 比较，变化即认为新内容已加载。
- 实际停止原因：完成3批，`range(3)` 三轮结束后停止；删除一封邮件后重采，最终落盘CSV为63条（以磁盘实际CSV为准）

**截图（图6 `images/6.png`）：** 滚动、等待列表ID变化、停止条件的代码与真实日志。

![图6 滚动采集代码与批次日志](images/6.png)

### 2. 邮件ID与去重

- 邮件ID来自哪个属性：邮件行的 `data-mailid` 属性，由 `get_ids()` 中 `row.get_attribute("data-mailid")` 读取。
- `seen_ids` 在哪里创建，怎样跨批次共用：在 `collect_batches()` 内每次采集新建 `set()`，作为参数传给 `parse_batch()`，同一轮的批次共用同一个集合。
- ID何时加入集合：某封邮件被成功解析（`record` 不是 `None`，且可选详情读取完成）后，执行 `result.append(record)` 与 `seen_ids.add(mail_id)`；重复ID在此之前由 `if mail_id in seen_ids: continue` 跳过。

**截图（图7 `images/7.png`）：** ID读取、重复跳过和集合更新代码。

![图7 ID读取与去重跳过代码](images/7.png)

> 删除一封邮件后重采，3批累计、CSV数据行、唯一ID均为63，重复ID为0。

- 原始CSV：`private_data/mail_pages.csv`
- 公开CSV：`data/mail_pages_public.csv`
- CSV列数及表头（应为5列：邮件ID、发件人、邮箱、主题、时间）：5列，`邮件ID,发件人,邮箱,主题,时间`
- CSV数据行数：63
- 唯一ID数量：63（对应 `page_df["邮件ID"].nunique()`）
- 重复ID数量：0（对应 `duplicated().sum()`）
- 在同一运行中重复采集已有批次，新增条数：0（单元9输出"重复采集新增： 0"）
- 重复采集后，CSV是否增加记录：否，输出"CSV内容未变： True"

**截图（图8 `images/8.png`）：** 回读数量、ID唯一性核对，以及同一次运行中重复采集新增0条的证据。

![图8 回读数量与去重验证输出](images/8.png)

说明：为什么这项验证能证明去重，而仅仅关闭程序后重新覆盖CSV不能证明？

答：把**已经采集过的真实邮件ID**再次交给 `parse_batch()`，并且复用**同一个 `seen_ids` 集合**。由于这些ID都在集合中，`if mail_id in seen_ids: continue` 会让它们全部被跳过，因此"重复采集新增：0"，重新保存后CSV字节完全不变（"CSV内容未变：True"）。这直接检验了去重逻辑本身。而关闭程序后重新运行会新建空的 `seen_ids`，再写一次CSV只是把网页内容重新覆盖，即使写出相同结果也无法区分是"去重生效"还是"恰好相同"，所以不能证明去重。

## 第四阶段：邮件详情与正文采集（第7—8课时）

### 1. 进入详情并返回

- 试采CSV本地路径：`private_data/mail_details_trial.csv`
- 先行测试的3封邮件代号：ZC0006__9jNCDG…（GitHub 设备验证）、ZC0006_HDvNCTC…（GitHub 密码重置）、ZC0006_PhnNCT…
- 点击详情的定位方式：在指定行内 `row.find_element(By.CSS_SELECTOR, SUBJECT_CSS).click()`，即复用单元3的 `.mail-subject`
- 正文容器选择器：`BODY_CSS = ".mail-list-page-reader-body"`
- 返回按钮选择器：`BACK = (By.CSS_SELECTOR, ".left-wrap .xmail-ui-btn")`
- 返回列表和恢复位置的方法：`finally` 中先 `wd.find_element(*BACK).click()` 返回，再调用 `get_box()` 确认滚动容器，用 `execute_script` 把 `scrollTop` 恢复为进入详情前记录的 `top`，最后等待该 `data-mailid` 行重新出现。
- 怎样重新定位滚动后的元素：返回后用 `wait.until(EC.presence_of_element_located((By.CSS_SELECTOR, f'{ROW_CSS}[data-mailid="{mail_id}"]')))` 按邮件ID**重新查找**该行，不复用详情页打开前的旧元素引用。

**截图（图9 `images/9.png`）：** 进入详情、读取正文、返回和恢复列表位置的关键代码。

![图9 详情读取与返回恢复代码](images/9.png)

### 2. 接入批次循环并核对

- 计划采集批次（通常3批；提前到末尾时说明）：3批
- 正文CSV列数及表头（应为7列：邮件ID、发件人、邮箱、主题、时间、正文、附件文件）：7列，`邮件ID,发件人,邮箱,主题,时间,正文,附件文件`
- 实际保存正文记录数：63（对应 `len(detail_df)`）
- 有可见文字的正文数：试采3封均读到详情页文本（210 / 208 / 211 字）；正式采集各条也均有可见文字
- 空正文或失败数及原因：试采3封为 0；正式采集的重复ID数为 0，各条均读到可见文字
- 已知局限：新版QQ邮箱（wx.mail.qq.com）改版后，`.mail-list-page-reader-body` 容器内的文字包含发件人、时间、操作栏等详情页文本，因此"正文"列实际是详情页可见文字，并非严格的纯正文段落；这是本次采集的已知局限，已在公开CSV中如实保留并用字数标注
- 与阶段3邮件ID范围不同的原因（相同时写"一致"）：一致。正文CSV记录数63、重复ID数0，与阶段3的63条唯一ID为同一批邮件（同样3批滚动采集所得）
- 原始CSV：`private_data/mail_details.csv`
- 公开CSV：`data/mail_details_public.csv`

| 样本 | 邮件代号 | 正文实际字符数 | 与详情可见文字是否一致 | 返回后能否继续 |
|---|---|---|---|---|
| 1 | ZC0006__9jNCDG…（GitHub 设备验证） | 210 | 一致 | 能 |
| 2 | ZC0006_HDvNCTC…（GitHub 密码重置） | 208 | 一致 | 能 |
| 3 | ZC0006_PhnNCT…（GitHub 重新设置密码） | 211 | 一致 | 能 |

**截图（图10 `images/10.png`）：** CSV回读数量、正文长度及脱敏后的正文核对样本。不要展示私人正文原文。

![图10 正文采集回读与长度核对](images/10.png)

![图10（续）正式采集63条正文与重复ID核对](images/10b.png)

说明：怎样确认保存的是正文，而不是主题、摘要或整个页面？正文含换行时怎样统计邮件记录数？

答：正文取自**点击主题进入详情页后**的容器 `BODY_CSS = ".mail-list-page-reader-body"` 的 `innerText`（`get_attribute("innerText").strip()`），而主题来自**列表页行内**的 `.mail-subject`，列表摘要只是行内短文本，二者来自不同页面和不同节点，抽查时对照详情页即可区分。需说明的是，新版QQ邮箱该容器读到的文字包含抬头与操作栏，因此"正文"列是详情页可见文字而非纯正文段落（见上文"已知局限"）。邮件记录数按 pandas 回读后的行数统计（`len(detail_df)`），每条记录是一个字典对应一行，正文中的换行被 CSV 引号包裹但仍属同一条记录，因此**不能按文本行数**统计邮件数。

### 3. 选做：附件下载

- 是否选做：未选做（单元13的代码框架已补全在 Notebook 中，`DOWNLOAD_ATTACHMENTS` 保持 `False`，未运行）
- 选做试采CSV：`private_data/mail_attachments_trial.csv`（附件和原始结果保留本地）
- 使用的无敏感练习附件类型：未选做
- 成功下载文件数：未选做
- 文件大小及完成状态：未选做
- 没有附件的邮件如何处理：`download_attachments()` 中 `if not cards: return ""`，即附件字段留空字符串，正文照常保存。

已选做时，附下载代码与本地文件完成证据；未选做写明即可，不影响正文必做项。

【未选做，无需截图】

## 问题与解决

- 遇到的问题、定位过程、修改及实测结果：本实验实测中，旧版选择器在新版QQ邮箱（wx.mail.qq.com）上大量失效，逐项用开发者工具定位并替换——① 邮件行：`tr[data-mailid]` 匹配0个，实际是 div，改为 `.mail-list-page-item`（均带 data-mailid）；② 主题/时间：`.cmp-subject`/`.cmp-time` 不存在，实测为 `.mail-subject`/`.mail-time`；③ 发件人邮箱：悬停 `.cmp-account-nick` 后浮出 `.cmp-basic-email`，而 `.user-email` 是本人账号，须排除，改用 JS `execute_script` 读 `textContent` + `re.findall`，避免元素失效；④ 滚动容器：`.mail-list-container` 不存在，改为 JS 自动探测「含邮件行且可滚动的最内层容器」；⑤ 正文与返回：实测为 `.mail-list-page-reader-body` 与 `.left-wrap .xmail-ui-btn`，用 `innerText` 读取。修改后实测：采集10封、3批累计64封（删除一封后重采，最终落盘63条）、唯一ID63、重复0、重复采集新增0、CSV内容未变True、正文试采3封210/208/211字、正式采集63条正文记录
- 尚未解决的问题或未完成步骤：无（必做四阶段均已跑通并核对；附件下载为选做，未选做）

## 思考题

1. 人工扫码完成了什么？程序如何判断已经登录？为什么不能只用固定等待？

   答：人工扫码在手机上确认授权，让浏览器获得该账号的登录态（会话/Cookie），这是程序无法自动完成的身份确认。程序用 `WebDriverWait(wd, 600).until(EC.element_to_be_clickable(inbox))` 等待登录后才出现的"收件箱"菜单可点击，以此判断登录成功。固定等待不可靠：扫码快慢因人而异，等太短会在尚未登录时误判，等太长浪费时间，而且时间到了也不能证明登录真的成功；基于控件状态的显式等待既能自适应实际耗时，又能真正确认登录态已生效。

2. 为什么按邮件ID去重，而不按发件人或主题？结合自己的实测说明。

   答：邮件ID（`data-mailid`）是每封邮件的唯一标识，滚动加载不会改变它；而同一个发件人可能发多封邮件，主题也可能重复（如"回复："、系统通知），用发件人或主题去重会把不同的邮件误判为重复而漏采。本实验用 `seen_ids` 集合保存已处理的ID，`parse_batch()` 中 `if mail_id in seen_ids: continue` 跳过重复。验证方法是单元9：把已经采集过的真实ID再次交给同一个 `parse_batch()` 和同一个 `seen_ids`，结果应为"重复采集新增：0"且CSV字节不变——实测结果：单元9输出"重复采集新增： 0"且"CSV内容未变： True"，与判断一致。

3. 列表摘要和详情正文有什么区别？返回列表后如何避免失效元素和漏采？

   答：列表摘要是列表页行内的简短文字（主题、时间等），详情正文是点击主题进入详情页后正文容器 `.mail-list-page-reader-body` 的完整可见文字，两者来源页面和节点都不同。返回列表后，`read_detail()` 的 `finally` 一定会点击返回按钮，用 `get_box()` 确认滚动容器并用保存的 `top` 恢复滚动位置，再用 `presence_of_element_located` 按 `data-mailid` **重新定位**该行元素，不复用打开详情前已失效的元素引用；这样下一封邮件仍能被正确找到，不会因元素失效而漏采。

4. 结合所选工具，说明一次真实问题的定位与修改。若使用AI，写明哪些建议经过自己的运行核对。

   答：以滚动容器为例：指导书给的候选 `.mail-list-container` 在新版QQ邮箱中不存在，运行报找不到元素。用开发者工具查看邮件列表的父容器，发现它是可滚动元素（`scrollHeight > clientHeight`）但没有那个类名，于是改为用 JS 自动探测「包含邮件行且可滚动的最内层容器」并打标记，运行后不再报错。正文容器与返回按钮同样通过开发者工具实测为 `.mail-list-page-reader-body` 和 `.left-wrap .xmail-ui-btn`。AI 参与了代码补全与结构校对，其中 `ROW_CSS`、`SUBJECT_CSS`、`TIME_CSS`、`EMAIL_CSS`、`BODY_CSS`、`BACK` 以及滚动容器探测这些建议，都是先用开发者工具定位、再由本人运行核对通过后才确认有效的。



数据和截图的脱敏方法；各CSV之间怎样保持ID及字段对应关系：

脱敏方法：三份公开版CSV已生成于 `data/`（`mail_basic_public.csv`、`mail_pages_public.csv`、`mail_details_public.csv`），对发件人姓名、邮箱地址、主题中可能出现的个人信息用代号或打码替换（邮箱用户名统一为 `***@域名`，个人发件人标为"个人(已脱敏)"，正文替换为"[正文已脱敏，原文N字符]"，保留邮件ID作为关联主键），不展示真实邮箱与私人正文；截图遮住邮箱地址、正文原文以及可视化连接中的认证信息；`private_data/` 下的原始CSV、附件、Cookie、登录态和账号密码一律不上传。字段对应关系：`mail_pages.csv` 与 `mail_details.csv` 都以第一列 `邮件ID`（`data-mailid`）作为主键，同一封邮件在不同CSV中ID相同，可用ID把列表字段（发件人、邮箱、主题、时间）与正文、附件字段关联起来；`mail_basic.csv` 为前10封的基础字段样本。


