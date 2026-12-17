# chatops-weixin-robot

微信群里的聊天运维机器人：在群里说一句中文（比如“发布某某系统到测试环境”），机器人识别意图后触发 Jenkins 构建，再把构建详情的链接发回群。

A chat-ops robot for WeChat group chats: it reads Chinese messages with jieba, matches one of three intents (trigger a Jenkins build, ask for build status, ask for logs), and replies with a link to the build detail page.

## 它怎么工作

```
微信群消息 → itchat 收到 → jieba 分词 + 关键词规则判断意图 → 触发 Jenkins 任务 → 回复发构建详情链接
                                                              → Flask 提供 /task/<任务名>/<构建号>/ 详情页
```

| 模块 | 文件 | 内容 |
|---|---|---|
| 入口 | `flaskServer.py` | 读配置、连接 Jenkins、启动机器人和 Web 服务 |
| 机器人 | `utils/robot.py` | 监听指定群，解析消息，触发 Jenkins 构建并回复 |
| 意图识别 | `utils/textparser.py` | 按关键词分三类：`PubApp`（发布）、`GetPubAppStatus`（查发布状态）、`GetLog`（要日志） |
| Jenkins | `utils/jenkinsUtil.py` | 连接 Jenkins 并触发构建 |

## 配置

`configs/` 下有三个文件：

| 文件 | 内容 |
|---|---|
| `jenkins-config.json` | Jenkins 地址、账号、密码；本机 Web 地址和端口（默认 8989）；要监听的群名 |
| `sysNameMap.json` | 口语里的系统名到 Jenkins 任务名的映射 |
| `envMap.json` | 口语里的环境名到环境标识的映射 |

## 怎么跑

```bash
pip install -r requirements.txt
# 按实际情况修改 configs/ 下的三个配置文件
python flaskServer.py
```

启动后会弹出微信扫码登录，登录成功后机器人在指定群里生效。构建详情页：`http://<web_url>:<web_port>/task/<任务名>/<构建号>/`。

## 注意

- 依赖 itchat，走的是网页版微信登录。近年微信已限制大量账号登录网页版，实际能否登录需要自己验证。
- 配置文件里需要填 Jenkins 密码，不要提交真实的密码。
- `requirements.txt` 是整台机器导出的依赖清单（里面有 torch 等无关包），实际只需要 Flask、itchat、jieba、python-jenkins。
> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：仓库未声明许可证（默认保留所有权利），如需使用请先联系作者。
