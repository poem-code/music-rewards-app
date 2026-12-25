# 一、GitHub 相似项目调研（2026-12-25）

> 调研时间：2026-12-25 13:05–13:10（约 20+ 分钟，含两轮检索 + GitHub API 核验）
> 数据来源：GitHub Search / Topics、GitHub API（stargazers/licenses）、项目 README、技术社区文章。星数为 2026-12-25 快照，会随时间变化。

## 1. 结论先行

1. **「听歌→积分→现金提现」没有成熟开源头部项目**。该细分在 GitHub 上基本空白；最接近的只有 DoraMusic（本地播放器 + 听歌得积分/音符 + 签到/抽卡，**无现金提现**，且许可证不明确）和 Capella（Flutter 听歌付费概念，2024 年后停更）。
2. **Flutter 音乐播放器生态成熟，可直接借鉴**：`just_audio`（1.2k★，MIT/Apache-2.0）+ `audio_service`（MIT）是公认后台播放组合，支持**倍速、音量、循环、随机、通知栏/锁屏控制**——完全覆盖本项目播放层。
3. **许可证是选型红线**：头部项目多为 GPL-3.0 / AGPL-3.0（Spotube 51k★、Musify 4.6k★），闭源商用不可直接拿代码；**Mint-Music（MIT，132★）** 是少数可直接参考的宽松许可 Flutter 项目。
4. 建议：**自研为主 + 读代码借鉴 + 用宽松许可依赖库（just_audio / audio_service）**，不 fork 任何 GPL 项目。

## 2. 「听歌赚积分/奖励」类（最接近本项目）

| 项目 | 星数 | 技术栈 | 许可证 | 可借鉴点 |
| --- | --- | --- | --- | --- |
| DoraMusic `dora4/DoraMusic` | 90 | Android 原生 Kotlin + Compose | ⚠️ 未声明标准 OSI 许可证（README 写「声音版权+软著，侵权必究」，仅系统预装免授权） | 听歌 1 分钟 = 10 积分、音符体系、每日签到、抽卡/图鉴、听歌统计；**只读思路，不抄代码** |
| Capella `chintanvajariya/capella` | 0 | Flutter | 未标注 | 听歌给用户付钱（$0.10–0.12/首）、艺术家付费推广模式；2024 后停更 |
| Tiramusic `vagmark30/tiramusic` | 0 | Web + Spotify API | 未标注 | 推荐歌单被听→推荐人得分 |
| PA1's Audio Player `Pavan-makwana/Playlist-App` | — | Web/YouTube IFrame | MIT | 「listen→earn XP→unlock」轻游戏化 |
| Playola Radio `playola-radio/playola-radio-ios` | 小 | Swift/SwiftUI | 未标注 | 按收听时长发奖励积分的电台 App（无现金） |
| Vibrant 类 Web3「listen-to-earn」 | 个位数 | React/Solidity | 未标注 | 代币=积分，**与人民币合规方向冲突，仅作反面参考** |
| slopdotcash `slopdotcash/slopdotcash` | 155 | TypeScript | MIT | 任务激励结算模型（余额/流水/审核状态机） |
| jin2nim/christmasTree | 小 | React | MIT | 「听歌得积分→兑换装饰」教学级 Demo，数据模型可参考 |

**结论**：积分/提现的完整实现无开源可抄。我们按 v2.1 文档自研「积分流水（只追加）+ 兑换状态机 + 心跳计分」，参考 DoraMusic 的积分节奏设计。

## 3. Flutter 音乐播放器（技术栈对标）

| 项目 | 星数 | 许可证 | 备注 |
| --- | --- | --- | --- |
| `team-spotube/spotube` | 51,530 | AGPL-3.0 | v5 起转 Kotlin/Compose Multiplatform；仅作功能对照，**不可闭源借鉴代码** |
| `namidaco/namida` | 7,237 | 自定义 EULA（禁止改名再分发） | 功能最全的 Flutter 播放器：播放列表、歌词、下载、统计 |
| `gokadzev/Musify` | 4,611 | GPL-3.0 | 纯 Flutter + Material You，活跃 |
| `anandnet/Harmony-Music` | 3.1k | GPL-3.0（附加限制） | YouTube 音源，仅参考 UI |
| `iampawan/Flutter-Music-Player` | 1.8k | Apache-2.0 | 老牌本地播放器，含 Flute 插件；2024 后停更 |
| **`kingmuchen/Mint-Music`** | **132** | **MIT** | Flutter + Riverpod + go_router + just_audio + dio，**中文项目、结构最贴近本项目，推荐重点阅读** |
| `motto1/motto-music` | — | Apache-2.0 | Flutter，歌词/下载/缓存管理 |
| `AnsGoo/music-fly` | — | Apache-2.0 | Flutter 连接自建服务端（Navidrome 兼容），后台播放/歌词实现可参考 |

**底层依赖（直接使用，非 fork）**

| 依赖 | 星数 | 许可证 | 能力 |
| --- | --- | --- | --- |
| `ryanheise/just_audio` | 1,227 | MIT / Apache-2.0 | URL/文件/asset 播放、**setSpeed 倍速、setVolume 音量**、playlist、循环、随机、seek |
| `ryanheise/audio_service` | — | MIT | 后台播放、通知栏/锁屏/耳机按键控制 |
| `ryanheise/audio_session` | — | MIT | 音频焦点/打断处理（来电、其他 App 抢占） |

> 播放层结论：本项目 FR-03/04/05/06/07/08/13/38 全部由 `just_audio + audio_service + audio_session` 直接覆盖，无需自研解码。

## 4. 原生 Android 播放器（对照，非本项目技术栈）

SimpMusic 15k★（GPL-3.0）、RetroMusicPlayer 5.4k★、Auxio 4.6k★、Gramophone 2.5k★、SaltPlayerSource 7.9k★（闭源发布/仅 issue 仓库）、MusicFree 30k★（AGPL-3.0，React Native 插件化）。共同点：**都是本地/在线播放器，无积分体系**。

## 5. 服务端/管理后台类似项目

| 项目 | 技术栈 | 许可证 | 可借鉴 |
| --- | --- | --- | --- |
| `QuantumBitstream/Rhythm` | Spring Boot + Vue3 + Element Plus + MySQL + Redis + JWT | — | 音乐管理/播放地址/搜索/推荐后台结构 |
| `Lyb0416/online-music-server` | Spring Boot + MyBatis-Plus + MySQL + Redis + 支付宝 Page Pay | — | **支付宝支付回调 + 手机验证码登录**，与本项目提现渠道直接相关 |
| `lichao1237/vibe-music-server` | Spring Boot 3 + MyBatis-Plus + MySQL + Redis + MinIO | MIT | Spring Boot 3 工程骨架、歌曲/歌单/上传 |

## 6. 对本项目的选型结论

- **客户端**：Flutter + `just_audio` + `audio_service` + `audio_session` + Riverpod + go_router + dio（与 Mint-Music 同套路，MIT 依赖，商用无风险）。
- **后端**：Spring Boot 3 + MyBatis-Plus + MySQL 8 + Redis + 对象存储（OSS/COS）+ 微信/支付宝企业付款到零钱/转账。
- **借鉴方式**：读 Mint-Music / DoraMusic 的播放与积分设计思路，**不复制代码**；所有 GPL/AGPL 项目仅作功能对照。
- **风险**：GPL/AGPL 代码混入会传染闭源；DoraMusic 许可证不明确，必须回避直接复制。

## 7. 附：本项目仓库

已创建：https://github.com/poem-code/music-rewards-app （公开，main 分支，文档阶段）
