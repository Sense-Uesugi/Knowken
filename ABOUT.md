# Knowken 3.3.1 · 关于 / About / 製品情報

[简体中文](#zh-cn) · [English](#en) · [日本語](#ja)

<a name="zh-cn"></a>

## 简体中文

**Knowken 是 Sense 开发的本地 Codex 用量面板。** 你可以从一个月的总用量查到某天的一条任务，比较套餐与 API 估价，或把结果整理成可分享的报告。

| 关心的事 | Knowken 如何处理 |
| --- | --- |
| 在哪儿运行 | Windows x64 或 GNU/Linux x64。自带运行环境，浏览器连接本机服务。支持简体中文、English、日本語。 |
| 从哪里取数 | 只读本机 Codex 的会话和归档日志，合并当前来源已保存的历史。无需 API Key，不会自动同步其他设备。 |
| 数字代表什么 | Token 总量是输入加输出。API 金额按本地价格表估算。套餐对比可能包含同一来源里的多个账号。额度只显示日志记录的快照。 |
| 保存了什么 | 历史、偏好和标记等文件保存在当前副本的 `.local/`。选择记住的月费和汇率、首页布局等保存在当前浏览器。 |
| 分享时注意什么 | 个人备份、历史备份和 CSV 可能包含可识别信息。图片和月报有预览。分享前检查名称、日期、时区和估价。 |

3.3.1 支持精确追溯、按运行事件分段、归档核验和个人备份。个人备份是明文文件，可能包含标题、路径、搜索词和备注。月费与汇率不在其中。操作方法见[使用说明](USAGE.txt)。[项目主页](https://github.com/Sense-Uesugi/Knowken) · [发行版本](https://github.com/Sense-Uesugi/Knowken/releases) · [第三方组件](THIRD-PARTY-NOTICES.txt)

<a name="en"></a>

## English

**Knowken is a local Codex usage dashboard by Sense.** Follow a monthly total down to one task on a busy day, compare a subscription payment with estimated API costs or prepare a report to share.

| Question | How it works |
| --- | --- |
| Where does it run? | Windows x64 or GNU/Linux x64, with a bundled runtime. Your browser connects to a local service. The interface supports Simplified Chinese, English and Japanese. |
| What does it read? | Local Codex session and archive logs, opened read-only, plus saved history for the current source. No API key or automatic cross-device sync. |
| What do the figures mean? | Tokens are input plus output. API costs use local rates. Plan comparison can include several accounts in one source. Quota figures are recorded snapshots. |
| What is saved? | History, preferences and marks live under `.local/` in this copy. Saved payments, exchange rates and dashboard layout stay in this browser. |
| What should I check before sharing? | Personal backups, history backups and CSV may contain identifying information. Preview images and monthly reports for names, dates, time zone and estimates. |

3.3.1 adds record tracing, task phases, archive verification and personal backups. Personal backups are unencrypted and can contain titles, paths, searches and notes. They exclude payments and exchange rates. See the [user guide](USAGE.txt). [Project](https://github.com/Sense-Uesugi/Knowken) · [Releases](https://github.com/Sense-Uesugi/Knowken/releases) · [Third-party components](THIRD-PARTY-NOTICES.txt)

<a name="ja"></a>

## 日本語

**Knowken は Sense が開発した Codex 用のローカル使用量ダッシュボードです。** 月の合計から特定の日のタスクをたどったり、月額と API 見積額を比べたり、共有用のレポートを作成したりできます。

| 確認したいこと | 仕組み |
| --- | --- |
| 動作環境 | Windows x64 または GNU/Linux x64。実行環境は同梱され、ブラウザーから端末内のサービスに接続します。簡体字中国語、英語、日本語に対応します。 |
| データの参照先 | 端末内の Codex のセッションとアーカイブのログを読み取り専用で開き、現在の参照先の保存済み履歴と合わせます。API キーは不要で、端末間の自動同期は行いません。 |
| 数字の意味 | 合計は入力と出力の合計です。API 料金はローカルの料金表で試算します。プラン比較に複数アカウントが含まれる場合があります。利用率は記録時点の値です。 |
| 保存先 | 履歴、設定、マークなどはこのコピーの `.local/` に保存します。保存を選んだ支払額や為替レート、ホームの配置はブラウザーに残ります。 |
| 共有時の注意 | 個人バックアップ、履歴バックアップ、CSV には個人を特定できる情報が含まれる場合があります。画像や月間レポートはプレビューで名称、日付、タイムゾーン、見積額を確認してください。 |

3.3.1 は個別記録の追跡、実行記録による区間分け、アーカイブの確認、個人バックアップに対応します。個人バックアップは暗号化されず、タイトル、パス、検索語、メモが入る場合があります。支払額と為替レートは含みません。[使い方](USAGE.txt) · [プロジェクト](https://github.com/Sense-Uesugi/Knowken) · [リリース](https://github.com/Sense-Uesugi/Knowken/releases) · [サードパーティーの情報](THIRD-PARTY-NOTICES.txt)
