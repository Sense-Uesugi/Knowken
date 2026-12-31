# Knowken 3.3.1

[简体中文](#zh-cn) · [English](#en) · [日本語](#ja)

[Windows x64 · ZIP](https://github.com/Sense-Uesugi/Knowken/releases/download/v3.3.1/Knowken-3.3.1-windows-x64.zip) · [GNU/Linux x64 · tar.gz](https://github.com/Sense-Uesugi/Knowken/releases/download/v3.3.1/Knowken-3.3.1-linux-x64.tar.gz)

<a name="zh-cn"></a>

## 简体中文

**查清 Codex 的 Token 花在了哪里，算算这期套餐相当于按 API 价格打几折。**

Knowken 是 Sense 开发的本地用量面板。它只读电脑上的 Codex 日志，在浏览器里展示统计结果。无需 API Key，无需安装 Node.js，可离线使用。

**[所有发行版本](https://github.com/Sense-Uesugi/Knowken/releases)** · [使用说明](USAGE.txt) · [完整更新记录](CHANGELOG.md) · [关于与数据范围](ABOUT.md)

### 第一次使用

1. 下载对应压缩包，完整解压到可写的新目录。Windows 双击 `Knowken.exe`，Linux 在解压目录执行 `./Knowken`。
2. 选择语言、字号和文字深浅。看到首页后，试着选“今天”，点一个项目，再打开一条任务。
3. 想查月费就打开 **套餐对比**，想只看 Token 就到 **设置 → 功能管理** 开启 **经典模式**。

从 3.0.0 升级时，先导出历史和自定义价格，选择 **安全退出**，保留旧目录。新版打开 **设置 → 数据与历史 → 升级迁移助手**，逐项预览后导入。

### 主要功能

| 我想做什么 | 可以怎么查 |
| --- | --- |
| 查昨天为什么用量这么高 | 从逐日图找到高峰，按项目、模型和任务筛选。展开任务时间线，看主代理与子代理分别用了多少。 |
| 估算相同工作量要花多少钱 | 分开看普通输入、缓存和输出费用。可导入价格表，模拟换模型后的估价，找出未计价记录。 |
| 衡量套餐值不值 | 按续费日填写各期实付金额，对照六期趋势、估价达到月费的日期、每周用量和加速差额。 |
| 看懂一次长任务 | 在任务里刷新分析，按模型切换、输入变化和压缩等事件分段，对照每段的用量、请求和输入峰值。可展开轮次检查工具耗时与失败。 |
| 比较不同工作习惯 | 选两段日期和时分，对照项目、模型的变化。用时段热力图找出常用时段，按天、周或月设置目标。 |
| 整理自己的工作记录 | 保存筛选，置顶项目，收藏任务，添加标签和备注。导出 CSV、分享图片，或生成月报与年报。 |
| 电脑里缺了部分旧日志 | 在数据健康中核验超限归档，确认后只补缺项。用个人备份带走历史、设置和布局，另可定期自动备份历史。 |

### 3.3.1 更新了什么

从 **用量变化** 看是记录变多还是输入变长，再点开任务或小时段，沿原筛选查到单条记录。遇到大归档可先核验再补全。换机时，可把六类数据按需保存到一个明文文件。首页会保留较新的预览，反复筛选时减少重复计算。

**关页行为有变化。** 最后一页关闭 5 秒后，服务默认处理完在途请求和写入再退出。想让历史继续采集，在 **设置 → 数据与历史** 打开 **后台常驻** 并保持历史采集开启。

**共 54 项改动，含 28 项新增、21 项改进和 5 项修复。** [查看发布说明与实测](https://github.com/Sense-Uesugi/Knowken/releases/tag/v3.3.1) · [按编号查看全部变化](CHANGELOG.md)

<details>
<summary>查看全部 40 项功能开关</summary>

在 **设置 → 功能管理** 中选择。

| 分组 | 具体功能 |
| --- | --- |
| 首页 (6) | 新模型标记、区间对比、项目统计表、已保存视图、用量提醒、自动刷新入口 |
| 阅读与快捷操作 (4) | 自定义首页与常用工具、更多日期与自定义时段对比、记住排序和阅读位置、复制用量摘要与卡片数值 |
| 深入分析 (8) | 用量变化、模型对比、项目详情、运行与用量分析、长任务分阶段分析、任务时间线、代理结构、时段热力图 |
| 费用工具 (5) | API 费用与价格表、套餐对比与周用量、缓存与费用分析、模型费用模拟、未计价提醒 |
| 套餐详情 (5) | 六期趋势与月费进度、高峰日与任务明细、周窗口时间轴与重置切换、加速额外费用、手动汇率换算 |
| 整理与分享 (6) | 月度报告、收藏、置顶与标注、年度热力图、年度报告、分享图片、导出 CSV |
| 本机管理入口 (6) | 数据健康与诊断、长期历史与恢复、本机备份设置、安全退出、升级迁移助手、版本更新说明 |

</details>

### 先分清这三个数字

- **Token 总量**等于输入加输出。缓存已在输入内，推理已在输出内。
- **套餐折扣**按当前来源的全部已记录用量计算，可能涉及多个账号。例如，月费 20 美元、同量标准 API 估价 100 美元，相当于 2 折。缺价或估价为零时不算折扣。
- **每周用量**按日志或自定重置时间归类。额度百分比只反映日志记录的时点，不能据此计算现在还剩多少额度。

分享前检查预览。个人备份和完整历史备份可能带有任务标题和本机路径，请自行保管。

---

<a name="en"></a>

## English

**Find out where your Codex tokens went and compare your plan payment with estimated API costs.**

Knowken is a local dashboard by Sense. It reads Codex logs on your computer without changing them and displays the results in your browser. It works offline with no API key or separate Node.js installation.

**[All releases](https://github.com/Sense-Uesugi/Knowken/releases)** · [User guide](USAGE.txt) · [All changes](CHANGELOG.md) · [About and data scope](ABOUT.md)

### Start here

1. Extract the entire archive to a new writable folder. Double-click `Knowken.exe` on Windows or run `./Knowken` in the extracted directory on Linux.
2. Choose your language, text size and contrast. Try selecting today, opening a project and inspecting a task.
3. Open **Plan comparison** to check your payment. For tokens alone, turn on **Classic mode** in **Settings → Features**.

Upgrading from 3.0.0? Export history and custom rates, use **Safe shutdown** and keep the old folder. In the new copy, preview each import under **Settings → Data and history → Upgrade assistant**.

### What you can do

| Question | Where to start |
| --- | --- |
| What caused yesterday’s spike? | Find a busy day on the chart, filter by project, model or task and follow the timeline to the main agent and subagents. |
| How much might this work cost? | Inspect input, cache and output costs. Import rates, try a different model in the simulator and find records with missing prices. |
| How does my plan compare? | Set a renewal date and enter actual payments. Review six cycles, the day estimates reached the payment, weekly tokens and speed premiums. |
| What happened during a long task? | Refresh task analysis. Compare usage, requests and peak input around model switches and compactions. Open turns to inspect tool durations and failures. |
| When do I use the most? | Compare two time windows by project or model. Explore weekdays and hours. Set daily, weekly or monthly goals. |
| How can I organize and share my work? | Save filters, pin projects and add favorites, tags or notes. Export CSV, share images and prepare monthly or yearly reports. |
| What if older logs are missing? | Review oversized archives in Data health and confirm missing records. Move history, settings and layout in a personal backup. Automatic history backups are optional. |

### What changed in 3.3.1

Open **Usage changes** to see whether you logged more records or used longer inputs. Follow a task or hour down to a single record with the same filters. Check large archives before recovering gaps. Move up to six categories in one unencrypted file. Startup keeps newer previews and filters reuse more work.

**Closing the last tab now starts a five-second timer.** By default, Knowken then finishes pending requests and writes before stopping. To keep collecting, enable **Keep running in the background** under **Settings → Data and history** and leave history collection on.

**54 changes in total, including 28 additions, 21 improvements and 5 fixes.** [Release notes and measurements](https://github.com/Sense-Uesugi/Knowken/releases/tag/v3.3.1) · [Browse the numbered list](CHANGELOG.md)

<details>
<summary>Explore all 40 feature controls</summary>

Choose in **Settings → Features**.

| Group | Controls |
| --- | --- |
| Dashboard (6) | New model badges · Period comparison · Project table · Saved views · Usage goals · Auto-refresh control |
| Reading and shortcuts (4) | Dashboard layout and pins · More dates and custom comparisons · Remember sorting and reading position · Copy summaries and card values |
| Analysis (8) | Usage changes · Model comparison · Project details · Activity analysis · Task stages · Task timeline · Agent tree · Usage by hour |
| Costs (5) | API costs and rates · Plan comparison and weekly usage · Cache and cost analysis · Cost simulator · Unpriced usage alerts |
| Plan details (5) | Six periods and payment progress · Peak days and task details · Weekly timeline and reset controls · Extra cost of acceleration · Manual currency conversion |
| Organize and share (6) | Monthly report · Favorites, pins and notes · Yearly heatmap · Year in review · Share images · Export CSV |
| Local controls (6) | Health and diagnostics · History and restore · Backup settings · Safe shutdown · Upgrade assistant · What’s new |

</details>

### Reading the numbers

- **Total tokens** are input plus output. Cached tokens are part of input, and reasoning tokens are part of output.
- **Plan comparison** uses all recorded usage in the selected source, possibly across accounts. A USD 20 payment against a USD 100 Standard API estimate is 20% of the estimate. Missing prices or a zero estimate prevent a ratio.
- **Weekly usage** follows logged or manual resets. A recorded quota percentage cannot tell you how much is left right now.

Check previews before sharing. Keep personal and history backups private because they can include task titles and local paths.

---

<a name="ja"></a>

## 日本語

**Codex のトークンをどこで使ったかを調べ、月額と API 料金の見積額を比較できます。**

Knowken は Sense が開発したローカルの使用量ダッシュボードです。パソコンにある Codex のログを変更せずに読み取り、ブラウザーに集計結果を表示します。API キーや Node.js の別途インストールは不要で、オフラインで使えます。

**[リリース一覧](https://github.com/Sense-Uesugi/Knowken/releases)** · [使い方](USAGE.txt) · [更新履歴](CHANGELOG.md) · [製品情報と集計範囲](ABOUT.md)

### 初めて使うとき

1. 書き込み可能な新しいフォルダーにすべて展開します。Windows は `Knowken.exe` をダブルクリックし、Linux は展開先で `./Knowken` を実行します。
2. 言語、文字サイズ、文字の濃さを選びます。ホームで今日を選び、プロジェクトやタスクの詳細を開いてみてください。
3. 支払額を比べるには **プラン比較** を開きます。基本の使用量だけを見るには **設定 → 機能管理** で **クラシックモード** を有効にします。

3.0.0 から移行する場合は、履歴とカスタム料金表を保存して **安全に終了** を選び、旧フォルダーを残します。新版では **設定 → データと履歴 → 移行アシスタント** で項目ごとに確認してから取り込みます。

### 主な機能

| 知りたいこと | 調べ方 |
| --- | --- |
| 昨日の使用量が多かった理由は？ | 日別グラフで使用量の多い日を探し、プロジェクト、モデル、タスクで絞り込みます。タイムラインから親子のエージェントの使用量をたどれます。 |
| 同じ作業を API で行うといくら？ | 入力、キャッシュ、出力の料金を確認します。料金表の取り込み、別モデルでの試算、単価不明の記録の確認ができます。 |
| 月額と比べてどうだった？ | 更新日と支払額を入力し、6 期間の推移、見積額が月額に達した日、週別使用量、高速化の差額を確認します。 |
| 長いタスクで何が起きた？ | タスク分析を更新し、モデル変更や圧縮で区切った各区間の使用量、リクエスト、入力のピークを比べます。各ターンでツールの所要時間や失敗を確認できます。 |
| いつよく使う？ | 任意の 2 期間をプロジェクト別・モデル別に比較できます。曜日や時間帯の傾向を見て、日・週・月の目標も設定できます。 |
| 記録を整理して共有したい | 条件の保存、プロジェクトの固定、お気に入り、タグ、メモが使えます。CSV、共有画像、月間・年間レポートを作成できます。 |
| 古いログが見当たらない | データの状態で大きなアーカイブを確認して不足分を補います。個人バックアップで履歴、設定、配置を移せます。履歴の自動バックアップも選べます。 |

### 3.3.1 の変更点

「使用量の変化」で件数と入力の長さの影響を確認し、タスクや時間帯から同じ条件で個別の記録をたどれます。大きなアーカイブの不足分を補い、6 種類のデータから必要なものを選び、暗号化されていないファイルに保存できます。起動時には新しいプレビューを保ち、絞り込み時の重複計算を減らしました。

**最後のタブを閉じた後の動作が変わります。** 標準では 5 秒待ち、処理中の要求や書き込みを終えてから終了します。収集を続けるには **設定 → データと履歴 → バックグラウンドで実行を続ける** と履歴収集の両方を有効にします。

**全 54 件の変更です。内訳は追加 28 件、改善 21 件、修正 5 件です。** [リリースノートと測定結果](https://github.com/Sense-Uesugi/Knowken/releases/tag/v3.3.1) · [番号順にすべて見る](CHANGELOG.md)

<details>
<summary>機能設定の全 40 項目を見る</summary>

**設定 → 機能管理** で選べます。

| グループ | 機能 |
| --- | --- |
| ホーム (6) | 新規モデルの表示、期間比較、プロジェクト一覧、保存済みビュー、使用量の目標、自動更新の表示 |
| 表示とショートカット (4) | ホームの配置と固定ツール、その他の期間と時間指定比較、並び順と閲覧位置を記憶、使用量の概要とカードの数値をコピー |
| 詳細分析 (8) | 使用量の変化、モデル比較、プロジェクト詳細、実行と使用量の分析、長いタスクの段階別分析、タイムライン、エージェント構成、時間帯別の使用量 |
| 料金ツール (5) | API 費用と料金表、プラン比較と週別使用量、キャッシュと費用分析、費用シミュレーション、料金不明の通知 |
| プランの詳細 (5) | 6 期間の推移と月額の進捗、ピーク日とタスク明細、週別タイムラインとリセット切替、高速利用の追加費用、手動の為替換算 |
| 整理と共有 (6) | 月間レポート、お気に入り、ピン、メモ、年間ヒートマップ、年間レポート、画像の共有、CSV 出力 |
| ローカル管理の表示 (6) | データ状態と診断、履歴と復元、バックアップ設定、安全に終了、移行アシスタント、更新内容 |

</details>

### 数字の見方

- **合計トークン数** は入力と出力の合計です。キャッシュ分は入力に、推論分は出力に含まれます。
- **プラン比較** は参照先全体の記録が対象で、複数アカウントが含まれる場合があります。月額 20 ドル、標準 API 見積額 100 ドルなら支払額は見積額の 20% です。単価不足や見積額が 0 の場合は比率を出しません。
- **週別使用量** はログまたは指定したリセット時刻で区切ります。記録された利用率から現在の残り利用枠は分かりません。

共有する前にプレビューを確認してください。個人バックアップや履歴バックアップにはタスク名やパスが含まれる場合があるため、手元で保管してください。
