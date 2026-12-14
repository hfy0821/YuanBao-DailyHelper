# 元宝助手 · iOS 注入版（TrollStore / 巨魔）

采用进程内 dylib 注入，让自动化在**腾讯元宝 iOS 客户端进程内**运行。
iOS 没有 Android 那种可跨应用使用的全局无障碍服务；本实现只访问元宝进程里的 UIKit 视图树和 WKWebView 页面，
不包含网络请求拦截或修改功能。

> 原 Android 工程保持原样不动，本目录是独立的 iOS 端实现。

---

## 一、先确认你的系统能用巨魔

TrollStore 依赖 CoreTrust 漏洞，**不是所有 iOS 15 都能装**。已知支持范围（以 TrollStore 官方说明为准）：

| 系统 | TrollStore |
| :--- | :--- |
| iOS 14.0 – 15.5 beta 4 | ✅ |
| iOS 15.6 beta 1 – 15.6.1 | ✅ |
| iOS 15.7 RC | ✅ |
| iOS 16.0 – 16.6.1 | ✅ |
| iOS 16.7 RC / 17.0 | ✅ |
| iOS 15.7 正式版 / 15.8 / 16.7 正式版及以上 | ❌ 不支持 |

简单自查：**iOS 15 只能到 15.6.1 或 15.7 RC**。如果你的系统在区间外，本方案用不了。

---

## 二、构建 dylib

产物只有一个文件：`YuanBaoHelper.dylib`（arm64 + arm64e 通用）。

### 方式 A：GitHub Actions（无需 Mac，推荐）

1. 把仓库推到 GitHub；
2. 打开 Actions → `Build iOS Tweak (YuanBaoHelper.dylib)` → **Run workflow**；
3. 跑完在 Artifacts 下载 `YuanBaoHelper-dylib`。

工作流见 [build-ios.yml](.github/workflows/build-ios.yml)。

### 方式 B：本机 macOS

```bash
bash ios/build.sh
# 产物：ios/build/YuanBaoHelper.dylib
```

要求 macOS + Xcode（提供 `xcrun` 与 iPhoneOS SDK）。脚本会自动降级：`arm64e` 编不过时只出 `arm64`。

> 当前开发机是 Windows，没有 clang / Xcode，所以这里没法直接产出 dylib，必须走上面两条路之一。

---

## 三、注入到元宝

### 推荐：TrollFools

1. 用 **TrollStore** 安装 [TrollFools](https://github.com/Lessica/TrollFools)；
2. 打开 TrollFools → 选中「元宝」；
3. 点「注入」→ 选择 `YuanBaoHelper.dylib`；
4. 重启元宝。

TrollFools 自带 ElleKit，负责把 dylib 加载进元宝进程；本工程自身不依赖 Substrate，
只用 libobjc 的 `method_exchangeImplementations`，所以不需要额外装越狱依赖。

### 备选：TrollStore 自带 TweakLoader

把 `YuanBaoHelper.dylib` 放进元宝 App 包的 `Tweaks/` 目录（可用 TrollStore 的
「打开 App 容器」或 Filza 进入 `/var/containers/Bundle/Application/<UUID>/元宝.app/Tweaks/`）。

---

## 四、用起来

注入成功后，元宝界面右侧会出现一枚绿色**「元宝」小球**：

- 点小球 → 展开控制台，就地显示实时日志；
- 长按拖动 → 调整位置（位置会记住）；
- 按钮：`运行` / `核对` / `兑换` / `日志` / `规则` / `清空` / `隐藏`。

| 按钮 | 作用 |
| :--- | :--- |
| 运行 | 依次跑完已勾选任务；再点一次 = 停止 |
| 核对 | 只扫描福利中心，报告哪些任务入口存在 |
| 兑换 | 只跑积分商城兑换流程 |
| 日志 | 复制最近一次运行记录到剪贴板 |
| 规则 | 把当前规则导出到沙盒 `Documents/YuanBaoHelper.rules.json` 并复制到剪贴板 |
| 清空 | 清空本地日志 |

跑完会弹「运行结果」汇总，日志按天留存 7 天。

---

## 五、界面变了怎么办（规则文件）

iOS 版的界面文本和 Android 不完全一样，**默认规则是模板，需要按你机器上的实际文案微调**。

规则文件位置（元宝沙盒内）：

```
/var/mobile/Containers/Data/Application/<UUID>/Documents/YuanBaoHelper.rules.json
```

用 Filza 按 App 名称定位元宝的容器目录即可。改完**杀掉元宝进程重启**生效。

### 步骤动作

```json
{ "id": "daily", "name": "每日提问", "steps": [
    { "action": "tap",      "text": "去提问", "timeout": 10000, "scroll": 3 },
    { "action": "waitText", "text": "发送", "matches": "contains", "timeout": 15000 },
    { "action": "input",    "text": "请分享一个今天可以实践的生活小建议。" },
    { "action": "tap",      "text": "发送", "matches": "contains", "timeout": 8000 },
    { "action": "waitGone", "text": "停止生成", "matches": "contains", "timeout": 90000 }
] }
```

| action | 参数 | 说明 |
| :--- | :--- | :--- |
| `wait` | `ms` | 固定等待 |
| `log` | `text` | 写一行日志 |
| `tap` | `text` / `matches` / `timeout` / `scroll` | 找文本并点击；`scroll` 是向下滚动查找的次数 |
| `input` | `text` / `hint` | 写入输入框（`hint` 可指定 placeholder） |
| `waitText` | `text` / `matches` / `timeout` | 等待文本出现 |
| `waitGone` | `text` / `matches` / `timeout` | 等待文本消失（常用于等生成结束） |
| `swipe` | `dir`: `up`/`down` | 滚动一屏 |
| `close` | — | 依次尝试 关闭 / 我知道了 / 取消 / 完成 |
| `redeem` | `items`: `["QQ超级会员1天卡", ...]` | 商城自动兑换；`items` 为空时读面板里配置的清单 |
| `assert` | `text` / `matches` | 不存在则判定该任务失败 |

`matches` 省略时是**全等匹配**；写 `"contains"` 是包含匹配。

想先看清界面上有什么文本：点 `核对`，日志里会打印当前界面可读控件和 H5 页面文本，
照着这些文案改规则即可。

---

## 六、实现结构

| 文件 | 职责 |
| :--- | :--- |
| [YBEntry.m](ios/src/YBEntry.m) | `__attribute__((constructor))` 注入入口，装钩子 + 拉起面板 |
| [YBPanel.m](ios/src/YBPanel.m) | 悬浮小球 / 控制台 / 结果弹窗 |
| [YBEngine.m](ios/src/YBEngine.m) | 规则解析 + 步骤执行 + 兑换流程 |
| [YBUi.m](ios/src/YBUi.m) | 视图树 / accessibilityElements 快照，点击、输入、滚动 |
| [YBWeb.m](ios/src/YBWeb.m) | 挂 WKWebView 初始化，注入 JS 桥，按文本点击 H5 元素 |
| [YBStore.m](ios/src/YBStore.m) | 本地日志与配置（NSUserDefaults） |
| [YBRules.m](ios/src/YBRules.m) | 内置默认规则模板 |

两条操作通道：

1. **H5 通道**：`WKWebView` 初始化时挂 `WKUserScript`，注入后可按文本查找 / 点击 / 填表 / 滚动，
   福利中心这类 H5 页面走这条，最稳。
2. **原生通道**：遍历 `UIWindow` 视图树 + `accessibilityElements`，命中 `UIControl` 直接派发
   `UIControlEventTouchUpInside`，其余走手势识别器 / `accessibilityActivate`。

---

## 七、注意

- 注入版随元宝运行，元宝被系统杀掉后自动化自然停止；后台保活能力受元宝本身限制。
- 兑换涉及积分资产，默认清单为空（不兑换）；确认商品名后再配。
- 自动化操作第三方 App 可能触及其用户协议，账号风险自行承担。
- 本项目为 MIT，仅供技术研究。
