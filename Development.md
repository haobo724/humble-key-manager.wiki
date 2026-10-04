# 从源码运行与打包

## 源码运行

需要 Python 3.10+ 和 uv。在 Windows 上优先使用已安装的 Microsoft Edge；其他系统使用 Playwright Chromium。

```powershell
git clone https://github.com/haobo724/humble-key-manager.git
cd humble-key-manager
uv sync
uv run playwright install chromium
uv run humble-bundle-keys-web
```

Windows 也可以双击 `start-web.cmd`，或运行 `start-web.ps1`；需要先安装 uv。
默认界面地址是 http://127.0.0.1:8765 。运行期间保持服务窗口打开，按 Ctrl+C 退出。

```powershell
uv run humble-bundle-keys-web --port 8766
uv run humble-bundle-keys-web --data-dir "你的数据目录" --no-open
```

`--port` 更换端口，`--data-dir` 指定数据目录，`--no-open` 不自动打开浏览器。
保留原命令行入口 `humble-bundle-keys`，Web 入口为 `humble-bundle-keys-web`。

## Windows EXE

在 Windows 本地运行：

```powershell
# 完整版，自带 Chromium
.\build-windows.ps1

# 轻量版，使用用户电脑上已安装的 Edge
.\build-windows.ps1 -Edge
```

脚本通过 uv 安装打包依赖，用 PyInstaller 生成目录式运行包和 ZIP，输出在 `dist/`，文件名版本号自动读取项目版本。完整版首次打包需要下载 Chromium，轻量版无需下载。
图标来自项目的 `icon.jpg`，打包时转成 ICO；本地 HTML 界面和浏览器驱动会一起打包。

解压后双击 `HumbleKeyManager.exe`，保留旁边的 `_internal` 文件夹。轻量版需要本机 Edge，完整版使用附带 Chromium。运行包包含 Python，无需用户另装 Python 或 uv。

运行时数据保存在 `%LOCALAPPDATA%\HumbleKeyManager\data`，发布包不携带扫描缓存、登录会话或 Key。

## 验证

开发依赖：

```powershell
uv sync --extra dev
uv run ruff check humble_bundle_keys tests
uv run pytest
```

运行包可用 `HumbleKeyManager.exe --check-runtime` 验证浏览器和界面资源。这个检查仅加载离线测试页面，不登录、领取或激活。
单元测试使用合成数据；测试通过不等于已对真实账户验证所有领取或激活流程。

## 来源与 API

基于 [gfargo/humble-bundle-keys](https://github.com/gfargo/humble-bundle-keys)，上游基准提交 `4a6d1c4c3c74c63a22129213653f392f948b39e4`。原作者 Griffen Fargo，MIT 许可。

使用 Humble 网站自身的内部接口，不是公开的官方开发者 API。现代无限额 Choice 的 Steam 游戏优先用 API；缺少可靠标识或非 Steam 项目保留页面流程。旧版限额 Choice 继续通过页面勾选、校验额度并领取。
请求结果不确定时只读核查订单，不能确认就停止，不重复提交。
