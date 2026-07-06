# MiniOB 启动记录

## 是否已执行说明要求

已执行“说明为什么要这么做”的要求：之前的回复中已经说明了启动步骤及原因。

但之前没有把说明写入 `docs` 目录。根据当前要求，现将本次启动过程、原因、遇到的问题和验证结果整理为 Markdown 文档。

## 执行目标

启动当前工作区中的 MiniOB 项目，并验证服务端可以接受客户端请求。

## 执行步骤与原因

### 1. 查看项目结构和文档

执行了项目结构和文档检查，重点查看：

```bash
README.md
docs/docs/how_to_build.md
docs/docs/how_to_run.md
build.sh
CMakeLists.txt
```

原因：

- 该项目是 CMake/C++ 项目，不能直接假设启动命令。
- `README.md` 指向本地构建和运行文档。
- `docs/docs/how_to_build.md` 说明首次构建需要初始化第三方依赖。
- `docs/docs/how_to_run.md` 说明服务端程序是 `build/bin/observer`，客户端程序是 `build/bin/obclient`。

### 2. 初始化第三方依赖

执行：

```bash
bash build.sh init
```

原因：

- `git submodule status` 显示第三方依赖子模块尚未初始化。
- MiniOB 依赖 `libevent`、`googletest`、`benchmark`、`jsoncpp`、`replxx` 等第三方库。
- 项目文档要求首次编译前执行该命令。
- 该命令会把依赖安装到 `deps/3rd/usr/local`，供后续 CMake 查找。

过程中首次失败，原因是沙箱内 `.git/config` 只读，`git submodule update --init` 无法登记子模块 URL。随后使用提权方式重跑同一命令完成初始化。

### 3. 安装并确认构建工具

主项目首次编译时失败，报错为：

```text
Could NOT find FLEX (missing: FLEX_EXECUTABLE)
```

原因：

- `src/observer/CMakeLists.txt` 中明确要求 `find_package(FLEX REQUIRED)` 和 `find_package(BISON REQUIRED)`。
- MiniOB 的 SQL 解析器需要通过 `flex` 和 `bison` 从 `lex_sql.l`、`yacc_sql.y` 生成代码。

用户随后安装了缺失工具。确认版本：

```bash
flex --version
bison --version
```

结果：

```text
flex 2.6.4
bison 3.8.2
```

### 4. 编译 MiniOB

执行：

```bash
bash build.sh
```

原因：

- 这是项目文档推荐的默认构建命令。
- 默认构建 Debug 版本。
- 构建过程中会生成 SQL 解析器代码，并编译服务端、客户端和测试目标。

构建结果：

```text
build/bin/observer
build/bin/obclient
```

其中：

- `observer` 是 MiniOB 服务端。
- `obclient` 是 MiniOB 自带客户端。

### 5. 启动服务端

执行：

```bash
cd /home/pinasnow/miniob/build
./bin/observer -f ../etc/observer.ini -p 6789
```

原因：

- `docs/docs/how_to_run.md` 推荐使用 `observer` 启动服务端。
- `-f ../etc/observer.ini` 指定项目提供的配置文件。
- `-p 6789` 让服务端监听 TCP 端口，便于用 `obclient` 连接验证。

普通沙箱环境下启动失败：

```text
socket(): can not create server socket: Operation not permitted.
```

原因：

- 当前执行环境限制普通命令创建监听 socket。

随后使用提权方式启动同一命令，服务端成功运行。

### 6. 验证服务可用

执行客户端连接：

```bash
cd /home/pinasnow/miniob/build
./bin/obclient -p 6789
```

普通沙箱环境下客户端创建 socket 也被拒绝，因此同样使用提权方式执行。

连接成功后执行：

```sql
show tables;
```

返回：

```text
Tables_in_SYS
```

原因：

- 仅看到服务端进程运行不足以证明项目启动成功。
- 使用客户端发送 SQL 并收到响应，能验证服务端网络监听、协议处理和 SQL 请求链路均可用。

### 7. 关闭服务端

用户要求关闭后，对运行中的 `observer` 会话发送 `Ctrl+C`。

结果：

```text
observer 服务端正常退出
```

## 最终结果

MiniOB 已完成以下事项：

- 第三方依赖初始化成功。
- 主项目默认 Debug 构建成功。
- `observer` 服务端成功启动过。
- `obclient` 客户端成功连接过服务端。
- `show tables;` SQL 请求成功返回。
- 用户要求关闭后，服务端已停止。

## 当前状态

服务端当前未运行。

如需再次启动，可执行：

```bash
cd /home/pinasnow/miniob/build
./bin/observer -f ../etc/observer.ini -p 6789
```

另开终端连接：

```bash
cd /home/pinasnow/miniob/build
./bin/obclient -p 6789
```
