<p align="center">
  <a href="https://open.urdeer.top/603AI"><img src="jadx-project/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="112" alt="603AI应用图标"></a>
</p>

<h1 align="center">603AI</h1>

<p align="center">把603寝室装进口袋，和四位室友离线聊天，收藏喜欢的语录。</p>

<p align="center">
  <a href="https://github.com/Deer603/603AI/releases/tag/V1.0.0"><img src="https://img.shields.io/badge/release-V1.0.0-E7B73C?style=flat-square" alt="正式版V1.0.0"></a>
  <a href="#运行要求"><img src="https://img.shields.io/badge/Android-8.0%2B-388453?style=flat-square" alt="Android8.0及以上"></a>
  <a href="https://github.com/Deer603/603AI/releases/download/V1.0.0/603AI-1.0.0.apk"><img src="https://img.shields.io/badge/download-APK-388453?style=flat-square" alt="下载603AI安卓安装包"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-555555?style=flat-square" alt="MIT许可证"></a>
  <a href="#工程结构"><img src="https://img.shields.io/badge/source-Apktool%2FJADX-555555?style=flat-square" alt="Apktool与JADX恢复工程"></a>
  <a href="https://github.com/Deer603/603AI/stargazers"><img src="https://img.shields.io/github/stars/Deer603/603AI?style=flat-square&amp;color=545454" alt="GitHub星标数"></a>
</p>

<p align="center">
  <a href="https://open.urdeer.top/603AI">项目介绍</a> ·
  <a href="https://ai.urdeer.top/chat">网页聊天</a> ·
  <a href="https://ai.urdeer.top/app/">客户端下载</a> ·
  <a href="#快速入门">快速入门</a> ·
  <a href="#主要功能">主要功能</a> ·
  <a href="#工程结构">工程结构</a> ·
  <a href="#修改语料与界面">修改语料与界面</a>
</p>

## 快速入门

### 运行要求

Android版支持Android8.0（API26）及以上系统。聊天、语录和3D寝室都能离线使用，无需注册账号或配置API密钥。

1. 在Android手机上[下载603AI-1.0.0.apk](https://github.com/Deer603/603AI/releases/download/V1.0.0/603AI-1.0.0.apk)并安装。版本说明见[V1.0.0发行页](https://github.com/Deer603/603AI/releases/tag/V1.0.0)。
2. 打开603AI，选择困困、朴AI、龟龟或探戈。可以直接提问，也可以点一条推荐话题。
3. 在「语录」中搜索感兴趣的主题，收藏一句喜欢的话，或围绕它继续聊。想换位室友，就去「寝室」里点一下他的角色。

在电脑或其他手机上可以直接[打开网页聊天](https://ai.urdeer.top/chat)。想把角色接入自己的应用，可查看[603AI的API接入指南](https://ai.urdeer.top/)。

## 主要功能

| 室友 | 可以聊什么 | 试着问一句 |
| --- | --- | --- |
| 汇元AI（困困） | 成长、学习、创业与日常安排 | 想学的东西太多，今天先做哪件事？ |
| 朴AI | 电脑、Linux、音乐 | 旧电脑装Linux可以拿来做什么？ |
| 龟龟AI | 养龟、RoboMaster、嵌入式开发 | 第一次养龟要准备什么？ |
| Tango AI（探戈） | 编程、游戏、美食与生活 | 学编程可以从哪个小项目开始？ |

- 切换室友时，头像、问候语和回复风格一起变化。没想好聊什么，可以用「随机灵感」抽一句语录。
- 在3D寝室中移动视角，点选室友进入对话。对话和语录可以复制，也可以通过系统分享给朋友。
- 在「我的」查看每日语录、提问次数和常聊主题。聊天记录、收藏、角色选择及统计都留在当前设备，可以在应用内清除。

Android版从本地JSON语料匹配关键词，再用对应角色的话术组织回复。界面里的“联网比对”等步骤是演示效果，回答不依赖实时搜索或云端推理。

## 工程结构

本仓库整理了从Android安装包恢复的两套工程。应用包名为`com.luchime.huiyuan`。

| 目录 | 用途 |
| --- | --- |
| [apktool-project](apktool-project/) | 编辑资源、角色语料和Smali，重新打包APK |
| [jadx-project](jadx-project/) | 阅读反编译的Java代码和界面逻辑 |
| [source-alternatives/simple-business](source-alternatives/simple-business/) | 对照另一份业务代码反编译结果 |

[Apktool配置](apktool-project/apktool.yml)记录了应用版本和SDK要求。[JADX工程的Gradle配置](jadx-project/app/build.gradle)保留了Android项目结构，依赖声明仍为TODO，仓库没有Gradle Wrapper。可用Android Studio阅读代码。需要生成APK时，请使用下面的Apktool流程。

## 修改语料与界面

修改Android版的语料时，从[apktool-project/assets](apktool-project/assets/)开始。

| 文件 | 内容 |
| --- | --- |
| [huiyuan_engine.json](apktool-project/assets/huiyuan_engine.json) | 困困的主题语录与回复配置 |
| [piaoai_engine.json](apktool-project/assets/piaoai_engine.json) | 朴AI的语料与回复配置 |
| [guigui_engine.json](apktool-project/assets/guigui_engine.json) | 龟龟的语料与回复配置 |
| [tango_engine.json](apktool-project/assets/tango_engine.json) | 探戈的语料与回复配置 |
| [corpus_blueprints.json](apktool-project/assets/corpus_blueprints.json) | 主题、关键词与语料扩展模板 |
| [room603/index.html](apktool-project/assets/room603/index.html) | 3D寝室场景及交互 |

一条基础语录用`cat`表示分类，`keys`列出匹配关键词，`text`保存展示内容。

```json
{
  "cat": "成长",
  "keys": ["学习", "练习", "进步"],
  "text": "把一个大目标拆成今天能完成的小动作。"
}
```

图标与主题资源在[apktool-project/res](apktool-project/res/)。如果还要维护阅读工程，请把对应资源同步到[jadx-project/app/src/main](jadx-project/app/src/main/)。

阅读业务逻辑可从[应用入口MainActivity.java](jadx-project/app/src/main/java/com/luchime/huiyuan/MainActivity.java)开始。同目录下的`HuiyuanEngine.java`负责关键词匹配、角色话术和随机语录，`CorpusExpander.java`与`PersonaCorpusExpander.java`负责扩展语料，`AppRepository.java`负责保存对话与收藏。界面代码在[ui目录](jadx-project/app/src/main/java/com/luchime/huiyuan/ui/)。

Apktool构建的是`apktool-project`中的文件。修改JADX生成的Java代码不会自动改变APK，逻辑改动需要同步到对应的Smali。

## 重新打包APK

准备Java运行环境、Apktool3.0.3、Android SDK Build-Tools中的`zipalign`和`apksigner`，以及Platform-Tools中的`adb`。把工具加入`PATH`，在仓库根目录执行以下命令。

### 1.打包和对齐

```sh
mkdir -p dist
apktool b apktool-project -o dist/603AI-1.0.0-unsigned.apk
zipalign -P 16 -f 4 dist/603AI-1.0.0-unsigned.apk dist/603AI-1.0.0-aligned.apk
```

### 2.用自己的密钥签名

将示例中的密钥库路径和别名替换为实际值。请将密钥库保存在仓库外，密码按命令行提示输入。

```sh
apksigner sign \
  --ks /path/to/your-release.keystore \
  --ks-key-alias your-key-alias \
  --out dist/603AI-1.0.0.apk \
  dist/603AI-1.0.0-aligned.apk
```

### 3.安装到设备

连接已开启USB调试的Android设备。覆盖安装需要与原应用使用相同的签名。如果签名不同，请先保留重要记录，卸载旧应用会清除本地数据。

```sh
adb install -r dist/603AI-1.0.0.apk
```

## 源码包与许可

[发行页](https://github.com/Deer603/603AI/releases)中的APK可直接安装。要阅读或修改工程，请下载[源码ZIP](https://github.com/Deer603/603AI/archive/refs/heads/main.zip)。

603AI的原创代码采用[MIT许可证](LICENSE)。第三方组件及另有授权说明的素材沿用各自的许可与版权声明。
