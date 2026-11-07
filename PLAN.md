# OneClassMesh(中文名:壹课互联)项目规划书

> 一款简单易用的校园内网一体化教育技术平台——贯通校园终端实现互联互通,打造属于校园的智能生态系统。

| 项 | 值 |
|---|---|
| 版本 | 规划稿 v0.1(2026-11-07) |
| 英文名 | **OneClassMesh**(One·Class·Mesh 三单词,11 字符;暂定) |
| 中文名 | **壹课互联**(壹=One,课=Class,互联=Mesh;OneClassMesh 的中文直译) |
| 包名 | `io.github.oneclassmesh` |
| 开源协议 | Apache License 2.0 |
| 技术栈 | Spring Boot 3 + Vue 3(已定) |
| 策略 | 自研为主,参考开源设计(已定) |

---

## 1. 产品定位

### 1.1 一句话

开源版「希沃集控」底座:学校在**自己的内网**里,用一个 Web 控制台集中管理所有班级大屏、一体机、班牌、办公终端——设备接入、指令下发、状态监控、审计留痕,数据不出校园。

### 1.2 三层产品结构(分层交付)

| 层 | 名称 | 内容 | 交付阶段 |
|---|---|---|---|
| L1 | **集控底座** | 设备接入、MQTT 指令通道、在线状态、指令状态机、审计 | M0~M1 |
| L2 | **设备管理** | 分组筛选、计划任务、文件分发、静默安装、信息发布、Windows 端 | M1~M2 |
| L3 | **应用生态** | 班牌 WebOS 应用框架(参考 ClassIntra)、校园视窗、开放 API | M3+ |

### 1.3 对标与差异

| 产品 | 形态 | 与 OneClassMesh 的关系 |
|---|---|---|
| 希沃集控 | 商业闭源,云端 | 功能对标,场景相同;OneClassMesh 以内网私有化、开源为差异 |
| Headwind MDM | 开源 Apache 2.0,通用 Android MDM | 架构同构,源码可移植;OneClassMesh 叠加校园场景(定时开关机/打铃/信息发布/审计) |
| Veyon | 开源 GPLv2,机房电子教室 | 功能参考(屏幕监控/广播);OneClassMesh 面向大屏一体机而非 PC 机房 |

**开源空缺** = 希沃式「集控后台」(多设备指令调度 + 计划任务 + 审计)在中文教育场景没有完整开源对标,这正是本项目要做的那一层。

### 1.4 产品命名体系

| 组件 | 产品名 | 意象 | 仓库 |
|---|---|---|---|
| 集控平台(内网服务端 + Web 管理台) | **壹课集控** | 壹课互联之总指挥部 | oneclassmesh-server |
| 被控端 Agent | **壹课管家** | 驻守每台设备的管家 | oneclassmesh-agent |
| 手机端安卓 App | **壹课随身** | 壹课互联,随身而行 | oneclassmesh-mobile |
| 私有云端 | **壹课中枢** | 多校汇聚,数据归巢 | oneclassmesh-cloud |

- 仓库名与代码命名空间不变(`oneclassmesh-*`);产品名用于 UI、文档与发布
- 命名规则:壹课家族,两到四字,角色一眼可辨

---

## 2. 总体架构

```
                    ┌────────────────────────────────────────┐
                    │ 私有云端(可选,M2 起)                    │
                    │ 多校接入│升级包分发│状态汇总│区域门户     │
                    └──────────────▲─────────────────────────┘
                                   │ 出站 TLS:内网服务端主动上报/拉取
┌──────────────────────────────────┼───────────────────────────────┐
│ 校园内网(学校机房单机可跑全套)     │                               │
│                                  │                               │
│  ┌───────────────────────────────▼───────────────────────────┐ │
│  │ 管理端 Web(Vue 3 + Element Plus)                          │ │
│  │ 设备总览│分组筛选│指令下发│结果实时刷新│计划任务│审计查询    │ │
│  └────────────────────────┬──────────────────────────────────┘ │
│                           │ HTTPS(REST) + WebSocket(结果推送)  │
│  ┌────────────────────────▼──────────────────────────────────┐ │
│  │ 内网服务端(Spring Boot 3)                                 │ │
│  │ 设备台账│指令状态机│计划调度│内容管理│RBAC│审计             │ │
│  ├──────────┬──────────────────┬───────────────┬─────────────┤ │
│  │ EMQX 5   │ MySQL 8          │ Redis 7       │ MinIO(M1)   │ │
│  └────┬─────┴──────────────────┴───────────────┴─────────────┘ │
│       │ MQTT over TLS(设备主动长连接)                          │
│  ┌────▼─────────────────────────────────────────────────────┐ │
│  │ 被控端 Agent · 壹课管家(Go)——M0 Windows,后续 UOS/麒麟   │ │
│  │ 激活│心跳│执行指令│回执│平台适配层(platform)              │ │
│  └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

要点:

- **设备永远主动外连**(MQTT 长连接),内网服务端不碰 NAT 问题;校园内网单机部署,无公网依赖
- **管理台不直连 MQTT**,统一走服务端 REST + WebSocket;服务端是唯一指令入口,便于鉴权与审计
- **云端只被服务端主动连接**:内网服务端出站 TLS 上报状态/拉取升级包;设备永不直连云端;云端不可达时,内网全功能自治
- MinIO(文件分发/内容存储)在 M1 引入

---

## 3. 技术选型(已决策)

| 层 | 选型 | 版本 | 理由 |
|---|---|---|---|
| 服务端 | Java + Spring Boot | 17 / 3.x | 与 Headwind MDM 同栈,源码可直接移植;国内教育行业生态成熟 |
| 构建工具 | Maven | 3.9+ | 国内普及度最高 |
| MQTT Broker | EMQX | 5.x 开源版 | 单集群百万连接,ACL 细粒度,Docker 部署简单 |
| 数据库 | MySQL | 8.x | 标准选择;Flyway 管迁移 |
| 缓存 | Redis | 7.x | 会话、在线状态、分布式锁 |
| 对象存储 | MinIO | (M1 引入) | 文件分发/信息发布内容,内网私有化 |
| 管理端 | Vue 3 + TS + Element Plus + Vite | — | 国内教育行业事实标准 |
| 被控端 Agent | **Go** 静态编译单文件 | 1.23 | Windows/Linux/loong64(龙芯信创)一套代码;单文件零依赖 |
| 手机端(M2) | Kotlin + Jetpack Compose | minSdk 26 | 管理侧安卓 App,经私有云端中转 |

**开源合规红线**:只参考/移植 **Apache 2.0** 项目(Headwind MDM、scrcpy、ThingsBoard、MeshCentral);GPL/AGPL 项目(Veyon、Xibo、RustDesk)只学设计思路,不抄代码。

**部署形态**:内网私有化为一等公民(学校机房一台服务器,`docker compose up` 全套拉起);私有云端(教育局/服务商机房)M2 起可选,承接多校集中,school_id 字段从第一天就存在。

---

## 4. 模块拆解与开源复用清单

| 模块 | 策略 | 参考/来源 | 说明 |
|---|---|---|---|
| 设备接入网关(MQTT) | 自研 | ThingsBoard Transport 层设计 | 订阅回执、下发指令、在线状态维护 |
| 指令状态机 + 计划调度 | 自研 | — | **核心差异化**,见 §5.1 |
| 设备激活/准入 | 自研 + 移植 | hmdm-android 的 provisioning | 激活码 → SN 绑定 → 签发设备密钥 |
| 被控端 Agent | 自研 | MeshCentral / ThingsBoard agent 设计参考 | Go 单文件;Windows 服务模式 M0 末 |
| 管理台 Web | 自研 | Element Plus 后台模板起步 | — |
| 文件分发 | 自研 | — | MinIO 预签名 URL + 分块断点续传 + 分批限速 |
| 信息发布 | 自研 | Xibo **数据模型**参考(不抄码,AGPL) | 内容/排期/目标三元模型 |
| 远程桌面(M3) | 自研 | scrcpy server 端原理(Apache 2.0) | MediaProjection 抓屏 + H.264 + 输入注入 |
| Windows Agent(M2) | 自研 | MeshCentral agent 设计参考 | .NET Worker Service |

---

## 5. 核心设计

### 5.1 MQTT 协议与指令状态机 ⭐ 系统的心脏

**Topic 设计**(`{code}`=学校代码,`{sn}`=设备序列号):

| Topic | 方向 | QoS | 用途 |
|---|---|---|---|
| `oneclassmesh/{code}/{sn}/cmd/down` | 服务端 → 设备 | 1 | 指令下发 |
| `oneclassmesh/{code}/{sn}/cmd/up` | 设备 → 服务端 | 1 | 回执/进度 |
| `oneclassmesh/{code}/{sn}/hb` | 设备 → 服务端 | 0 | 心跳与状态上报(60s) |
| `oneclassmesh/{code}/{sn}/lwt` | Broker 触发 | 1 | 遗嘱:异常掉线通知 |

**EMQX ACL**:每台设备只能 pub/sub 自己 `{sn}` 的主题,防越权;Broker 关闭匿名,凭证由激活时签发。

**指令消息**(下行):

```json
{
  "msgId": "uuid(幂等键)",
  "type": "LOCK_SCREEN",
  "payload": { },
  "ts": 1762500000000,
  "sig": "HMAC-SHA256(deviceSecret, msgId|type|payload|ts)"
}
```

**回执消息**(上行):

```json
{ "msgId": "uuid", "status": "SUCCESS", "result": {}, "error": null, "ts": 1762500000123 }
```

**指令类型 v0**(M0/M1 范围):

| type | 说明 | Agent 实现要点 |
|---|---|---|
| LOCK_SCREEN / UNLOCK_SCREEN | 锁屏/解锁 | Device Owner `lockNow()`,或全屏遮罩 Activity |
| SEND_MESSAGE | 弹横幅/弹窗消息 | 系统级覆盖层 + 停留时长 TTL |
| SET_VOLUME | 音量调节 | AudioManager |
| REBOOT | 重启 | Device Owner `reboot()` |
| SHUTDOWN | 关机 | 高危;Android 无公开 API → 走厂商适配层,不支持时降级为「关屏+锁屏」 |
| SCHEDULE_POWER | 定时开关机计划 | RTC alarm;厂商适配层 |
| FILE_PUSH | 文件下发 | URL+token,分块下载(M1) |
| INSTALL_APP / UNINSTALL_APP | 静默安装/卸载 | Device Owner PackageInstaller(M1) |
| AGENT_UPGRADE | Agent 自升级 | 自下载+守护式替换(M1) |

**生命周期状态机**:

```
PENDING ──MQTT投递──▶ DELIVERED ──Agent认领──▶ EXECUTING ──▶ SUCCESS / FAILED
   │                                                    │
   └──设备超时未上线(可配置,默认10min)──▶ EXPIRED(可一键重发)
```

关键规则:

- **幂等**:Agent 以 `msgId` 去重,重复投递只执行一次
- **离线指令**:下发时设备不在线,指令保持 `PENDING` 落库;设备上线后先 HTTP 拉取积压指令(`GET /api/v1/devices/{sn}/commands/pending`)再恢复 MQTT——**不依赖 MQTT 离线消息**(设备重启会丢)
- **在线判定**:心跳 60s,`last_seen_at` 超过 180s 判离线;LWT 触发即时下线标记

### 5.2 数据模型(10 表起步)

```sql
-- 租户与账号
school        (id, name, code, created_at)
sys_user      (id, school_id, username, password_hash, display_name, role, status)

-- 设备
device        (id, school_id, sn, secret, name, model, os_type, os_version,
               agent_version, group_id, status, online, last_seen_at, ip, activated_at)
device_group  (id, school_id, name, parent_id, sort)

-- 指令
command_task   (id, school_id, type, payload, plan_id, created_by, created_at, note)
command_target (id, task_id, device_id, status, result, error, delivered_at, finished_at)
command_plan   (id, school_id, name, cron, type, payload, enabled, next_fire_at, created_by)

-- 内容与发布(M1)
content       (id, school_id, type[audio/image/video/text], name, url, size, meta)
publish_plan  (id, school_id, name, cron, content_id, target_type, target_id, enabled)

-- 审计
audit_log     (id, school_id, user_id, action, object_type, object_id, detail, created_at)
```

`command_task`(一次任务)与 `command_target`(每设备一行、各自状态)拆开,是「1 任务 × N 设备 × 实时结果」的 UI 基础。

### 5.3 安全设计

1. **设备准入**:管理员生成一次性激活码 → 设备输入(或扫码)→ 服务端校验并绑定 SN → 签发 `deviceSecret` + MQTT 凭证 → 激活码作废
2. **传输**:MQTT/HTTP 全 TLS(内网自签证书,deploy 里带证书生成脚本)
3. **指令防伪**:每条指令 HMAC 签名,Agent 验签后才执行——即使 Broker 被攻破也伪造不了「解锁」
4. **RBAC**:角色 = 校级管理员 / 设备运维 / 只读审计员
5. **高危指令二次确认**:SHUTDOWN / UNLOCK / INSTALL_APP 下发时管理台强制确认
6. **审计**:所有指令与登录事件入 `audit_log`,不可删改

---

## 6. 仓库结构(多仓)

```
github.com/oneclassmesh 组织,6 个仓库:

oneclassmesh/           # 总览仓:README、Roadmap、ADR、贡献指南、issue 模板
oneclassmesh-docs/      # 文档仓:架构、协议规范、部署手册、API 文档(中英)
oneclassmesh-agent/     # 客户端仓:android/(Kotlin)+ windows/(.NET,M2)
oneclassmesh-server/    # 内网服务端仓:server/(Spring Boot)+ web/(Vue 管理台)
                        #            + deploy/(docker-compose、EMQX 配置、TLS 脚本)
oneclassmesh-cloud/     # 私有云端仓:多校接入、升级分发、状态汇总(M2 启动)
oneclassmesh-mobile/    # 手机端仓:教师/管理员安卓管理 App(Kotlin + Compose,M2)
```

跨仓契约规则:

1. **协议规范是唯一契约**:MQTT topic / 消息 JSON Schema 在 docs 仓维护并 semver 化;agent/server/cloud 各自声明支持的协议版本,兼容矩阵发布在 docs 仓
2. **依赖只朝协议**:三个代码仓互不依赖对方源码,只依赖协议规范(必要时以 SDK 包形式共享)
3. **安全边界**:设备只连内网服务端;云端只被内网服务端主动外连;云端不可达时,内网全功能自治
4. **发版节奏**:agent 与 server 同步 minor 发版;协议变更必须先在 docs 仓发版

---

## 7. 路线图

### M0:打通闭环(目标 2 周)

> **验收标准:在 Web 上勾选 1 台真实 Android 设备下发锁屏,1 秒内屏幕锁定,结果实时回显到页面。**

- [ ] **deploy(server 仓)**:`docker-compose.yml` 一键拉起 EMQX + MySQL + Redis;EMQX 关匿名、ACL 规则、TLS 证书脚本
- [ ] **server 骨架**:Maven 工程、Flyway 建 10 张表、登录 JWT
- [ ] **server 设备**:激活码生成/核销接口 `POST /api/v1/devices/activate`
- [ ] **server 指令**:下发 API(多设备)、MQTT 网关(订阅回执)、离线拉取接口、指令超时任务
- [ ] **server 推送**:WebSocket,指令结果实时推管理台
- [ ] **agent**:Go 工程(console 模式):连接 → 心跳 → 五指令 → 回执;msgId 幂等 + HMAC 验签;附 ocmctl 联调工具;EMQX Windows 版联调
- [ ] **web**:登录、设备列表(在线状态/心跳时间)、多选下发、实时结果面板

### M1:集控 MVP(4~8 周)

> **验收标准:一个 10+ 台设备的真实班级,管理员日常使用两周,不丢失指令、不留死锁设备。**

- [ ] 设备分组管理 + 多维筛选(状态/分组/关键词)
- [ ] 指令集扩展:SCHEDULE_POWER、SHUTDOWN(带二次确认)、FILE_PUSH、INSTALL_APP、AGENT_UPGRADE
- [ ] 指令管理页:历史任务、逐设备结果、失败原因、一键重发
- [ ] 周期指令:`command_plan` + cron(如每天 22:00 定时关机)
- [ ] MinIO 引入:文件上传/分发全链路
- [ ] 审计日志页
- [ ] 设备详情页:硬件信息、Agent 版本、远程升级
- [ ] 私有化部署包:文档 + 一键安装脚本(面向学校信息老师能装起来)

### M2:校园场景功能

- [ ] 信息发布:内容库(音频/图片/视频/文本)、发布计划(打铃/倒计日/课间宣传)
- [ ] Windows Agent(.NET):注册、心跳、锁屏、消息、文件
- [ ] 静默安装/卸载应用(对接应用仓库)
- [ ] 私有云端(oneclassmesh-cloud):多校接入、升级包分发、状态汇总、区域统一门户
- [ ] 手机端安卓 App(Kotlin + Compose):登录、设备列表、快捷指令、结果推送(经云端中转)
- [ ] 安全策略模块(锁屏密码策略等,标注厂商差异)

### M3:高阶与生态

- [ ] 远程桌面(scrcpy 方案:Agent 内置 screen server,信令走 MQTT,视频流 WebSocket/WebRTC,自适应降帧降质)
- [ ] 屏幕轮巡监控(电子教室场景,参考 Veyon 功能)
- [ ] 班牌 WebOS 应用框架(L3,参考 ClassIntra 的应用层思路)
- [ ] 开放 API + 插件机制

---

## 8. 开源运营

- **仓库**:org `github.com/oneclassmesh` 下 5 个仓库(总览/文档/客户端/内网服务端/私有云端,见 §6);Gitee 镜像同步(国内访问)
- **首发前 checklist**:LICENSE、中英 README、CONTRIBUTING、协议文档(`docs/protocol.md`,由 §5.1 扩写)、CI 绿灯、`v0.1.0` tag、Releases 附 APK + Docker 镜像
- **文档**:协议文档是贡献者的第一入口,优先级最高
- **社区**:Issues 为王;发布后建讨论区(QQ 群/微信群),Roadmap 用 GitHub Project 管理
- **版本节奏**:M0 后每两周一个 patch,功能按里程碑出 minor

---

## 9. 风险与对策

| # | 风险 | 对策 |
|---|---|---|
| 1 | 厂商 ROM 差异:开关机/静默安装在部分设备不可用 | 抽 `VendorAdaptor` 接口;标准 Android 能力为底线,不支持的功能在 UI 明确标注「需厂商支持」 |
| 2 | 关机后设备失联(无真正远程开机) | 产品话术统一为「定时开关机 + 远程关屏锁屏」;文档写清 |
| 3 | 内网长连接被网络设备掐断 | 心跳 + 指数退避重连;MQTT 端口可配;部署文档列防火墙要求 |
| 4 | 小团队节奏失控 | M0 即开源发布招贡献者;里程碑小步交付,每步有验收标准 |
| 5 | 项目名撞名噪音 | 已解决:2026-11-07 GitHub 实测 OneClassMesh 占用 0;备选 Eco/Smart/Uni ClassMesh 均 0 占用;排除:ClassMesh(5 个全 0 星,含 1 个同品类)、OpenClassMesh(0 占用,用户否决)、NetClass(137)、UniClass(136)、ClassHub(340)、ClassOps(11) |

---

## 10. 决策记录(ADR)

| 日期 | 决策 | 理由 |
|---|---|---|
| 2026-11-07 | 技术栈 Spring Boot 3 + Vue 3 | 与 Headwind MDM 同栈可移植源码;国内教育行业生态 |
| 2026-11-07 | 自研为主,按模块吸收 hmdm-android | 无历史包袱;差异化层(指令计划/信息发布/审计)正是开源空缺 |
| 2026-11-07 | 初选项目名 EduMesh / 育联(后更名) | 语义贴合「贯通终端、互联互通」;初选时未查撞名,后实测有 17 个同名项目 |
| 2026-11-07 | 更名:**EduMesh → IvyMesh**(中文为「育联」) | EduMesh 同名噪音多(17 个);IvyMesh 实测 GitHub 精确占用 0 |
| 2026-11-07 | 更名:**IvyMesh → IvyClass**(中文仍为「育联」) | 用户要求 8 字符且体现 class;IvyClass 实测 GitHub 仅 1 个无关 0 星仓库 |
| 2026-11-07 | 更名:**IvyClass → ClassMesh**(中文「育联 → 班联」) | 用户要求体现 Class+Mesh、不要 Ivy;ClassMesh 实测 GitHub 共 5 个仓库全部 0 星(含 1 个同品类活跃小项目) |
| 2026-11-07 | 更名:**ClassMesh → OpenClassMesh**(Open·Class·Mesh 三单词) | 用户定后两词 Class+Mesh;首词我定 Open=开源身份,延续 OpenSSH/OpenStack 命名传统;实测 GitHub 占用 0 |
| 2026-11-07 | 更名:**OpenClassMesh → OneClassMesh**(One·Class·Mesh) | 用户不要 Open;One=一体化,呼应定位原话「一体化教育技术平台」;实测 GitHub 占用 0,总长 11 字符最紧凑 |
| 2026-11-07 | Android 优先,Windows M2 | 对标希沃场景;hmdm-android 可参考 |
| 2026-11-07 | 内网私有化部署为一等公民 | 产品定位「数据不出校园」 |
| 2026-11-07 | License Apache 2.0 | 商用友好,与全部参考项目兼容 |
| 2026-11-07 | 仓库结构:Monorepo → 多仓(总览/文档/客户端/内网服务端/私有云端) | 用户决策;云端私有部署,只被内网服务端主动外连;设备永不直连云端;跨仓以协议规范为唯一契约 |
| 2026-11-07 | 新增手机端仓 oneclassmesh-mobile;技术栈 Kotlin + Jetpack Compose | 用户明确四端结构(被控端/内网服务端/私有云端/管理侧安卓 App);手机端经云端中转访问,不直连校园内网 |
| 2026-11-07 | 中文名定名「雁阵」(替换暂定名「班联」) | 编队意象贴合集控(头雁=管理端,群雁=设备,掉队即感知=心跳/LWT);实测无同名软件品牌;候选同窗/壹班因撞名淘汰 |
| 2026-11-07 | 产品家族命名:雁阵集控/雁管家/鸿雁/雁巢 | 用户定调:集控保留「集控」、被控端用「管家」式命名;雁家族统一意象;仓库名与代码命名空间不变 |
| 2026-11-07 | 中文名与产品家族更名:**雁阵系 → 课脉系**(课脉集控/课脉管家/掌上课脉/课脉中枢) | 用户自拟候选「课脉/壹客」,定「课脉」:课=Class、脉=脉络网络+设备脉搏(双关心跳机制);壹客的「客」字面义偏宾客且同音歧义;实测「课脉」无同名品牌 |
| 2026-11-07 | 中文名定名「**壹课互联**」(用户自拟,合成壹客+课脉两候选),家族:壹课集控/壹课管家/壹课随身/壹课中枢 | 壹课互联 = OneClassMesh 的中文直译(壹=One,课=Class,互联=Mesh);手机端弃「掌上课脉」结构改「壹课随身」;课脉系留档 |
| 2026-11-07 | 被控端技术转向:Android → **Go / Windows 优先** | 用户确认管控对象为 Windows/Linux/国产系统,安卓被控端砍除;Go 一套代码覆盖 Win/Linux/loong64(信创预留);手机端(管理侧 App)保留 Kotlin |
