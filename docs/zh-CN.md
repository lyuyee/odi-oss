# 中文界面固件（简体中文 · EN/中文 切换）

本 fork 在 `AndreZiviani/odi-oss` 的基础上，把后台管理页面的 Web UI 翻译成了简体中文，并在每个页面（含登录页）右上角加入 **中文 / EN** 切换按钮。

## 改了什么

只改了 confd 提供的静态资源，**没有重编、也没有替换 `confd` 二进制**（仍是上游 `AndreZiviani/odi-ui v1.24.0` 发布的 MIPS 二进制）：

- `dist/confd-assets.tar.gz`：替换后的资产包（`web/*.html`、`web/*.css`、`web/*.js`、`schema/*.tsv`，共 36 个文件），sha256 `d6f7c135f3f154012cf5137b344c169253dc387c94a70a148e9e6fc7a5b6f040`。
  - `dom.js` 内新增 i18n 核心：以英文原文为 key 的词典（精确表 + 带 `{0}{1}…` 占位符的模板表）、`__t()` 运行时翻译、静态 HTML 文本/属性翻译、语言切换按钮逻辑。
  - `login.js` **自包含**：登录前 confd 的 `serve_public()` 只放行 `/login`、`/login.js`、`/style.css`，不提供 `/dom.js`，所以 `login.js` 不能 `import ... from './dom.js'`；它内联同一套 i18n 核心，并自带登录页用到的词典（33 条精确 + 2 条模板）。
  - `index.html` / `login.html` / `style.css`：右上角 `#langtoggle` 按钮（`中文` ↔ `EN`）及样式；两页 `<html lang="zh-CN">`。
  - 其余 `*.js`：所有界面文案、提示、报错、对话框、选项文案改为经 `__t()` 输出；`app.js` 对 `/api/static` 返回的配置项标签、帮助、选项、`settings` note 做翻译。
  - 词典约 1700 条（1445 条精确 + 263 条模板），术语按下文约定处理。
- `.github/workflows/zh-firmware.yml`：在 GitHub Actions 上构建带中文界面的固件镜像（见下）。

上游的 `ci.yml`、`Makefile`、`image/build.sh`、`src/fetch-releases.sh` 均未改动。

## 语言切换怎么工作

- **默认中文**：只有 `localStorage` 的 `odi-lang` 为 `en` 时显示英文，其余情况（含未选择过、存储不可用）一律中文。
- 点击右上角按钮写入 `odi-lang` 并 `location.reload()`，无需重启服务。
- 英文模式下界面与上游逐字相同；中文模式下术语约定：
  - stick → 光棒，slot → 槽位，trial → 试运行，commit → 提交，stock firmware → 原厂固件
  - `flash set`、`nv`、`sw_commit`、`sw_tryactive`、`OMCI`、`GEM`、`T-CONT`、`LOID`、`PLOAM` 等命令与协议标识符保持原样
  - 导航路径写成「系统 › 访问」「配置 › 网络 › 主机端口」这样的中文页名

## 如何构建/下载固件

已构建好的固件见预发布 [zh-v2](https://github.com/lyuyee/odi-oss/releases/tag/zh-v2)：

- `odi-oss-zh-261216.tar`（2,703,360 字节，sha256 `2452f8fb0135bf1da58e3c67e666d6511e7e6cd749660d4feb5459607ca05167`）
- `odi-oss-zh-261216.tar.sha256`

镜像清单（`/etc/odi-build`）：`image=odi-oss-zh-261216`、`kernel=6.18.67`、`exporter=v1.13.0`、`confd=v1.24.0-zh1`、`etc/confd` 36 个文件；`ROOT_PW=locked`（无默认 root 密码，只能密钥登录，与上游 release 一致）。

> 早先的 `zh-v1`（`odi-oss-zh-261215`）已撤回：它的 `login.js` 引用了 `/dom.js`，登录前该 URL 不被 confd 放行，导致登录页脚本不执行、默认英文且原生表单提交被拒（`cross-site request refused`）。

重新构建：Actions → **zh-firmware** → Run workflow（可填版本号，默认 `odi-oss-zh-<yymmdd>`）。流程：

1. 按上游 `make image-all` 的顺序构建 kernel、toolchain、packages，并 `make releases` 拉取并校验 pinned 的 metricsd 与 confd v1.24.0 二进制及其原始资产；
2. 用 `dist/confd-assets.tar.gz`（先校验 sha256 和文件数、`langtoggle` 标记、`login.js` 无 `./dom.js` 引用、单文件 ≤ 65534 字节）替换 `out/confd-assets`；
3. `VERSION=$VERSION ROOT_PW=locked make image` 打出 `out/image/<VERSION>.tar`，并作为 artifact `odi-oss-zh-firmware` 上传（保留 30 天）。

固件与上游一样是**惰性**的：刷入槽位后需 `nv setenv sw_tryactive <slot>` + `nv commit` 试运行，300 秒内确认并 `nv commit` 提交，否则自动回退到另一槽位。刷写步骤见上游 `docs/FLASHING.md`。

## 校验

- 资产包：`sha256sum dist/confd-assets.tar.gz` 应为 `d6f7c135f3f154012cf5137b344c169253dc387c94a70a148e9e6fc7a5b6f040`。
- 工作流中的 Swap 步骤会在构建时再次断言：文件数 36、`index.html`/`login.html` 含 `id="langtoggle"`、`dom.js` 与 `login.js` 各含 i18n 核心、`login.js` 不引用 `./dom.js`、每个文件不超过 confd 的 65534 字节上限。
- 可用无头浏览器本地渲染 `login.html` 验证：未设置 `odi-lang` 时标题为「登录 · ODI DFP-34X-2C2」、按钮显示 `EN`、标签为「用户名/密码」；设置 `odi-lang=en` 后恢复英文、按钮显示 `中文`。
