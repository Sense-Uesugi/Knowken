# Knowken · 更新记录 / Changelog / 更新履歴

[简体中文](#zh-cn) · [English](#en) · [日本語](#ja)

<a name="zh-cn"></a>

## 简体中文

### 3.3.1

追到用量变化对应的单条记录，按运行事件查看长任务，核验大型归档，按需备份历史和设置。关闭最后一页后默认退出，长期采集请打开后台常驻。编号与发布说明一致。

#### 01–05　用量为什么变了（5 项）

- **01 · 新增**　两期都有用量时，把总差额拆成记录条数、每条平均输入、每条平均输出三项。三项相加正好等于总变化。
- **02 · 新增**　在分解结果旁核对两期均值和计算方法。用量记录条数与请求次数可能不同。
- **03 · 新增**　单独列出子代理用量的增减和缓存占比的百分点变化，方便判断任务结构有何不同。
- **04 · 新增**　按变化幅度列出最多 5 个任务或会话。大幅下降的任务也能看到。
- **05 · 新增**　找出变化最大的 3 个小时段。所选日期中相同的本地小时合并统计。

#### 06–10　从对比追到单条记录（5 项）

- **06 · 改进**　从对比两侧分别打开明细，保留各自的起止时刻、时区、筛选和代理范围。只比较半天时，明细也只看半天。
- **07 · 新增**　点击模型、项目、任务或小时段，查看这部分变化对应的任务和用量记录。
- **08 · 改进**　长列表按页读取，任务和用量明细每页最多 50 条。
- **09 · 新增**　需要完整上下文时，选“在首页查看整日和全部代理”主动扩大范围。
- **10 · 改进**　对比和明细使用同一份统计。后台换了来源或更新了数据时，旧明细不能混入新结果。

#### 11–17　长任务在哪一段变贵（7 项）

- **11 · 新增**　任务可以按运行事件划分阶段。连续两组用量之间间隔达到 30 分钟时，另起一段。
- **12 · 新增**　同一会话切换模型，或相邻输入量相差至少 8,192 Token 且达到 1.6 倍时，标出分界。
- **13 · 新增**　标出上下文压缩。只有同一会话有可配对的输入记录时才显示前后差值。
- **14 · 新增**　过去 10 分钟内有用量的子会话数达到 2 个或降至不足 2 个时标出变化，方便找出多代理参与的阶段。
- **15 · 新增**　逐段核对模型、输入峰值、输入与输出、缓存、子代理用量、相关请求和费用估价。
- **16 · 改进**　同一时刻的用量放在一起。最多显示 48 段，合并分界时保留总量并注明合并数。
- **17 · 改进**　原来的“按记录条数三等分”仍可展开，可以对照两种划分方式。

#### 18–26　核对超限的压缩日志（9 项）

- **18 · 新增**　常规扫描遇到超限归档时，首页提示“历史归档待核验”。在数据健康中按文件时间和压缩大小辨认每一份。
- **19 · 新增**　可单独核验更大的归档。每份最多压缩 2 GiB、展开 4 GiB，解码窗口上限为 128 MiB。
- **20 · 新增**　写入前预览 UTC 时间范围、已有用量、待补 Token、运行记录、请求、冲突和跳过数。
- **21 · 新增**　只补缺失的记录。用量已齐时仍可单独补回运行明细，遇到冲突保留原值。
- **22 · 新增**　没有缺项也可保存核验结果。保存成功后如遇刷新失败，可单独检查后续采集状态。
- **23 · 改进**　预览 5 分钟内有效，确认时重新核对来源、文件和比对依据。归档损坏、截断或用量无法可靠判定时停止写入。
- **24 · 改进**　同一后台再次扫描时，未改变的超限文件无需一遍遍解压。
- **25 · 改进**　解析缓存空间不足时优先保留压缩日志的核验结果，重启后更容易直接复用。
- **26 · 修复**　定时采集会避开归档核验，并为刚返回的预览留出确认时间，降低排队导致预览过期的风险。

#### 27–37　换机、恢复和存储（11 项）

- **27 · 新增**　把选中的历史、标记、已保存视图、偏好与提醒、价格表、首页布局与列宽放进一个 `.knowken` 文件。
- **28 · 新增**　大文件分块传送到本机服务，核对文件结构和内容摘要后再预览。
- **29 · 新增**　先看目标来源类型、简短标识和各项新增、冲突、跳过数量。恢复历史或标记时需确认目标来源。
- **30 · 新增**　合并时优先保留已有标记和同名视图，超出视图上限的部分跳过。
- **31 · 新增**　默认保留现有偏好、布局和价格表。要替换时，需主动选择并再次确认。
- **32 · 新增**　可把首页常用工具、显示布局和表格列宽带到新浏览器。服务器端恢复完成后再应用浏览器布局。
- **33 · 改进**　预览完成后 30 分钟内可确认一次。切换来源或相关数据发生变化时，需要重新预览。
- **34 · 改进**　恢复前保留相关原件和恢复副本。写入失败时尝试还原涉及的设置文件，历史在数据库事务中合并。
- **35 · 新增**　在“管理本机存储”查看主要文件占用和磁盘剩余空间，区分当前来源与多个来源共享的文件。
- **36 · 新增**　可勾选解析缓存和两类首页预览，二次确认后清理。源日志、历史、标记、备份与用量缓存保留。
- **37 · 改进**　清理前重新核对文件身份。检查后已更换的文件不会按旧清单删除。

#### 38–44　关页与后台采集（7 项）

- **38 · 新增**　默认在最后一个页面关闭后等待 5 秒，再处理完已接收的工作并退出，释放本机端口。
- **39 · 新增**　刷新页面、切换标签、最小化或只关掉其中一页都可继续使用。等待期间重新打开页面可取消自动退出。
- **40 · 新增**　在“数据与历史”开启“后台常驻”，关完页面仍能采集。各页同步，同一目录重启后保留，不会设置开机启动。
- **41 · 改进**　只启动命令行服务、从未打开页面时，普通接口访问不会触发关页倒计时。
- **42 · 改进**　安全退出默认不再额外扫描。需要时再勾选“退出前完整采集一次历史”。仍有归档待核验时，所选采集会提示并保留服务。
- **43 · 改进**　使用新版停止入口时，后台会先处理在途写入。Windows 启动器会核对本次启动的服务身份，等待较久时不会自动强制终止。
- **44 · 修复**　使用 3.x 后台时，页面和设置显示实际运行的服务版本，避免磁盘里的新版页面让人误以为已经升级。

#### 45–54　首页预览、筛选和大账本（10 项）

- **45 · 修复**　启动时如果先看到较新的首页预览，较老的缓存不再把数字改回去。旧缓存先到时，也能接着显示较新的预览。
- **46 · 修复**　扫描失败时保留较新的预览和缺口提示，不会用旧统计导出当前页面。
- **47 · 改进**　遇到已识别的超限归档且历史可靠时，可单独保存带提示的首页预览，完整预览仍保留。
- **48 · 修复**　30 秒用量快查碰上完整采集时，不再意外取消完整采集原本要保存的缓存。
- **49 · 改进**　按日期筛选长会话时优先定位所选区间，遇到乱序记录仍逐条检查。
- **50 · 改进**　切换项目、模型和日期时，条件未变的全来源目标汇总可以复用。
- **51 · 改进**　启动时减少重复读取已验证的缓存、核对相同用量和写入重复迁移记录的工作，仍在提交前复核。
- **52 · 改进**　大批运行记录分批读取，恢复原顺序后再核验。无法确认顺序时使用原来的读取方式。
- **53 · 改进**　在同一份统计上反复查看运行分析时，复用已核对的跨会话信息，减少无关明细的重复解码。
- **54 · 改进**　确认完整用量缓存一定会超出容量时，提前跳过大块复制，减少高峰内存占用。

**从 3.0.0 到 3.3.1，共 54 项改动**，其中新增 28 项、改进 21 项、修复 5 项。

### 3.0.0

从实付月费算出套餐折扣，按重置时间核对每周用量，再用热力图和月报找出高峰。本版也改进了首页和刷新，增加升级迁移助手。下列编号与发布说明一致。

#### 01–08　月费和 API 估价（8 项）

- **01 · 新增**　填入实付月费，就能看到相当于按 API 价格打几折，以及两者相差多少。有用量未计价或估价为零时，不计算折扣。
- **02 · 新增**　可按自然月统计，也可指定续费日和时刻。遇到没有该日期的月份，按当月最后一天计算。
- **03 · 新增**　切换账期可分别填入当期月费。换过套餐或用过优惠价，也能按当时的实付金额比较。
- **04 · 新增**　对照最近六个账期的用量和估价。各期统一按当前标准单价重算，便于比较。
- **05 · 新增**　查看累计标准估价在哪一天达到整期月费。尚未达到时，显示还差多少钱。
- **06 · 新增**　列出本期 Token 最多的三天。展开某一天，就能看到是哪些项目和任务用得多。
- **07 · 新增**　手填汇率可用人民币、日元等币种查看换算金额。实付月费仍以美元输入。
- **08 · 新增**　月费和汇率留在当前浏览器。选择“记住设置”才保存，按日志来源和统计时区分开。

#### 09–16　每周用量与加速模式（8 项）

- **09 · 新增**　用日志里能匹配的七天额度重置时间分周。展开一周可看当时记录的额度百分比。
- **10 · 新增**　知道自己的重置时间时，输入过去或下一次的时间即可每 168 小时分周，也可直接选用日志里的一次重置。
- **11 · 新增**　时间轴用深浅两段标出整周和落在本账期内的部分。跨月那周用了多少，一眼就能分清。
- **12 · 新增**　可逐周对照“整周 Token”和“本期内 Token”，再看本期内的输入、输出、加速用量和 API 估价。
- **13 · 新增**　若日志里的周起止时间相互重叠，页面会提示。无法匹配的用量单列，每条记录只算一次，方便和本期总量核对。
- **14 · 新增**　按日志区分标准、Fast、Ultrafast、其他和未知档位。缺少依据的记录保留为未知。
- **15 · 新增**　可选择一律按标准价估算，或按日志记录的速度档位分别估算。缺少加速单价的用量会标明，首页估价不受影响。
- **16 · 新增**　单独估算加速会让 API 费用增加多少。只比较同时有标准价和加速价的同一批记录，并列出覆盖的 Token 量。

#### 17–24　时段对比与任务分析（8 项）

- **17 · 新增**　“更多日期”可选最近 24 小时、近 90 天和本季度。最近 24 小时可以跨过午夜。
- **18 · 改进**　选择“最近 24 小时”后，任务详情、对比和 CSV 沿用页面的截止时刻。刷新后窗口再向前移。
- **19 · 新增**　在“用量变化”和“模型对比”里指定两段起止时分。例如，把周一上午与周五下午放在一起看。
- **20 · 新增**　“时段热力图”按星期和小时显示筛选后的用量。点色块或用方向键读出具体数值。
- **21 · 新增**　热力图可切换总量、输入、缓存输入、输出、记录数和 API 估价。斜线标出计价不全的时段。
- **22 · 新增**　长任务按用量记录顺序分成前、中、后三段，逐段对照总量、平均和峰值输入、缓存占比与子代理占比。
- **23 · 新增**　每段列出上下文压缩次数。能配对时显示压缩前后的输入变化，方便找出上下文变化最大的阶段。
- **24 · 改进**　另一页更新数据后，可在对比、项目详情和年报中“更新统计并重试”，保留当前查看条件。

#### 25–31　月报、复制与分享（7 项）

- **25 · 新增**　“月度报告”按自然月汇总活跃天数、任务或会话数、Token 和估价，保留首页的项目、模型和搜索条件。
- **26 · 新增**　月报标出用量最高的一天。逐日查看柱形图时，可以看到当天用量、估价和未计价的 Token 数。
- **27 · 新增**　月报默认隐藏名称，可选加入用量前五的项目和模型。预览确认后，复制或保存同一份文字。
- **28 · 新增**　“复制用量摘要”只带统计范围和汇总结果，省去任务名、路径与搜索词，适合贴进周报。
- **29 · 新增**　点击总量、输入或输出卡片的数字，可复制未缩写的整数或美元估价。浏览器阻止复制时可手动选取。
- **30 · 改进**　分享图片前会说明隐藏了哪些名称，以及预览里仍可能出现的模型名、时区和估价。
- **31 · 修复**　修正分享图费用排名，已知为零的费用排在缺少价格的记录之前。

#### 32–39　自定义首页与筛选（8 项）

- **32 · 改进**　首页增加页内导航，直接跳到费用、项目、任务或运行分析。窄屏从顶部打开导航。
- **33 · 改进**　日期和更多筛选可以分别展开。按 Esc 收起面板，重新打开可接着编辑。
- **34 · 新增**　指定每次启动时先看哪段日期。例如，每天打开就看“今天”，月底复盘时改成“本月”。
- **35 · 新增**　选择图表、任务或项目优先显示，把最常看的内容放到前面。
- **36 · 新增**　在筛选栏下固定最多三个常用工具，省去每次翻找入口的步骤。
- **37 · 改进**　点击模型分布中的名字只看这个模型，再点一次取消筛选。
- **38 · 改进**　删除已保存视图前会再次确认所选视图。确认期间如果选择已变化，不会误删其他视图。
- **39 · 改进**　首次设置用示例展示字号和文字深浅。教程补充套餐、月报、刷新与备份的操作说明。

#### 40–47　图表、表格与阅读（8 项）

- **40 · 改进**　只选一天时默认显示用量构成，选多天时默认显示逐日趋势。两种范围分别记住本页的图表选择。
- **41 · 改进**　构成图单独显示缓存输入和推理输出，总量不会重复计算。开启缓存分析后，日志明确记录的缓存写入也可单列。
- **42 · 改进**　有记录未计价时，暂不展示费用构成和各模型的费用占比。已知小计保留“≥”。
- **43 · 新增**　项目表和任务表各自记住排序。按任务数排列项目时，任务仍可按用量排序。
- **44 · 新增**　在同一标签页重载时，来源和日期仍匹配就尝试恢复任务页码与阅读位置。
- **45 · 改进**　同时看 Token 和金额时，项目及对比结果分行对齐，长数字和大字号更容易读。
- **46 · 改进**　窄屏表格优先保留任务名和操作按钮的可读宽度，列太多时可在表格内横向滚动。
- **47 · 改进**　没有日志、没有用量事件、所选日期无记录和筛选无匹配分别给出提示，便于判断下一步查哪里。

#### 48–53　刷新进度与按需加载（6 项）

- **48 · 改进**　刷新时可以继续看上次的统计。页面标明当前是缓存预览、正在读取还是已取得新用量。
- **49 · 新增**　点刷新时间可分开查看日志读取、统计和后台整理进度，还能展开响应、解析与页面更新的耗时。
- **50 · 改进**　区分“本轮仅查用量”和“上次完整采集”，方便判断备份前要不要再采集一次。
- **51 · 新增**　分析等待时间较长时可以“停止等待”，继续操作页面。已经开始的后台采集仍可完成。
- **52 · 改进**　运行分析先显示总览，展开会话才取输入曲线。只看汇总时，首屏要接收的数据更少。
- **53 · 改进**　展开轮次后按页加载请求明细，每页 25 条。请求很多的轮次也能分批查看。

#### 54–61　大批量统计与启动（8 项）

- **54 · 改进**　日志持续追加时，复用已经核实的运行记录，重点重读受影响的会话。无法确认时重新完整检查。
- **55 · 改进**　用量和运行记录从同一位置读取追加日志时，可以共用一次文件读取。校验不一致就各自重读。
- **56 · 改进**　查看短时段或单个任务时，优先展开相关记录，减少大段无关历史的重复读取。
- **57 · 改进**　反复切换日期、模型或项目时，复用核对过的日期归类，按当前筛选、截止时间和价格重新汇总。
- **58 · 改进**　重算历史费用时，输入、缓存和输出等数字只读一次，减少处理大量记录时的重复工作。
- **59 · 改进**　经典模式下，首页和任务详情跳过已隐藏的计费、目标与运行分析计算。后台采集仍按原设置进行。
- **60 · 改进**　首页不再预先读取全部历史管理状态，打开“数据与历史”时再检查。
- **61 · 改进**　Windows 启动时并行加载服务和核对进程，减少等待，停止前仍会确认是当前副本。

#### 62–66　刷新故障修复（5 项）

- **62 · 修复**　修复持续写入的日志和超限归档同时出现时，刷新可能一直停在旧缓存的问题。读不到的部分仍会提示。
- **63 · 修复**　修复整理运行记录时遇到新追加内容可能报错的问题。本次先处理已读完的部分，新写入的记录留到下次刷新。
- **64 · 修复**　自动检查还没结束时也能按手动刷新。页面接收一次完整刷新请求，避免连点重复排队。
- **65 · 修复**　刚启动时，如果首次自动检查需要完整采集，同一批日志不会再因此扫描两遍。
- **66 · 修复**　刷新或切换筛选时，较慢返回的旧结果不会覆盖新选择。未应用的日期输入也能保留。

#### 67–75　功能管理与升级（9 项）

- **67 · 改进**　独立功能开关从 25 项增至 40 项。可只保留想看的套餐图表、月报或分析工具，退出经典模式后恢复原选择。
- **68 · 新增**　新版首页提供更新说明，可直接打开功能管理或升级迁移助手。关闭提示后仍可在设置中重看。
- **69 · 新增**　“升级迁移助手”把历史备份、价格表、旧设置和标记放在同一处。可以只预览和导入需要的部分。
- **70 · 新增**　导入旧设置前先看语言、时区、保存的视图和隐藏功能等信息，确认后再替换当前设置。
- **71 · 新增**　同一电脑、用户和日志来源的收藏、置顶、标签和备注可以补入。遇到冲突保留新版内容。
- **72 · 新增**　应用旧设置或标记前，自动保存现有文件的原件，方便恢复。
- **73 · 新增**　预览后如果来源或目标文件改变，会要求重新核对。已使用的确认不能重复覆盖设置。
- **74 · 改进**　一个标签页恢复旧设置后，其他仍开着的页面会提示重新加载，防止把过期的设置写回去。
- **75 · 新增**　可查看当前副本的历史数据库、写入日志和各类缓存分别占用多少空间。源日志和备份另计。

**从 2.1.0 到 3.0.0，共 75 项改动**，其中新增 41 项、改进 28 项、修复 6 项。

### 2.1.0

- 新增经典模式和 25 项功能开关，可保留常用面板，随时恢复原选择。
- 可保存筛选视图，对比相邻等长区间，按模型和项目追踪变化。新增近期首次出现的模型标记、年度热力图和报告。
- 支持收藏任务、置顶项目、添加标签与备注。新增数据健康、可选本机自动备份和安全退出。
- 内置价格表加入 GPT-6.3 Astra、GPT-6.2 Astra、GPT-6.2 Sol 和 GPT-6.1 Terra，调整 GPT-5.6 Sol 的估价。
- 重启后可复用已核验的日志解析结果。修复单个超限压缩归档可能阻断整轮刷新的问题，仍提示缺失记录。

### 2.0.0

- 新增分析总览：集中查看当前筛选的用量与费用估算、任务与模型排行、失败或中断轮次、工具已记录时长和记录关联情况，并点击查看明细。
- 改善自动刷新：减少重复加载，阅读和操作期间可延后显示新结果，并提供检查状态与耗时提示。
- 修复大型历史备份与恢复、压缩归档日志读取，以及 CSV 与页面显示数据不一致的问题。

### 1.9.0

增加长期历史与备份恢复、七项运行分析、统计时区设置；优化自动刷新、任务详情、筛选和阅读设置。

### 1.8.0

提供 Windows x64 与 GNU/Linux x64 版，支持 API 费用估算、价格表导入、缓存费用分析、模型模拟、用量目标和代理结构。

<a name="en"></a>

## English

### 3.3.1

Trace changes to individual records, review tasks by event, check large archives and back up selected data. To keep collecting after closing all tabs, enable background operation. Numbers match the release notes.

#### 01–05　What changed your token count (5)

- **01 · New**　When both periods have usage, split the difference into record count, average input and average output per record. The three numbers add up to the total change.
- **02 · New**　Check the averages for both periods and see how the split is calculated. A usage record need not correspond to one request.
- **03 · New**　See the change in subagent tokens and the percentage-point shift in cache share alongside the breakdown.
- **04 · New**　Find up to five tasks or sessions with the largest absolute changes, including large drops.
- **05 · New**　Spot the three hours of the day with the biggest changes. The same local hour is grouped across dates.

#### 06–10　From a comparison to individual records (5)

- **06 · Improved**　Open either side of a comparison with its exact times, time zone, filters and agent scope. A half-day comparison stays a half day.
- **07 · New**　Select a model, project, task or hour to inspect the tasks and usage records behind that part of the change.
- **08 · Improved**　Browse long task and usage lists in pages of up to 50 entries.
- **09 · New**　Choose “Open full days and all agents on dashboard” when you want the wider context.
- **10 · Improved**　Comparison details use the same snapshot as the totals. A source or data change invalidates the old view.

#### 11–17　Where a long task used more tokens (7)

- **11 · New**　Group a task into phases using recorded events. A gap of at least 30 minutes starts a new phase.
- **12 · New**　Within a session, mark a model switch or a change of at least 8,192 input tokens with a ratio of at least 1.6.
- **13 · New**　Locate context compactions and compare inputs only when the same session has a matching pair of observations.
- **14 · New**　Mark when the number of child sessions with usage in the preceding 10 minutes rises to two or more or falls below two.
- **15 · New**　Compare models, peak input, inputs and outputs, cache use, subagent tokens, associated requests and estimated cost by phase.
- **16 · Improved**　Keep simultaneous records together. The view shows up to 48 phases, preserves totals and reports merged boundaries.
- **17 · Improved**　Expand “Compare three equal record groups” to compare the original split with the new event-based phases.

#### 18–26　Reviewing oversized archives (9)

- **18 · New**　The dashboard flags archives over the scan limit. Use the file time and compressed size in Data health to tell them apart.
- **19 · New**　Verify larger files one at a time, up to 2 GiB compressed and 4 GiB expanded, with a 128 MiB decoder window limit.
- **20 · New**　Preview the UTC time span, existing usage, missing tokens, activity, requests, conflicts and skipped records before saving.
- **21 · New**　Fill gaps only. Recover activity even if all usage is already present, keeping existing values on conflicts.
- **22 · New**　Save a verification even when nothing is missing. A later refresh failure is reported separately from the save.
- **23 · Improved**　Previews last five minutes. Confirmation rechecks the source, file and comparison. Corrupt, truncated or ambiguous usage data stops the import.
- **24 · Improved**　Repeated scans in the same running service skip decompression for unchanged files already known to be over the limit.
- **25 · Improved**　Give verified compressed logs priority when space in the parser cache runs low, reducing repeat work after a restart.
- **26 · Fixed**　Scheduled collection yields to archive checks and gives a fresh preview time for confirmation, reducing the risk of expiry in a queue.

#### 27–37　Moving, restoring and managing storage (11)

- **27 · New**　Export any combination of history, marks, saved views, preferences and reminders, prices, and dashboard layout with column widths in one `.knowken` file.
- **28 · New**　Large files reach the local service in chunks. The file structure and checksums are verified before preview.
- **29 · New**　Review the destination type, short identifier and counts of additions, conflicts and skips. Confirm the destination for history or marks.
- **30 · New**　Keep existing marks and same-name views during a merge. Skip views beyond the supported limit.
- **31 · New**　Keep current preferences, layout and prices by default. Select replacements explicitly and confirm them separately.
- **32 · New**　Move favorite dashboard tools, layout and column widths to another browser. Browser changes apply after the local service finishes restoring data.
- **33 · Improved**　Confirm once within 30 minutes of preview. A source change or a change to the affected data requires another preview.
- **34 · Improved**　Preserve originals and recovery copies before restoring. If a write fails, Knowken attempts to restore affected settings files. History merges in a database transaction.
- **35 · New**　See major file sizes and free disk space in Manage local storage. Distinguish files for this source from shared files.
- **36 · New**　Select the parser cache and either dashboard preview for cleanup, then confirm. Logs, history, marks, backups and the usage cache stay in place.
- **37 · Improved**　Recheck each file before cleanup. A file replaced after inspection cannot be deleted from the old list.

#### 38–44　Closing tabs and collecting in the background (7)

- **38 · New**　By default, Knowken waits five seconds after the last tab closes, finishes accepted work and releases its local port.
- **39 · New**　Reload, switch tabs, minimize the window or close one of several tabs without losing the service. Reopening during the grace period cancels exit.
- **40 · New**　Turn on “Keep running in the background” in Data and history to keep collecting after closing the tabs. Tabs stay in sync and the choice persists for this folder without adding login startup.
- **41 · Improved**　A command-line service that has never served a page stays running for API use without a tab countdown.
- **42 · Improved**　Safe shutdown no longer requests another scan by default. Select a final collection if needed. Pending archive checks then keep the service open with a notice.
- **43 · Improved**　The updated stop controls let pending writes finish. The Windows launcher checks the running instance and avoids forcing it closed if stopping takes time.
- **44 · Fixed**　When a 3.x service is running, the dashboard and settings show its actual version even if newer files are on disk.

#### 45–54　Dashboard previews, filters and large histories (10)

- **45 · Fixed**　An older cache can no longer overwrite a newer dashboard preview at startup. The newer preview can also replace a cache that arrived first.
- **46 · Fixed**　If a scan fails, keep the newer preview and its coverage warning. Older export data cannot be used for the displayed view.
- **47 · Improved**　When known oversized archives are the only read issue and history is reliable, keep a separate preview with a warning alongside the complete one.
- **48 · Fixed**　A 30-second usage check joining a full collection no longer cancels the cache write requested by that collection.
- **49 · Improved**　Jump to the selected date range in long sessions and fall back to checking every entry when records are out of order.
- **50 · Improved**　Reuse source-wide goal totals across project, model and date filters when the underlying inputs are unchanged.
- **51 · Improved**　At startup, avoid rereading validated caches, reprocessing identical usage and repeating completed migrations. Checks still run before commit.
- **52 · Improved**　Read large activity histories in batches and verify them in their original order. Use the previous reader if the order cannot be confirmed.
- **53 · Improved**　Reuse verified cross-session information when revisiting an analysis on the same snapshot, reducing repeated decoding of unrelated details.
- **54 · Improved**　Skip large copies when a complete usage cache is certain to exceed its size limit, reducing peak memory demand.

**54 changes from 3.0.0 to 3.3.1** · 28 additions, 21 improvements and 5 fixes.

### 3.0.0

Compare your payment with estimated API costs, group weeks by reset time and explore peaks with heatmaps and monthly reports. This release also revises the dashboard and refresh flow and adds the Upgrade assistant. Numbers match the release notes.

#### 01–08　Plan payments and API estimates (8)

- **01 · New**　Enter what you paid to see the share of estimated API cost and the dollar difference. Missing prices or a zero estimate leave the ratio blank.
- **02 · New**　Use calendar months or set your renewal day and time. Shorter months use their last day if needed.
- **03 · New**　Keep a separate payment for each cycle, including months when you changed plans or paid a promotional price.
- **04 · New**　Compare usage and estimates over six cycles, all valued at the selected Standard rates.
- **05 · New**　See the first day the cumulative Standard estimate reached the full payment, or how much remains.
- **06 · New**　Open any of the three busiest days by token count to see the projects and tasks behind the peak.
- **07 · New**　Enter an exchange rate to see amounts in currencies such as CNY or JPY. Enter the payment in USD.
- **08 · New**　Payments and exchange rates stay in this browser. Save them only if you choose, separately for each log source and time zone.

#### 09–16　Weekly usage and faster tiers (8)

- **09 · New**　Group usage by matching seven-day reset times in the logs. Open a week to see the percentage recorded at the time.
- **10 · New**　Set any past or upcoming reset to split usage into 168-hour weeks, or pick a reset from the log.
- **11 · New**　A timeline shows the full week and highlights the part inside the selected billing cycle.
- **12 · New**　Compare whole-week and in-cycle tokens, then inspect in-cycle input, output, accelerated usage and API estimates.
- **13 · New**　Overlapping weeks are flagged. Unmatched usage is listed separately so each record counts once toward the cycle total.
- **14 · New**　Break down tokens by Standard, Fast, Ultrafast, other and unknown tiers using the available log evidence.
- **15 · New**　Switch between Standard and recorded-tier prices in Plan comparison. Missing tier prices are flagged, and dashboard estimates stay unchanged.
- **16 · New**　See the estimated extra cost of acceleration and the token count it covers. Only records with both prices enter the comparison.

#### 17–24　Time windows and tasks (8)

- **17 · New**　More dates adds the last 24 hours, last 90 days and this quarter. The 24-hour window can span midnight.
- **18 · Improved**　Tasks, comparisons and CSV exports use the same cutoff as the 24-hour view. Refresh to move the window forward.
- **19 · New**　Set two time windows down to the minute in Usage changes or Compare models. Compare Monday morning with Friday afternoon, for example.
- **20 · New**　Usage by hour maps filtered usage by weekday and hour. Click a cell or use the arrow keys to read the exact value.
- **21 · New**　Switch the heatmap between tokens, input, cached input, output, event count and API estimates. Hatching marks gaps in pricing.
- **22 · New**　Split a task into thirds by event count and compare tokens, average and peak input, cache share and subagent share.
- **23 · New**　See compaction counts per stage and changes in input around compactions where the two observations can be paired.
- **24 · Improved**　If another tab updates the data, refresh and retry a comparison, project or yearly report without rebuilding the selection.

#### 25–31　Monthly reports, copying and sharing (7)

- **25 · New**　Monthly report summarizes active days, tasks or sessions, tokens and estimates for a calendar month, keeping project, model and search filters.
- **26 · New**　Find the busiest day and explore daily bars for tokens, estimated cost and how many tokens lack a price.
- **27 · New**　Monthly reports hide names by default. Optionally include the top five projects and models, then copy or save the exact preview text.
- **28 · New**　Copy usage summary includes the scope and totals while leaving out task names, paths and search terms.
- **29 · New**　Click totals, input or output figures to copy the full number or USD estimate. Select the text manually if clipboard access is blocked.
- **30 · Improved**　Before sharing an image, check which names are hidden and which model names, time zone and estimates may still appear.
- **31 · Fixed**　Image cost rankings now place known zero costs ahead of records with no price.

#### 32–39　Dashboard setup and filters (8)

- **32 · Improved**　Jump straight to costs, projects, tasks or activity from the dashboard. On narrow screens, open navigation at the top.
- **33 · Improved**　Open date and filter controls separately. Press Esc to close the panel and reopen it to keep editing.
- **34 · New**　Choose the date range to open with, such as today for a daily check or this month for a monthly review.
- **35 · New**　Put charts, tasks or projects first so the view you use most is near the top.
- **36 · New**　Pin up to three tools just below the filters for quick access.
- **37 · Improved**　Click a model name in the distribution to focus on it. Click again to remove that filter.
- **38 · Improved**　Deleting a saved view now checks the selection again at confirmation, preventing deletion of a different view.
- **39 · Improved**　Preview text size and contrast during setup. The tutorial now explains plans, monthly reports, refresh and backups.

#### 40–47　Charts, tables and reading (8)

- **40 · Improved**　One day opens with a breakdown and longer ranges with a daily trend. The page remembers each chart choice separately.
- **41 · Improved**　Breakdowns count cached and reasoning tokens only once. Explicit cache writes can appear separately when cache analysis is enabled.
- **42 · Improved**　Incomplete prices no longer produce misleading cost breakdowns or model shares. Known subtotals keep the ≥ sign.
- **43 · New**　Keep different sort orders for projects and tasks. Rank projects by task count while keeping tasks sorted by tokens.
- **44 · New**　Reloading the same tab can restore the task page and reading position when the source and dates still match.
- **45 · Improved**　Token and cost figures align on separate lines in project and comparison views, making large values easier to scan.
- **46 · Improved**　Narrow tables keep task titles and buttons readable. Scroll within the table when the columns need more room.
- **47 · Improved**　Different messages explain an empty source, logs without usage events, an empty date range and filters with no matches.

#### 48–53　Refresh progress and loading details (6)

- **48 · Improved**　Keep reading the last totals during refresh. Status messages distinguish a cached preview, a read in progress and fresh totals.
- **49 · New**　Click the refresh time to follow log reading, totals and background processing. Expand the timing details for the response, parsing and page update.
- **50 · Improved**　The latest token check and last full collection are labeled separately, so you know when to collect again before a backup.
- **51 · New**　Use Stop waiting to leave a long analysis. A background collection already in progress can still finish.
- **52 · Improved**　Activity analysis loads the overview first and fetches each input curve when you open its session. Less data is needed up front.
- **53 · Improved**　Open a turn to load its requests in pages of 25, even for very long turns.

#### 54–61　Large histories and startup (8)

- **54 · Improved**　As logs grow, Knowken reuses verified activity and rereads affected sessions. It falls back to full checks when reuse is uncertain.
- **55 · Improved**　Token and activity scans can share a read when appends start at the same offset. Each scan retries independently if checks disagree.
- **56 · Improved**　When you inspect a short range or one task, Knowken decodes relevant activity first and avoids repeatedly unpacking unrelated history.
- **57 · Improved**　Repeated filtering reuses verified date groupings while applying the current filters, cutoff and prices.
- **58 · Improved**　Bulk estimates read each billing field once per record, reducing repeated work when repricing a long history.
- **59 · Improved**　Classic mode skips hidden cost, goal and activity calculations when loading the dashboard and tasks. Collection settings stay intact.
- **60 · Improved**　The dashboard defers the history management check until you open Data and history.
- **61 · Improved**　The Windows launcher checks process identity while the service loads and checks the instance again before stopping it.

#### 62–66　Refresh fixes (5)

- **62 · Fixed**　A growing log alongside an oversized archive could leave the dashboard stuck on cached totals. Readable data can now update, with gaps flagged.
- **63 · Fixed**　Appending data during activity processing could cause a read failure. Each pass now verifies a stable boundary and picks up later writes on the next pass.
- **64 · Fixed**　Manual refresh now accepts one full refresh during an automatic check. Repeated clicks do not build a queue.
- **65 · Fixed**　Fixed a duplicate log scan when the first automatic check after startup needed a full collection.
- **66 · Fixed**　Late results no longer replace newer filter choices. Refresh also preserves date edits that have yet to be applied.

#### 67–75　Feature settings and upgrades (9)

- **67 · Improved**　Individual controls increase from 25 to 40. Choose the plan charts, reports and tools to keep. Leaving Classic mode restores your choices.
- **68 · New**　The update notice links to feature settings and the Upgrade assistant. Reopen the notes in Settings after dismissing the banner.
- **69 · New**　The Upgrade assistant brings history backups, rates, preferences and marks together. Preview and import each separately.
- **70 · New**　Review language, time zone, saved views and hidden features before replacing current preferences.
- **71 · New**　Fill gaps in favorites, pins, tags and notes from the same computer, user and source. Conflicts keep the current entries.
- **72 · New**　Existing preferences or marks files are backed up before changes are applied, so you can recover the originals.
- **73 · New**　A change of source or destination file after preview requires a new review. A confirmation can be used only once.
- **74 · Improved**　After a preferences restore in one tab, other open tabs prompt you to reload before stale settings can be saved.
- **75 · New**　Check how much space this copy uses for history, the database write log and caches. Source logs and backups are excluded.

**75 changes from 2.1.0 to 3.0.0** · 41 additions, 28 improvements and 6 fixes.

### 2.1.0

- Added Classic mode and 25 feature switches. Choose which panels to show and restore your previous choices at any time.
- Save filtered views, compare adjacent periods of equal length and trace changes by model or project. New badges identify models first seen recently. Explore a yearly heatmap and report.
- Favorite tasks, pin projects and add tags and notes. Added Data health, optional local backups on a schedule and Safe shutdown.
- Added GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol and GPT-6.1 Terra to the built-in price table and updated GPT-5.6 Sol estimates.
- Verified log data can be reused after a restart. Fixed a case where one oversized compressed archive could block a refresh. Missing records still trigger a warning.

### 2.0.0

- Added an analysis overview for filtered usage and cost estimates, top tasks and models, failed or interrupted turns, recorded tool durations and record associations, with links to details.
- Improved automatic refresh with less repeated loading, deferred display of new results while reading or interacting, and check status and elapsed-time feedback.
- Fixed large-history backup and restore, compressed log archive reading, and CSV exports that could differ from the displayed data.

### 1.9.0

Added retained history with backup and restore, seven activity analyses and statistics time zone settings; improved automatic refresh, task details, filters and readability settings.

### 1.8.0

Provided Windows x64 and GNU/Linux x64 packages with API cost estimates, price-table import, cache cost analysis, model simulation, usage targets and agent relationships.

<a name="ja"></a>

## 日本語

### 3.3.1

使用量の増減を個々の記録までたどり、実行イベントごとにタスクを確認できます。大きなアーカイブの確認や必要な項目のバックアップにも対応しました。全タブを閉じても収集を続けるにはバックグラウンド実行を有効にしてください。番号はリリースノートと共通です。

#### 01–05　使用量の増減を読み解く（5 件）

- **01 · 追加**　両期間に記録があるとき、差を記録数、1 件当たりの平均入力、平均出力に分けます。3 項目の合計は総増減と一致します。
- **02 · 追加**　両期間の平均値と計算方法を確認できます。使用記録の件数とリクエスト回数は一致しない場合があります。
- **03 · 追加**　サブエージェントのトークン増減とキャッシュ比率の変化幅をポイントで併記します。
- **04 · 追加**　増減幅の大きいタスクまたはセッションを最大 5 件表示し、大幅な減少も拾います。
- **05 · 追加**　各日の同じ現地時刻をまとめ、変化の大きい時間帯を最大 3 件表示します。

#### 06–10　比較から個々の記録へ（5 件）

- **06 · 改善**　比較の左右それぞれで開始・終了時刻、時間帯、絞り込み、エージェント範囲を維持します。半日の比較なら明細も半日分です。
- **07 · 追加**　モデル、プロジェクト、タスク、時間帯から該当タスクと使用記録をたどれます。
- **08 · 改善**　長いタスク一覧と使用明細は 1 ページ最大 50 件ずつ読み込みます。
- **09 · 追加**　範囲を広げるときは「ホームで終日・全エージェントを表示」を選べます。
- **10 · 改善**　集計と明細を同じ時点のデータにそろえます。参照先やデータの変更後は古い明細を混在させません。

#### 11–17　長いタスクのどこで使用量が増えたか（7 件）

- **11 · 追加**　実行記録に基づいてタスクを区切ります。使用記録が 30 分以上途切れると次の区間が始まります。
- **12 · 追加**　同じセッションでモデルが変わったとき、または隣り合う入力の差が 8,192 トークン以上かつ 1.6 倍以上のときに区切ります。
- **13 · 追加**　コンテキストの圧縮位置を示し、同じセッションで前後の入力を対応づけられる場合だけ差を表示します。
- **14 · 追加**　直近 10 分間に使用記録がある子セッション数が 2 件以上になった時点、または 2 件未満に戻った時点を示します。
- **15 · 追加**　区間ごとにモデル、入力のピーク、入出力、キャッシュ、子エージェントの使用量、関連リクエスト、見積額を確認できます。
- **16 · 改善**　同時刻の記録は分割しません。最大 48 区間にまとめ、総量を保ったまま統合した境界の数を示します。
- **17 · 改善**　従来の「記録数で 3 等分して比較」も展開でき、実行記録による区分と見比べられます。

#### 18–26　上限を超えた圧縮ログの確認（9 件）

- **18 · 追加**　通常の読み込み上限を超えたアーカイブをホームで通知します。データの状態でファイル時刻と圧縮サイズから識別できます。
- **19 · 追加**　圧縮時 2 GiB、展開後 4 GiB、デコード窓 128 MiB までのファイルを 1 件ずつ確認できます。
- **20 · 追加**　保存前に UTC の対象期間、保存済み使用量、未収録トークン、実行記録、リクエスト、競合、除外件数を確認できます。
- **21 · 追加**　不足分だけを追加します。使用量がそろっていても実行明細を補えます。競合時は元の値を残します。
- **22 · 追加**　不足がなくても確認結果を保存できます。保存後に更新が失敗した場合は保存結果と分けて知らせます。
- **23 · 改善**　プレビューの有効期間は 5 分です。確定時に参照先、ファイル、照合内容を再確認し、破損、途中切れ、使用量の判定不能時には取り込みません。
- **24 · 改善**　同じサービスの稼働中は、上限超過を確認したファイルに変更がなければ再展開を省きます。
- **25 · 改善**　解析キャッシュの空きが少ない場合は圧縮ログの確認結果を優先し、再起動後の再処理を減らします。
- **26 · 修正**　定期収集がアーカイブ確認と重ならないようにし、プレビュー直後に確定の時間を設けて、待機中の期限切れを減らします。

#### 27–37　移行・復元とストレージ管理（11 件）

- **27 · 追加**　履歴、マーク、保存した表示、設定と通知、料金表、ホーム配置と列幅から必要な項目を選び、1 個の `.knowken` ファイルにまとめられます。
- **28 · 追加**　大きなファイルは分割してローカルサービスに渡し、構造とチェックサムを確認してからプレビューします。
- **29 · 追加**　移行先の種類と短い識別子、項目別の追加・競合・除外件数を表示します。履歴やマークの復元時には移行先を確認します。
- **30 · 追加**　統合時は既存のマークと同名の表示を優先し、保存上限を超える表示は除外します。
- **31 · 追加**　設定、配置、料金表は既定で維持されます。置き換える項目を選び、別途確認します。
- **32 · 追加**　ホームのよく使うツール、配置、表の列幅を別のブラウザーへ移せます。サービスで復元した後にブラウザーの配置を適用します。
- **33 · 改善**　プレビュー後 30 分以内に 1 回確定できます。参照先や関係するデータが変わった場合は再確認が必要です。
- **34 · 改善**　復元前に関係する原本と復旧用コピーを保管します。書き込みに失敗した場合は設定ファイルの復旧を試み、履歴はデータベースのトランザクションで統合します。
- **35 · 追加**　「ストレージの管理」で主なファイルのサイズとディスクの空き容量を確認し、現在の参照先のファイルと共有ファイルを区別できます。
- **36 · 追加**　解析キャッシュと 2 種類のホームプレビューを選び、再確認して削除できます。元ログ、履歴、マーク、バックアップ、使用量キャッシュは残ります。
- **37 · 改善**　削除前にファイルを再照合し、確認後に入れ替わったファイルは古い一覧から削除しません。

#### 38–44　タブを閉じた後の動作（7 件）

- **38 · 追加**　標準では最後のタブを閉じてから 5 秒待ち、受け付け済みの処理を終えてポートを解放します。
- **39 · 追加**　再読み込み、タブ切り替え、最小化、ほかのタブが残る場合は動作を続けます。待機中に開き直すと終了を取り消せます。
- **40 · 追加**　「データと履歴」で「バックグラウンドで実行を続ける」を有効にするとタブを閉じた後も収集できます。選択は各タブで共有し、フォルダーごとに保存します。OS の自動起動は設定しません。
- **41 · 改善**　ページを一度も開いていないコマンドライン起動では、通常の API 利用だけで終了タイマーは始まりません。
- **42 · 改善**　「安全に終了」では既定の追加読み込みを省きました。終了前の収集を選び、確認待ちのアーカイブが残っていれば、案内を表示して稼働を続けます。
- **43 · 改善**　新しい停止操作では進行中の書き込みを終えてから終了します。Windows では起動したサービスを照合し、時間がかかっても自動で強制終了しません。
- **44 · 修正**　3.x サービスの利用中は、ディスク上に新しいファイルがあってもホームと設定に稼働中のバージョンを表示します。

#### 45–54　ホームプレビュー・絞り込み・大規模な履歴（10 件）

- **45 · 修正**　起動時に新しいホームプレビューが古いキャッシュで上書きされる問題を修正しました。古い方が先に届いても新しい表示に切り替わります。
- **46 · 修正**　読み込み失敗時も新しいプレビューと不足の注意を残し、以前の統計で現在の表示を書き出すことを防ぎます。
- **47 · 改善**　履歴が利用でき、読み込みの問題が確認済みの上限超過だけなら、注意付きのプレビューを完全なものと分けて保存します。
- **48 · 修正**　30 秒ごとの使用量確認が全体収集と重なっても、全体収集で予定したキャッシュ保存が取り消されなくなりました。
- **49 · 改善**　長いセッションは指定期間に絞って読みます。記録の順序が乱れている場合は全件確認に戻ります。
- **50 · 改善**　プロジェクト、モデル、日付を切り替える際、計算条件が変わらない参照先全体の目標集計を再利用します。
- **51 · 改善**　起動時に検証済みキャッシュの再読込、同一記録の重複処理、完了した移行の繰り返しを減らし、確定前の検証を維持します。
- **52 · 改善**　大量の実行記録を分割して読み、元の順に戻して検証します。順序を確認できない場合は従来の読み方に戻します。
- **53 · 改善**　同じ集計で実行分析を見直す場合、確認済みのセッション間情報を再利用し、無関係な明細の再処理を減らします。
- **54 · 改善**　使用量キャッシュが上限を超えると確定した場合は大きなコピーを省き、ピーク時のメモリ需要を抑えます。

**3.0.0 から 3.3.1 への変更は全 54 件**。追加 28 件、改善 21 件、修正 5 件です。

### 3.0.0

月額と API 見積額の比較、リセット時刻ごとの週別集計、ヒートマップや月間レポートでの振り返りができます。ホームと更新処理を見直し、移行アシスタントも追加しました。番号はリリースノートと共通です。

#### 01–08　月額料金と API の見積もり（8 件）

- **01 · 追加**　支払った月額が API 見積額の何％に当たるか、差額はいくらかを表示します。単価が不足する場合や見積額が 0 の場合は比率を出しません。
- **02 · 追加**　暦月のほか、更新日と時刻で請求期間を区切れます。該当する日がない月は月末に合わせます。
- **03 · 追加**　期間ごとに支払額を入力できます。プラン変更や割引があった月も、その月の金額で比較できます。
- **04 · 追加**　直近 6 期間の使用量と見積額を並べて確認できます。全期間を現在選択中の標準単価で再計算します。
- **05 · 追加**　標準料金の累計見積額が月額に達した日、または到達までの残額を確認できます。
- **06 · 追加**　期間内のトークン数が多い上位 3 日から、使用量の多かったプロジェクトやタスクをたどれます。
- **07 · 追加**　為替レートを入力すると、円や人民元などで金額を確認できます。支払額の入力は米ドルです。
- **08 · 追加**　支払額とレートはこのブラウザー内で扱います。保存を選んだときだけ、ログの参照先と集計のタイムゾーンごとに記憶します。

#### 09–16　週別使用量と高速モード（8 件）

- **09 · 追加**　ログで照合できた 7 日間のリセット時刻で週を区切ります。週を開くと記録時点の利用率を確認できます。
- **10 · 追加**　過去または次回のリセット時刻を指定して、168 時間ずつに区切れます。ログの時刻も選べます。
- **11 · 追加**　タイムラインで週全体と請求期間に含まれる部分を濃淡で区別できます。
- **12 · 追加**　週全体と期間内のトークン数を比較し、期間内の入力、出力、高速利用分、API 見積額を確認できます。
- **13 · 追加**　重なる週には注意を表示し、照合できない使用量は別に集計します。各記録は期間合計に 1 回だけ含めます。
- **14 · 追加**　ログに基づき標準、Fast、Ultrafast、その他、不明に分けて集計します。判別できない記録は不明のままです。
- **15 · 追加**　プラン比較で標準料金と記録されたモード別料金を切り替えられます。単価不足を明示し、ホームの見積額は変えません。
- **16 · 追加**　高速化による見積増額と対象トークン数を表示します。標準・高速の両単価が分かる同じ記録だけで比較します。

#### 17–24　時間帯とタスクの比較（8 件）

- **17 · 追加**　「その他の期間」に直近 24 時間、過去 90 日間、今四半期を追加しました。直近 24 時間は日付をまたいで集計します。
- **18 · 改善**　直近 24 時間の表示ではタスク詳細、比較、CSV の集計時点が揃います。更新すると対象の時間帯も進みます。
- **19 · 追加**　「使用量の変化」と「モデル比較」で 2 つの期間を分単位で指定できます。月曜の午前と金曜の午後などを比較できます。
- **20 · 追加**　「時間帯別の使用量」で絞り込み結果を曜日と時刻のヒートマップに表示します。クリックや矢印キーで値を確認できます。
- **21 · 追加**　合計、入力、キャッシュ入力、出力、記録件数、API 見積額を切り替えられます。単価が不足する時間帯には斜線が付きます。
- **22 · 追加**　使用記録を時系列で 3 等分し、各区間の合計、平均・最大入力、キャッシュ比率、サブエージェントの割合を比較できます。
- **23 · 追加**　区間ごとにコンテキストの圧縮回数を確認できます。前後の記録を照合できる場合は入力の増減も表示します。
- **24 · 改善**　別タブでデータが更新されても、条件を保ったまま比較、プロジェクト詳細、年間レポートの集計を更新して再試行できます。

#### 25–31　月間レポートと共有（7 件）

- **25 · 追加**　「月間レポート」はプロジェクト、モデル、検索条件を引き継ぎ、暦月ごとの利用日数、タスク数またはセッション数、トークン数、見積額をまとめます。
- **26 · 追加**　使用量が最大の日を示します。日別の棒グラフからトークン数、見積額、単価不明のトークン数を確認できます。
- **27 · 追加**　月間レポートでは名称を初期状態で非表示にします。必要なら上位 5 件ずつのプロジェクト名とモデル名を加え、プレビューどおりにコピーまたは保存できます。
- **28 · 追加**　「使用量の概要をコピー」で範囲と集計結果だけを取り出せます。タスク名、パス、検索語は含みません。
- **29 · 追加**　合計・入力・出力の数値から、省略前の整数やドル見積額をコピーできます。クリップボードが使えないときは手動で選択できます。
- **30 · 改善**　画像を共有する前に、非表示になる名称と、画像に残る可能性があるモデル名、タイムゾーン、見積額を確認できます。
- **31 · 修正**　共有画像の料金順を修正し、料金が 0 と分かる項目を単価不明の項目より先に表示します。

#### 32–39　ホームの設定と絞り込み（8 件）

- **32 · 改善**　ホームから料金、プロジェクト、タスク、実行分析に移動できます。画面幅が狭いときは上部のナビゲーションを開きます。
- **33 · 改善**　日付と絞り込み条件を別々に開けます。Esc で閉じ、もう一度開いて入力を続けられます。
- **34 · 追加**　起動時に表示する期間を選べます。毎日の確認には今日、月末の振り返りには今月などを指定できます。
- **35 · 追加**　グラフ、タスク、プロジェクトのうち、最初に見たい項目を上に配置できます。
- **36 · 追加**　よく使うツールを最大 3 件、絞り込み欄の下に固定できます。
- **37 · 改善**　モデル分布の名前を押すとそのモデルだけに絞り込めます。もう一度押すと解除されます。
- **38 · 改善**　保存済みビューの削除時に対象を再確認します。確認中に選択が変わっても別のビューを削除しません。
- **39 · 改善**　初期設定で文字の大きさと濃さを確認できます。チュートリアルにプラン比較、月間レポート、更新、バックアップの使い方を加えました。

#### 40–47　グラフと表の読みやすさ（8 件）

- **40 · 改善**　1 日なら内訳、複数日なら日別推移を最初に表示します。ページ内でそれぞれのグラフ選択を記憶します。
- **41 · 改善**　内訳ではキャッシュ分と推論分の重複を防ぎます。キャッシュ分析が有効で書き込み記録があれば、書き込み分も分けて表示します。
- **42 · 改善**　単価が不足している場合は料金の内訳やモデル別の割合を表示せず、判明分の小計に「≥」を付けます。
- **43 · 追加**　プロジェクトとタスクで並び順を別々に記憶します。プロジェクトはタスク数順、タスクはトークン数順にできます。
- **44 · 追加**　同じタブで再読み込みしたとき、参照先と日付が一致すればタスクのページと閲覧位置の復元を試みます。
- **45 · 改善**　プロジェクトや比較画面ではトークン数と金額を別々の行に揃え、大きな数値も読みやすくしました。
- **46 · 改善**　狭い画面ではタスク名やボタンの幅を確保します。列が収まらない場合は表の中を横にスクロールできます。
- **47 · 改善**　ログなし、使用記録なし、対象日の記録なし、条件に合う記録なしを区別して案内します。

#### 48–53　更新状況と明細の読み込み（6 件）

- **48 · 改善**　更新中も前回の集計を閲覧できます。キャッシュのプレビュー、読み取り中、最新の集計を区別して表示します。
- **49 · 追加**　更新時刻を押すとログの読み取り、集計、バックグラウンド処理の進捗が分かります。応答、解析、画面更新の所要時間も確認できます。
- **50 · 改善**　使用量だけの確認と前回の全件収集を分けて表示します。バックアップ前に再収集が必要か判断できます。
- **51 · 追加**　分析に時間がかかるときは「待機をやめる」で操作に戻れます。実行中のバックグラウンド収集は続けられます。
- **52 · 改善**　実行分析では概要を先に表示し、入力の推移はセッションを開いたときに取得します。最初の受信量を抑えます。
- **53 · 改善**　ターンを開くとリクエストの明細を 25 件ずつ取得します。件数が多い場合もページごとに読めます。

#### 54–61　大量の履歴と起動処理（8 件）

- **54 · 改善**　ログの追記時は検証済みの記録を再利用し、影響を受けたセッションを読み直します。判断できない場合は全体を確認します。
- **55 · 改善**　使用量と実行記録が同じ位置から追記分を読む場合は 1 回の読み取りを共有し、検証結果が異なる場合は個別に読み直します。
- **56 · 改善**　短い期間や単一タスクを調べるときは関連する記録を優先し、無関係な履歴の繰り返し展開を減らします。
- **57 · 改善**　条件の切り替えでは確認済みの日付分類を再利用し、現在の条件、集計時点、単価で集計し直します。
- **58 · 改善**　大量の履歴を再計算する際、各記録の料金項目を 1 回ずつ読み取り、重複処理を減らします。
- **59 · 改善**　クラシックモードではホームやタスクの読み込み時に、非表示の料金・目標・実行分析の計算を省きます。収集設定は維持します。
- **60 · 改善**　履歴管理の状態はホームの起動時に先読みせず、「データと履歴」を開いたときに確認します。
- **61 · 改善**　Windows ではサービスの起動とプロセスの確認を並行して行い、停止前に対象を再確認します。

#### 62–66　更新の不具合修正（5 件）

- **62 · 修正**　追記中のログと上限を超えたアーカイブが重なると、古い集計のままになる問題を修正しました。読み取れない部分は引き続き表示します。
- **63 · 修正**　実行記録の処理中に追記があると読み取りに失敗する問題を修正しました。確認できた位置までを処理し、続きは次回読み取ります。
- **64 · 修正**　自動確認中でも手動更新を 1 回受け付けます。連打しても待ち行列が増えません。
- **65 · 修正**　起動直後の自動確認で全件収集が必要になった際、同じログを二重に走査する問題を修正しました。
- **66 · 修正**　遅れて届いた結果が新しい条件を上書きするのを防ぎます。適用前の日付入力も更新時に保持します。

#### 67–75　機能設定と移行（9 件）

- **67 · 改善**　個別の表示設定が 25 項目から 40 項目に増えました。必要なグラフやレポートを選べます。クラシックモードを解除すると元の選択に戻ります。
- **68 · 追加**　更新案内から機能管理や移行アシスタントへ移動できます。案内を閉じた後も設定で読み返せます。
- **69 · 追加**　移行アシスタントで履歴、料金表、旧設定、マークを個別に確認し、必要なものだけを取り込めます。
- **70 · 追加**　言語、タイムゾーン、保存済みビュー、非表示の機能などを確認してから現在の設定を置き換えます。
- **71 · 追加**　同じ端末・ユーザー・参照先のお気に入り、固定、タグ、メモを補えます。競合時は現在の内容を残します。
- **72 · 追加**　設定やマークを適用する前に、現在のファイルを元の状態でバックアップします。
- **73 · 追加**　プレビュー後に参照先や適用先のファイルが変わると再確認を求めます。同じ確認を使った二重適用も防ぎます。
- **74 · 改善**　あるタブで設定を復元した後、別のタブから古い設定を保存しようとすると再読み込みを案内します。
- **75 · 追加**　このコピーの履歴、書き込みログ、各キャッシュの容量を確認できます。元のログとバックアップは対象外です。

**2.1.0 から 3.0.0 への変更は全 75 件**。追加 41 件、改善 28 件、修正 6 件です。

### 2.1.0

- クラシックモードと 25 項目の表示設定を追加しました。よく使う項目を選び、いつでも元の選択に戻せます。
- 絞り込み条件を保存し、同じ長さの連続する 2 期間を比較して、モデル別・プロジェクト別に変化をたどれます。最近初めて記録されたモデルの表示、年間ヒートマップ、年間レポートも追加しました。
- タスクのお気に入り、プロジェクトのピン留め、タグ、メモに対応しました。データ状態の確認、任意の自動バックアップ、画面からの安全な終了も利用できます。
- 内蔵料金表に GPT-6.3 Astra、GPT-6.2 Astra、GPT-6.2 Sol、GPT-6.1 Terra を追加し、GPT-5.6 Sol の推計単価を更新しました。
- 検証済みのログ解析結果を再起動後も再利用できます。上限を超える圧縮ログが 1 件あると更新全体が止まる場合があったため修正しました。記録の欠落は引き続き警告します。

### 2.0.0

- 分析の概要を追加しました。絞り込み条件に応じた使用量と費用推計、上位タスクとモデル、失敗・中断したターン、記録されたツール時間、記録の関連付けをまとめて表示し、詳細へ移動できます。
- 自動更新の重複読み込みを減らし、閲覧・操作中は新しい結果の表示を後に回せるようにしました。確認状況と経過時間も表示します。
- 大規模な履歴のバックアップと復元、圧縮されたログの読み取り、CSV と画面のデータが一致しない問題を修正しました。

### 1.9.0

履歴の保存とバックアップ・復元、7 項目の実行分析、統計タイムゾーン設定を追加しました。自動更新、タスク詳細、絞り込み、読みやすさの設定を改善しました。

### 1.8.0

Windows x64 と GNU/Linux x64 版を提供しました。API 費用推計、価格表の取り込み、キャッシュ費用分析、モデルシミュレーション、使用量目標、エージェント構造に対応しました。
