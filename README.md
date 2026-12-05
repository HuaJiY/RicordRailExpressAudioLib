# Ricord Rail Express Audio Library

Ricord Rail Express 的必装音频前置，适用于 Minecraft 1.21.1 和 Fabric。将音频前置 JAR 放到客户端和服务器的 `mods` 目录，与列车本体及现有的 `sre-lib` 一起安装。 [下载音频前置](https://github.com/HuaJiY/RicordRailExpressAudioLib/releases)

## 制作音频资源

| 项目 | 要求 |
| --- | --- |
| 资源路径 | 文件放在 `src/main/resources/assets/<namespace>/sounds/`。事件定义放在同一命名空间的 `sounds.json`。小写文件名和子目录与定义保持一致。 |
| 声音事件 | 本体注册事件，前置库提供声音文件和播放定义。替换已有音效时保留事件 ID、资源命名空间和路径。新增本体音效时同步补上注册和资源定义。 |
| 文件格式 | 使用只含 Vorbis 音轨的 OGG。源文件若同时封装视频和 Vorbis 音频，可以用 `ffmpeg -i input.ogg -map 0:a:0 -c:a copy output.ogg` 提取原音轨。 |
| 播放方式 | 较长的配乐设置 `"stream": true`。现有事件的流式播放设置随定义保留。 |

以梦魇配乐为例，事件 ID 是 `starrailexpress:role.dream.psycho`，`sounds.json` 里的音源名是 `starrailexpress:role/dream`，对应 `assets/starrailexpress/sounds/role/dream.ogg`。

## 构建与联调

1. 用 Java 21 运行 `gradlew.bat build`（Windows）或 `./gradlew build`（Linux、macOS）。构建产物在 `build/libs`。
2. 更新本体仓库 `libs` 中的音频前置 JAR。更新库版本时，同步调整本体 `gradle.properties` 中的 `ricord_audio_lib_version`，让构建依赖与 Fabric 要求的版本一致。
3. 用本体的 `runClient` 触发改过的音效，确认能实际播放。检查本体与前置的产物，确保音频只由前置提供。需要上传时，将已验证的 JAR 放到私有仓库相应的版本发布页。
