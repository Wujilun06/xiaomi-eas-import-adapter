<div align="center">

# 杭电本科课表适配器

用小爱课程表开发者工具，把杭州电子科技大学本科正方教务系统的个人课表导入小爱课程表。

<p>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Wujilun06/xiaomi-eas-import-adapter" alt="软件许可证 MIT" /></a>
</p>

<p>
  <a href="#安装">安装</a> ·
  <a href="#使用">使用</a> ·
  <a href="#解析规则">解析规则</a> ·
  <a href="#本地验证">本地验证</a> ·
  <a href="#常见问题">常见问题</a>
</p>

</div>

## 目录

- [安全](#安全)
- [安装](#安装)
- [使用](#使用)
- [解析规则](#解析规则)
- [本地验证](#本地验证)
- [常见问题](#常见问题)
- [致谢](#致谢)
- [贡献](#贡献)
- [许可证](#许可证)

## 安全

请在教务 WebView 中自行登录。脚本复用当前会话，无需 private_config.json，也无需把密码或 Cookie 写进代码。

**课表会交给平台服务端解析。** 接口没有返回有效课程时，Provider 可能发送当前页的完整 HTML。开始导入前先确认页面是目标学期的个人课表。不要把真实课表、学号、页面源码或登录截图附在 Issue 中。

## 安装

### 依赖

- 在 Chrome 或 Edge 中安装[小爱课程表开发者工具](https://open-schedule-prod.ai.xiaomi.com/)。使用解压包时，在扩展管理页开启开发者模式并加载扩展目录。
- 需要小米开发者账号和可登录杭电本科教务（域名 newjw.hdu.edu.cn）的账号。研究生教务不在适配范围内。
- 本地验证需要 Node.js。三个脚本由平台注入，无需安装 npm 包或搭建后端。

```powershell
git clone https://github.com/Wujilun06/xiaomi-eas-import-adapter.git
cd xiaomi-eas-import-adapter
```

1. 在开发者工具中新建学校项目，选择「杭州电子科技大学」和「本科教务(正方)」。
2. 分别将 [provider.js](provider.js)、[parser.js](parser.js) 和 [timer.js](timer.js) 的完整内容粘贴到相应入口。保留辅助函数，文件末行不要追加分号。
3. [manifest.json](manifest.json) 使用 schema v4 和 `xiaoai-legacy`。提交审核前，将 `developer`、`schoolIds` 和 `sources.repository` 换成真实的开发者标识、平台分配的学校 ID 和源码地址。仓库内的教程目录仅供参考。

## 使用

登录后打开「个人课表查询」，先切到要导入的学期，再从开发者工具启动本地测试。学年填起始年份。以下示例对应 2025–2026 学年下学期。

```text
学年  2025
学期  2
```

| 学期 | 输入 | 正方参数 `xqm` |
| --- | --- | --- |
| 上学期 | 1 | 3 |
| 下学期 | 2 | 12 |
| 短学期 | 3 | 16 |

在预览里核对课程数、单双周、教室和周末课程。按校历确认开学日期，再在真机上验证导入结果。清单中的 `semesterStartPolicy` 负责提示填写开学日期。

## 解析规则

| 入口 | 环境 | 输入与结果 |
| --- | --- | --- |
| `scheduleHtmlProvider()` | 教务 WebView | 通过 `AIScheduleTools` 获取学年和学期，携带当前会话向同源接口提交请求，返回 JSON 字符串或页面 HTML |
| `scheduleHtmlParser(courseText)` | 平台服务端 | 按顺序尝试非空 `kbList`、列表视图 `#kblist_table`、网格视图 `#kbgrid_table_0`，避免重复导入 |
| `scheduleTimer(args)` | 教务 WebView | 读取 `args.parserRes`，取最大周次，缺省 20 周。有周六或周日课程时显示周末 |

课程字段为 `name`、`position`、`teacher`、`weeks`、`day` 和 `sections`。星期一至日对应 1–7，地点只取教室。第 1–5 节在上午，第 6–9 节在下午，第 10–12 节在晚上。

例如，`1-6周(单)` 表示第 1、3、5 周，`1-2周,9-10周` 表示第 1、2、9、10 周。单双周标记按整个字段生效。缺少周次的课程会跳过。若教务改版，先检查 `xq_N` 分组、`festival` 节次和 `timetable_con` 文本，再核对 `WEEK_MAP` 和字段正则。迁移到其他学校还需同步调整清单里的域名、系统类型和学校 ID。

## 本地验证

在仓库根目录运行：

```powershell
node --check provider.js
node --check parser.js
node --check timer.js
node --check test_parser.js
node test_parser.js
```

[测试脚本](test_parser.js) 的合成 JSON 包含三条记录，应保留两门课。脚本还会查找本机课表并打印课程详情。未找到样本时会跳过 HTML 验证。使用脱敏的 `sample_schedule.html` 时，注意现有断言要求 15 门课且字段完整。

修改入口后，用最终文件字节重新计算 SHA-256，核对清单中的 `files`，再做平台预览和真机测试。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath provider.js, parser.js, timer.js
```

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| 返回 HTML 或学期不对 | 接口未命中时会读取当前页。先切换页面学期，确认登录仍有效，再重新导入。 |
| 接口查询不到课表 | 保留当前地址的 `gnmkdm`。杭电个人课表页曾使用 `N253508`，脚本只在缺失时回退到 `N2151`。 |
| 出现 `USER_SCRIPTS_NOT_ENABLED` | 在浏览器扩展详情中检查用户脚本权限，重新加载扩展和教务页。 |
| 本地能跑，真机找不到函数 | 核对平台注入范围、入口名及末行分号。必要时在真机用 VConsole 排查，提审前移除调试代码。 |

## 致谢

感谢小爱课程表开发者平台、杭电正方教务系统及分享适配示例的开发者。参见[平台帮助](https://open-schedule-prod.ai.xiaomi.com/docs/#/help/)、[开发者资源库](https://open-schedule-prod.ai.xiaomi.com/docs/#/assets/)和[更新日志](https://open-schedule-prod.ai.xiaomi.com/docs/#/release/)。

## 贡献

在 [Issues](https://github.com/Wujilun06/xiaomi-eas-import-adapter/issues) 提问时，请附上输入格式、脱敏样例和预期输出。计划提交 PR 时请先讨论适配范围，附上合成用例和平台验证结果。仓库未单独公布 PR 接收规则。

## 许可证

适配器原创代码采用 [MIT 许可证](LICENSE)，© 2026 Wujilun06。随附的第三方开发者工具、图标及教程不在此授权范围内。
