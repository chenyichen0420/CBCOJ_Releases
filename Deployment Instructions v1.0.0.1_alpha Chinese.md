# CBCOJ 1.0.0.1 alpha 部署说明

> **文档声明：**由于作者精力不足，目前文档由 AI 根据源代码生成。

本文只说明发行文件的目录准备、配置文件格式、启动方式和附加工具用法。配置项以本版本发行文件及对应源码中的实际读取方式为准。

> **平台提示：评测机 `CBCOJ_Judger` 只支持 Linux 系统。** Windows 可运行发行包中的 Middleware，但不能在 Windows 上运行本发行包提供的 Judger。要进行代码评测，必须提供 Linux 评测机。

## 1. 发行文件与目录

用户得到两个 ZIP 压缩包。解压后，Basic 包提供启动网站和评测服务所需的组件；Extension 包提供可选工具。将 Extension 包解压到 Basic 包同一安装目录，即可得到下图目录。

### 1.1 必需组件：`CBCOJ1.0.0.1_alpha_Release_Basic.zip`

```text
Basic 包解压目录/
├── EULA.en.txt
├── EULA.zh.txt
├── cbcdb/                       数据目录
├── frontend/                    Web 前端及网页资源
├── judger/
│   └── CBCOJ_Judger             Linux 评测程序
└── middleware/
    ├── CBCOJ_Middle             Linux Middleware
    └── CBCOJ_Middle.exe         Windows Middleware
```

按此目录结构解压，保留 `frontend/`、`cbcdb/` 及可执行文件所在目录中的全部文件。实际评测必须在 Linux 评测机上运行 `judger/CBCOJ_Judger`。

### 1.2 附加工具：`CBCOJ1.0.0.1_alpha_Release_Extension.zip`

```text
Extension 包解压目录/
└── tools/
    ├── cbcoj_regfar.js
    ├── dbhelper_record.py
    ├── dbhelper_sumup.cpp
    └── dbhelper_user.py
```

这些工具不参与 Web、Middleware 和 Judger 的基本启动；按需使用即可。

## 2. 准备目录

以下目录仅为示例。配置文件中的路径应替换为机器上的实际绝对路径。

```text
/opt/cbcoj/CBCOJ1.0.0.1_alpha_Release_Basic/  Basic ZIP 解压目录
/opt/cbcoj/CBCOJ1.0.0.1_alpha_Release_Basic/tools/  Extension ZIP 解压到同一目录后添加
/srv/cbcoj/data/cbcdb/              运行中的数据目录
/srv/cbcoj/run/middleware/          Middleware 工作目录及其 basic_setting.ini
/srv/cbcoj/run/judger/              Judger 工作目录及其 basic_setting.ini
/srv/cbcoj/judger/work/             Judger 通用工作目录
/srv/cbcoj/judger/work-1/           第 1 个评测线程工作目录
/srv/cbcoj/judger/problems/         Judger 本地题目目录
```

将发行包的 `cbcdb/` 完整复制到运行数据目录。Middleware 与 Judger 各自从当前工作目录读取 `basic_setting.ini`，两者格式不同，必须放在各自的工作目录中，不能共用同一份配置文件。

运行目录和配置路径中建议不要使用空格。配置文件按行读取路径；Judger 的编译器命令会拼接为命令行，路径含空格时可能无法正确调用。

## 3. 端口规划

默认端口如下。修改端口时，同时修改 Middleware 的 `basic_setting.ini` 和前端 `config.json` 中对应的值；端口不得冲突。

| 用途 | Middleware 配置项 | 前端配置项 | 默认值 |
|---|---|---|---:|
| 网站 | — | `middleware.appPort` | 8630 |
| 账户服务 | 第 2 行 | `middleware.accountPort` | 8640 |
| 评测服务 | 第 3 行 | `middleware.judgePort` | 8641 |
| 更新服务 | 第 4 行 | `middleware.updatePort` | 8642 |
| Hack/多通道服务 | 第 5 行 | `middleware.hackPort` | 8643 |

Judger 连接 Middleware 的更新服务，配置为 Middleware 主机地址及第 4 行端口。注册验证工具也使用此更新服务端口。

## 4. Middleware 配置

在 Middleware 的工作目录创建 `basic_setting.ini`。文件按以下顺序逐行填写；第 6 行可省略。

```text
/srv/cbcoj/data/cbcdb
8640
8641
8642
8643
```

| 行 | 内容 | 格式与说明 |
|---:|---|---|
| 1 | CBCOJ 数据目录 | `cbcdb/` 的路径。目录中应包含 `account/`、`article/`、`problem/`、`record/`、`statics.cbcdb` 等数据。 |
| 2 | 账户服务端口 | 整数端口号，范围 `1` 至 `65535`。默认 `8640`。 |
| 3 | 评测服务端口 | 整数端口号，范围 `1` 至 `65535`。默认 `8641`。 |
| 4 | 更新服务端口 | 整数端口号，范围 `1` 至 `65535`。默认 `8642`。Judger 和注册工具连接此端口。 |
| 5 | Hack/多通道服务端口 | 整数端口号，范围 `1` 至 `65535`。默认 `8643`。前端题目数据上传使用此服务。 |
| 6（可选） | 注册验证用的洛谷 UID | 十进制正整数，范围为 `1` 至 `8388607`。注册验证服务所用 UID；留空或省略时，注册验证功能不可用。 |

Windows 示例（路径请替换为实际路径）：

```text
D:\CBCOJ\data\cbcdb
8640
8641
8642
8643
```

配置格式中不要添加说明文字、字段名或注释。端口在 Middleware 与前端配置中的值必须一致。

## 5. Judger 配置

在 Judger 的工作目录创建另一份 `basic_setting.ini`。文件格式如下：

```text
2
/srv/cbcoj/judger/work
/srv/cbcoj/judger/work-1
/srv/cbcoj/judger/work-2
/srv/cbcoj/judger/problems
/usr/bin/g++
judge-config-1
127.0.0.1 8642
```

| 行 | 内容 | 格式与说明 |
|---:|---|---|
| 1 | 评测线程数 | 一个整数。该版本代码使用编号 `1` 至 `15` 的线程目录，填写 `1` 至 `15`。 |
| 2 | 通用工作目录 | 一个目录路径。用于 Judger 的临时工作文件。 |
| 3 至 `2 + 线程数` | 各线程工作目录 | 每个评测线程一行，必须正好提供与第 1 行相同数量的目录。 |
| 后续一行 | 本地题目目录 | Judger 下载并缓存题目配置、数据的目录；与 Middleware 的 `cbcdb/problem/` 不是同一个目录。 |
| 后续一行 | C++ 编译器命令 | 可执行文件路径或可从进程环境找到的命令，例如 `/usr/bin/g++`。 |
| 后续一行 | 评测配置标记 | 任意一行文本，随评测结果发送给 Middleware，建议设置为便于识别的版本标记。 |
| 最后一行 | Middleware 主机和更新端口 | 同一行两个空格分隔字段：主机名/IP、更新服务端口。示例为 `127.0.0.1 8642`。 |

各工作目录应预先创建，并允许 Judger 写入。路径必须与程序运行机器上的目录对应。第 1 行后应换行；不要把线程数和第 2 行目录写在同一行。

Judger 支持的编译选项标记包括 `C++14`、`C++17`、`C++20`、`C++23`、`C++26`，以及 `C++14-O2`、`C++17-O2`、`C++20-O2`、`C++23-O2`、`C++26-O2`、`C++23-O3`、`C++26-O3`。编译器版本需支持所选标准。

Linux Judger 使用系统隔离功能并需要 root 权限；可用 `sudo` 启动。评测运行时还需要可用的 C++ 编译器，以及该二进制所需的系统运行库。

## 6. 数据目录与题库评测配置

### 6.1 `cbcdb/` 数据目录

随包提供的 `cbcdb/` 是一套已有数据。运行时应将它作为整体使用，不要拆分或手工编辑其中的 `.cbcdb`、`.bin` 等二进制文件。主要目录如下：

| 路径 | 用途 |
|---|---|
| `account/safe.cbcdb`、`account/individual.cbcdb` | 账户记录及用户资料。 |
| `article/` | 文章及文章内容。 |
| `problem/<题目编号>/` | 题目资料、评测设置和测试数据。 |
| `record/` | 提交源代码、评测结果和查询索引。 |
| `statics.cbcdb` | 站点计数器数据。 |
| `contest/`、`hack_tmp/` | 运行期间可能使用的比赛及 Hack 数据目录；不一定包含在初始样例中。 |

### 6.2 题目资料

通过网站管理界面创建题目、填写题目信息和描述，再上传题目数据 ZIP。题目目录位于 `cbcdb/problem/<题目编号>/`。常见文件：

| 文件 | 格式 |
|---|---|
| `.set` | 评测配置，见下节。 |
| `<测试点名>.in` | 对应测试点输入文件。 |
| `<测试点名>.out` | 对应测试点答案文件。 |
| `basic.txt` | 题目基础信息；前 4 行为 Base64 文本，依次为标题、难度、时间限制、内存限制；第 5、6 行是更新时间和创建/更新者 UID。建议通过管理界面修改，不要手动改写。 |
| `statement.json` | 题面 JSON 对象，常用键为 `background`、`description`、`inputfmt`、`outputfmt`、`sample`、`hint`。题面文字按 UTF-8 后 Base64 保存；`sample` 保存为 Base64 编码的 JSON 数组。建议通过管理界面编辑。 |
| `.ver` | Middleware 管理的题目版本及公开状态记录，由题目管理操作更新。不要手动修改。 |

### 6.3 `.set` 文件格式

`.set` 使用 UTF-8 纯文本，字段以空白字符（空格或换行）分隔。每行按示例排版便于检查；字段顺序不能改变。

```text
man fc 2
2 40 0
case1 1000 256
case2 1000 256
2 60 1 0
case3 2000 512
case4 2000 512
```

各字段含义：

1. 首行第 1 项：非空标记；示例及随包题目使用 `man`。当前判题流程读取此字段，但不据此切换评测模式。
2. 首行第 2 项：评测器标记。当前前端数据上传接口要求填写 `fc`，表示普通文本比较。
3. 首行第 3 项：子任务数量 `scn`，正整数，当前上传接口最多接受 100 个。
4. 每个子任务先写一行：`测试点数 得分 依赖数 [依赖子任务编号...]`。
   - 测试点数为正整数；每个子任务最多 1000 个测试点，整题最多 100000 个。
   - 得分为非负整数，单个子任务不超过 1000000。
   - 依赖数为非负整数。依赖子任务编号从 `0` 开始，填写此前定义的子任务编号；第一个子任务不设置依赖。
5. 随后为该子任务的每个测试点各写一行：`测试点名 时间限制毫秒 内存限制MiB`。
   - 测试点名不含路径分隔符，也不带 `.in` 或 `.out` 扩展名；长度最多 50 个 UTF-8 字节。
   - 时间限制为正整数毫秒，最大 30000。
   - 内存限制为正整数 MiB，最大 2048。
   - 每个测试点名都必须在 ZIP 中同时有同名 `.in` 和 `.out` 文件。
6. `.set` 末尾不能有未使用的多余字段。

普通比较使用 `fc`；当前 Web 上传程序拒绝非 `fc` 的 `.set`。即使 Judger 源码中包含特殊评测代码，也不能通过本发行版的 Web 上传接口配置 SPJ。

当前发行版的 Web 题目数据上传方式：

1. 将 `.set`、所有被引用的 `.in` / `.out` 文件放进一个 ZIP。
2. 文件名使用简单的 ASCII 名称并放在 ZIP 根目录；ZIP 子目录会按文件基本名处理，同名文件不能重复。
3. `.set` 中引用的每个测试点必须同时包含输入和答案文件。
4. 在管理界面相应题目的“上传题目数据”处选择 ZIP 上传。

前端默认上传限制见 `upload` 配置：ZIP 最大 50 MiB、解压后总大小最大 256 MiB、单个解压文件最大 64 MiB、ZIP 条目数最大 2000。修改这些限制时，均使用正整数的字节数/条目数，并确保不超过服务主机可用资源。

## 7. 前端配置

前端默认在 `frontend/config.json` 读取 JSON 配置；也可通过环境变量 `CBCOJ_CONFIG` 指定配置文件完整路径。配置文件只需填写要覆盖的字段，未填写字段使用 `config.js` 中的默认值。

```json
{
  "middleware": {
    "host": "127.0.0.1",
    "accountPort": 8640,
    "judgePort": 8641,
    "updatePort": 8642,
    "hackPort": 8643,
    "appPort": 8630,
    "requestTimeout": 3000,
    "connectTimeout": 2000,
    "maxRetries": 3,
    "retryDelay": 500,
    "sliceSize": 1048576,
    "hackRetries": 3,
    "timeWindow": 300,
    "hackIdleTimeout": 1000,
    "hackMaxChannels": 64
  },
  "upload": {
    "tempDir": "/tmp/cbcoj_upload_temp",
    "maxZipSizeBytes": 52428800,
    "maxExpandedSizeBytes": 268435456,
    "maxEntrySizeBytes": 67108864,
    "maxEntryCount": 2000
  },
  "logging": {
    "level": "info"
  }
}
```

| 配置项 | 默认值 | 含义 |
|---|---:|---|
| `middleware.host` | `127.0.0.1` | 前端连接 Middleware 的主机名/IP。 |
| `middleware.accountPort` | `8640` | Middleware 账户服务端口。 |
| `middleware.judgePort` | `8641` | Middleware 评测服务端口。 |
| `middleware.updatePort` | `8642` | Middleware 更新服务端口；当前前端数据库连接池不使用此端口，Judger 与注册工具使用。 |
| `middleware.hackPort` | `8643` | Middleware Hack/多通道服务端口。 |
| `middleware.appPort` | `8630` | Web 前端监听端口，监听地址为 `0.0.0.0`。 |
| `middleware.requestTimeout` | `3000` ms | 前端等待 Middleware 请求响应的超时。 |
| `middleware.connectTimeout` | `2000` ms | 前端建立 Middleware 连接的超时。 |
| `middleware.maxRetries` | `3` | Middleware 连接重试次数。 |
| `middleware.retryDelay` | `500` ms | 重试间隔基数；重连延迟按重试次数递增。 |
| `middleware.sliceSize` | `1048576` 字节 | 上传题目数据和多段传输使用的数据块大小。 |
| `middleware.hackRetries` | `3` | 当前前端代码读取该值，但没有用于重试流程。 |
| `middleware.timeWindow` | `300` | 当前前端代码读取该值，但没有在请求处理中使用。 |
| `middleware.hackIdleTimeout` | `1000` ms | Hack 多通道连接空闲超时。 |
| `middleware.hackMaxChannels` | `64` | Hack 多通道最大并行通道数。 |
| `middleware.secret` | 未设置 | 当前代码会读取该字段，但没有实际使用；设置它不会改变现有行为。 |
| `upload.tempDir` | `/tmp/cbcoj_upload_temp` | ZIP 上传临时目录。请填写当前系统可写路径。 |
| `upload.maxZipSizeBytes` | `52428800` 字节 | ZIP 文件大小上限。 |
| `upload.maxExpandedSizeBytes` | `268435456` 字节 | ZIP 允许解压的总大小上限。 |
| `upload.maxEntrySizeBytes` | `67108864` 字节 | 单个解压文件大小上限。 |
| `upload.maxEntryCount` | `2000` | ZIP 条目数上限。 |
| `logging.level` | `info` | 当前日志模块未按此字段筛选日志级别；保留默认值即可。 |

`upload.tempDir` 的父目录必须先存在，目标目录在启动时必须不存在。当前启动代码直接创建目标目录；若目标目录已存在，创建会报错，前端不会开始监听。停止服务并确认没有正在处理的上传后，删除该临时目录再启动。

前端运行依赖为 Node.js 包：`adm-zip@^0.6.1`、`cheerio@^1.2.0`、`ejs@^6.0.1`、`express@^5.2.1`、`multer@^2.3.0`；`eslint@^10.10.0` 是开发依赖，运行服务不需要。当前发行包的 `frontend/` 不包含 `package.json`、锁定文件或 `engines` 版本声明；对应前端仓库 `cbcfront/package.json` 列出上述依赖版本范围。若发行目录没有依赖清单，可在 `frontend/` 创建以下 `package.json`，然后运行 `npm install --omit=dev`：

```json
{
  "private": true,
  "dependencies": {
    "adm-zip": "^0.6.1",
    "cheerio": "^1.2.0",
    "ejs": "^6.0.1",
    "express": "^5.2.1",
    "multer": "^2.3.0"
  }
}
```

前端代码未声明 Node.js `engines` 版本；使用支持代码所用内置 `node:zlib` ZIP API 的 Node.js 版本。

## 8. 启动顺序

确保 Middleware 和 Judger 使用各自工作目录中的正确 `basic_setting.ini`，且配置中所有数据路径和工作目录已存在。

### 8.1 启动 Middleware

Linux：

```sh
cd /srv/cbcoj/run/middleware
/opt/cbcoj/CBCOJ1.0.0.1_alpha_Release_Basic/middleware/CBCOJ_Middle 5
```

Windows 命令提示符：

```bat
cd /d D:\CBCOJ\run\middleware
C:\CBCOJ\CBCOJ1.0.0.1_alpha_Release_Basic\middleware\CBCOJ_Middle.exe 5
```

命令末尾的 `5` 是可选的 Middleware I/O 工作线程数；省略时默认为 `5`。请填写正整数。

### 8.2 启动 Judger（Linux）

```sh
cd /srv/cbcoj/run/judger
sudo /opt/cbcoj/CBCOJ1.0.0.1_alpha_Release_Basic/judger/CBCOJ_Judger
```

Judger 进程保持运行以接收评测任务。需要增加评测并行度时，修改 Judger 配置第 1 行和对应数量的线程工作目录，然后重新启动 Judger。

### 8.3 启动前端

Linux：

```sh
cd /opt/cbcoj/CBCOJ1.0.0.1_alpha_Release_Basic/frontend
CBCOJ_CONFIG=/etc/cbcoj/frontend.json node app.js
```

Windows PowerShell：

```powershell
Set-Location C:\CBCOJ\CBCOJ1.0.0.1_alpha_Release_Basic\frontend
$env:CBCOJ_CONFIG = 'C:\CBCOJ\config\frontend.json'
node app.js
```

未指定 `CBCOJ_CONFIG` 时，程序读取 `frontend/config.json`；该文件不存在时使用内置默认配置。前端启动日志会显示实际合并后的配置。端口以 `middleware.appPort` 的值为准。

Middleware 和 Judger 在各自当前工作目录写入 `logi.txt`、`logw.txt`、`loge.txt`。前端在 `frontend/logs/` 写入 `access.log`、`security.log`、`runtime.log`，错误另记入 `error.log`。

## 9. 默认管理员账户

使用 Basic 包附带的初始 `cbcdb/` 数据时，默认管理员登录信息如下：

| 项目 | 默认值 |
|---|---|
| 用户名 | `cbcroot` |
| 密码 | `Y2026#m11^D28` |
| 权限 | `superadmin`（超级管理员） |

启动 Middleware 和前端后，通过网站登录页使用上述账户登录。

## 10. 附加工具

### 10.1 `dbhelper_user.py`：查看和修改用户

- 依赖：Python 3 和可用的 Tk 图形界面库（Tkinter）。修改密码时还需要 `argon2-cffi`；若提示缺少 Argon2，可在 Python 环境中执行 `python3 -m pip install argon2-cffi`。
- 启动：`python3 dbhelper_user.py --db /srv/cbcoj/data/cbcdb`。
- `--db` 可指定 `cbcdb/` 根目录或 `cbcdb/account/` 目录；不传时，尝试读取工具同目录 `basic_setting.ini` 的第 1 行作为数据库路径。
- 通过图形界面选择用户并编辑账户资料/权限。该工具不支持删除用户。
- 修改前停止 Middleware；保存后会写入 `safe.cbcdb` 和 `individual.cbcdb`，并覆盖更新各自的 `.bak` 备份。修改完成后重新启动 Middleware。

### 10.2 `dbhelper_record.py`：检查或查看评测索引

- 依赖：Python 3；图形界面需要 Tkinter。命令行 `--check` 不需要图形界面。
- 检查索引：`python3 dbhelper_record.py --db /srv/cbcoj/data/cbcdb --check`。
- `--db` 指定 `cbcdb/` 根目录；也可直接指定 `cbcdb/record/`。
- 查看记录：`python3 dbhelper_record.py --db /srv/cbcoj/data/cbcdb`，打开图形界面查看摘要与索引。
- 不传 `--db` 时，尝试读取工具同目录 `basic_setting.ini` 第 1 行。此工具用于查看和诊断，不用于修复索引。

### 10.3 `dbhelper_sumup.cpp`：读取或重建计数器

- 依赖：支持 C++20 的 `g++`；无需第三方库。
- 编译：`g++ -std=c++20 -O2 -o dbhelper_sumup dbhelper_sumup.cpp`。
- 在运行工具的当前目录放置 `basic_setting.ini`，其第 1 行填写 `cbcdb/` 路径；工具只读取这一行。
- 查看现有计数器：`./dbhelper_sumup`。
- 从数据库文件重建并写入计数器：`./dbhelper_sumup --build`（或 `-b`）。重建时会备份原有的 `statics.cbcdb` 为 `statics.cbcdb.bak`。
- 重建会修改 `statics.cbcdb`；执行前停止 Middleware 并备份整个数据目录。Windows 可用相同参数运行编译后的程序。

### 10.4 `cbcoj_regfar.js`：注册验证轮询程序

- 依赖：Node.js，无额外 npm 包。
- 在 `tools/` 创建 `cookie.txt`，UTF-8 文本，每行一个字段，严格按顺序填写：

```text
洛谷验证账户UID
洛谷账户client_id
Middleware主机名或IP
Middleware更新服务端口
```

- UID 为正整数；更新服务端口为 `1` 至 `65535`。`client_id` 不得包含分号或换行。
- `cookie.txt` 第 1 行的 UID 必须与 Middleware `basic_setting.ini` 可选第 6 行的 UID 相同。该洛谷账户需要可用于处理验证消息的有效登录信息。
- 使用默认配置文件启动：`node cbcoj_regfar.js`。指定其他文件：`node cbcoj_regfar.js /path/to/cookie.txt`。
- 程序启动后持续运行，每 60 秒从 Middleware 获取待验证任务；有任务时访问洛谷并将检查结果回传 Middleware。运行状态及错误输出到终端。

## 11. 部署检查

1. Middleware `basic_setting.ini` 第 1 行指向完整的 `cbcdb/` 目录。
2. Judger `basic_setting.ini` 的各行数量与线程数一致；数据目录、编译器和 Middleware 更新服务地址正确。
3. 前端 JSON 中的四个 Middleware 端口与 Middleware 配置相同；`host` 指向 Middleware 主机。
4. Web 端口可启动；使用默认管理员账户登录后，管理界面显示 `superadmin` 权限并能读取题目和账户数据。
5. 题目数据 ZIP 包含 `.set` 及其引用的全部 `.in` / `.out` 文件，上传后可由 Judger 评测。
6. 注册验证功能需要同时配置 Middleware UID、`cookie.txt` 并运行 `cbcoj_regfar.js`；未部署该附加程序时无需启用该功能。

