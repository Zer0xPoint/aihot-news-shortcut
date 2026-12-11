# AIHOT 每日 AI 新闻推送（快捷指令）

用 Apple「快捷指令」+ 本机 Apple Intelligence 模型，每天自动拉取 [AIHOT（aihotnews.org）](https://aihotnews.org) 的 AI 新闻，生成分区摘要推送。

- 数据源：AIHOT 公开 API（`/api/v1/agent/daily`、`/latest`、`/latest?window=7d`）
- 模型：本机 Apple Intelligence（On-Device），新闻内容不出设备
- 输出：Markdown 渲染，链接可点击，Quick Look 窗口展示，宽度可调
- 平台：iPhone / iPad / Mac（需支持 Apple Intelligence 的机型与系统）

## 它能做什么

一次运行生成三段内容，拼接成一条推送：

1. **日报**：当天最重要的 AI 新闻
2. **过去 24 小时**：最近一天的重点
3. **最近 7 天**：一周趋势与事件

每段先给一句结论，再逐条列出：标题（可点链接）、来源、北京时间、关键摘要。

## 安装

**方式一：iCloud 链接（推荐，一键导入）**

<!-- TODO: 维护者在设备「快捷指令」App 内分享本快捷指令，生成 iCloud 链接后填入此处 -->
iCloud 链接：_（待生成，见下方说明）_

**方式二：直接导入文件**

1. 下载 [`shortcut/AIHOT-Daily-Digest-signed.shortcut`](shortcut/AIHOT-Daily-Digest-signed.shortcut)。
2. 在 iPhone / iPad / Mac 上打开（AirDrop、隔空投送、邮件附件均可）。
3. 点「添加快捷指令」。
4. 首次运行前，确认三个「使用模型」动作的模型为「本机 / On-Device」（本仓库生成时已锁定为本机，一般无需改动）。

### 生成 iCloud 分享链接（维护者）

`.shortcut` 文件的 iCloud 链接需在设备的「快捷指令」App 内生成（命令行无法生成）：

1. 把 `AIHOT-Daily-Digest-signed.shortcut` 导入到任一设备。
2. 在「快捷指令」App 中长按该快捷指令 →「分享」。
3. 选择「拷贝 iCloud 链接」，得到形如 `https://www.icloud.com/shortcuts/<ID>` 的链接。
4. 把链接填入本 README 上方占位处，并 commit。

> 提示：如果设备上已有同名快捷指令，请先删除旧的再导入，否则导入可能被静默跳过。

## 自动生成（可选）

在「快捷指令」App 的「自动化」标签页，新建个人自动化：

- 触发条件：「每天」→ 设定时间（如 09:00）
- 动作：运行「AIHOT 每日 AI 新闻推送」

## 自行生成 / 修改

`scripts/build_shortcut.py` 是生成脚本，用 Python 3 标准库生成 `.shortcut`（plist）。

```bash
python3 scripts/build_shortcut.py out.shortcut
```

修改提示词、接口地址、排版后重新运行即可。生成逻辑的关键点（UTF-16 索引、变量接线、on-device 模型值等）见脚本内注释。

## 隐私说明

- 新闻拉取自 AIHOT 公开接口，匿名只读，无需 API Key。
- 摘要由本机 Apple Intelligence 模型生成，新闻内容不上传云端。
- 本快捷指令不包含任何账号、密钥或个人信息。

## 数据源与许可

- 新闻数据来自 [AIHOT](https://aihotnews.org)，其内容与第三方信源归原作者所有。
- 本仓库代码以 MIT 许可发布，见 [LICENSE](LICENSE)。AIHOT 服务与数据不在本许可范围内。

## 参与

欢迎提 Issue / PR：改进提示词、增加分区、适配更多平台、修正排版等。