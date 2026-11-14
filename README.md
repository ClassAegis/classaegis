# OneClassMesh 壹课互联

> 简单易用的校园内网一体化教育技术平台——贯通校园终端实现互联互通,打造属于校园的智能生态系统。

🚧 **项目处于规划阶段**。完整规划书见 [PLAN.md](PLAN.md)。

## 它是什么

在学校自己的内网里,用一个 Web 控制台集中管理所有班级大屏、一体机、班牌、办公终端:

- **集控底座**:设备接入、指令通道、状态监控、审计留痕,数据不出校园
- **设备管理**:分组筛选、计划任务、文件分发、静默安装、信息发布
- **应用生态**(远期):班牌 WebOS 应用框架,打造校园智能生态
- **私有云端**(可选,M2):多校集中监控、升级包分发、区域统一门户

**产品家族**:壹课集控(平台)· 壹课管家(被控端)· 壹课随身(手机端)· 壹课中枢(私有云端)

## 技术栈

Spring Boot 3 · EMQX · MySQL · Redis · MinIO · Vue 3 + Element Plus · Go(被控端)· Kotlin(手机端)

## 仓库结构(多仓)

| 仓库 | 内容 |
|---|---|
| `oneclassmesh` | 总览:Roadmap、ADR、CONTRIBUTING(旗舰入口) |
| `oneclassmesh-docs` | 架构、协议规范、部署手册(中英) |
| `oneclassmesh-agent` | 客户端:Android Agent + Windows Agent |
| `oneclassmesh-server` | 核心仓:内网服务端 + Web 管理台 + 部署编排 |
| `oneclassmesh-cloud` | 私有云端:多校接入、升级分发(M2) |
| `oneclassmesh-mobile` | 手机端安卓 App:教师/管理员移动管控(M2) |

## 路线图

| 里程碑 | 内容 | 状态 |
|---|---|---|
| M0 | 打通最小闭环:1 台设备,锁屏/消息/音量/重启四条指令,结果实时回显 | 🔜 下一步 |
| M1 | 集控 MVP:分组、计划任务、文件分发、审计 | 规划中 |
| M2 | 信息发布、Windows Agent、私有云端、手机端 App | 规划中 |
| M3 | 远程桌面、屏幕监控、应用生态 | 规划中 |
| — | 规划书 | ✅ v0.1 |

## License

AGPL-3.0-only


## 许可证与社区规则

本项目原创代码与文档采用 [AGPL-3.0-only](LICENSE)。第三方材料保留原许可。参见 [安全策略](SECURITY.md)、[贡献指南](CONTRIBUTING.md) 和 [行为准则](CODE_OF_CONDUCT.md)。
