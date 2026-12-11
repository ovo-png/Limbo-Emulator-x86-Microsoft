# 安全策略 — Limbo-Emulator-Microsoft

## 说明
本项目是非官方二次修改版本，基于原始 Limbo Emulator（及 QEMU 等上游组件）。本文件只说明本修改版的安全问题处理方式，不替代 LICENSE、NOTICE.md 或上游项目自身的安全策略。

## 适用范围
本策略覆盖本仓库维护的修改代码、构建脚本、发布配置、APK 打包内容，以及 Limbo-Emulator-Microsoft 发布页提供的构建产物。

以下内容不属于本项目独立修复范围：
- 原始 Limbo Emulator 上游代码本身的问题
- QEMU 及其他第三方组件的底层漏洞
- 第三方操作系统镜像、qcow2/vhd 文件、网盘整合包
- 设备系统、ROM、Root 环境及其他模拟器

上游漏洞请同步到对应上游项目；本项目会在能力范围内跟进合并补丁，但不承诺全部及时修复。

## 不要公开提交安全漏洞
请不要在公开 Issue、Discussion、Pull Request、群聊或评论区直接发布漏洞细节、利用代码或复现步骤[[(GitHub)]](http://raw.githubusercontent.com/github/copilot-engine-sdk/HEAD/SECURITY.md?f_link_type=f_linkinlinenote&flow_extra=eyJkb2NfaWQiOiI4N2IxMzgzNzE0NzRmMDdjLTc5MGU1MWY4NDY2OGZkNDUiLCJpbmxpbmVfZGlzcGxheV9wb3NpdGlvbiI6MCwiZG9jX3Bvc2l0aW9uIjowfQ%3D%3D "[(GitHub)]")。

优先通过 GitHub 的「Report a vulnerability」私密漏洞报告入口提交（仓库 Security 标签页）；如果没有开启，请通过发布页或仓库中提供的私密联系方式联系维护者。

## 报告内容
提交时尽量包含：
- 应用版本、Release 标签、commit 号
- 设备型号、Android 版本、CPU 架构
- 漏洞类型与影响（如任意代码执行、权限提升、数据泄露、崩溃）
- 完整复现步骤
- 概念验证（PoC），如方便
- 你认为可行的修复方向

不要上传真实账号、密钥、个人隐私数据或他人文件。

## 响应与披露
- 维护者会在收到后尽快确认，建议以 7 天内首次回复为目标（个人项目，不保证固定 SLA）
- 确认问题后，会评估严重程度并尝试修复或给出规避方案
- 在修复或缓解措施发布前，请不要公开细节
- 修复后可在 Release 说明或安全公告中注明，是否署名由报告者选择

本项目是个人开源项目，没有付费漏洞赏金计划，也不提供商业安全保障。

## 使用安全提示
- 只从本仓库 Release 或明确公布的渠道下载 APK
- 第三方镜像来源、完整性和安全性由提供方负责，使用前自行校验
- 运行来源不明的镜像存在风险，建议在隔离环境中测试
- 本项目按现状提供，不保证绝对安全；详见 NOTICE.md 免责条款
