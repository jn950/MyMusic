# MyMusic（车载音乐 / 播客 / 广播播放器）

独立拆分出来的轻量级车载与大屏音乐播放端（`com.mycar.music`），专注于音乐、播客/有声书与在线广播播放，支持方向盘媒体键、遥控器操作以及与 `VoiceControl`（`com.mycar.voice`）的语音联动控制。

- **包名**：`com.mycar.music`
- **版本**：`1.0` (`versionCode 1`)
- **兼容范围**：Android 7.0+ (`minSdk 24` / `targetSdk 34`)
- **支持架构**：`armeabi-v7a` / `arm64-v8a` / `x86_64`

---
![截图](/img/img1.png)
![截图](/img/img2.png)
![截图](/img/img3.png)
![截图](/img/img4.png)
![截图](/img/img5.png)
![截图](/img/img6.png)

## ✨ 核心功能

1. **多源在线音乐与搜索**
   - 支持酷我、网易云音乐检索与播放，支持歌单推荐、榜单、歌词同步居中显示与无歌词动态跳动律动条。
   - 支持搜索历史记忆与输入框一键清空。
2. **播客 / 有声书 / 在线广播**
   - 独立「播客」与「广播」分区：支持喜马拉雅、Apple Podcasts、小宇宙 TOP50 及多分类在线广播电台。
   - 首页推荐歌单下方集成推荐播客卡片。
3. **播放控制与大屏交互**
   - 支持列表循环 / 单曲循环 / 随机播放切换、定时关闭、我的收藏管理及本地音乐扫描。
   - 支持车机方向盘上一首 / 下一首媒体键、电视盒子遥控器焦点导航，以及退出确认弹窗。
   - 设置页支持启动默认播放/暂停开关、默认歌词界面开关、音效均衡器（EQ）与音量压低（Duck）响应。
4. **语音控制联动**
   - 接收 `com.mycar.music.ACTION_VOICE_CMD` 广播与启动指令，支持语音点歌、切歌、暂停/继续、循环模式切换、定时关闭与语音退出。

---

## 📁 代码结构

- `app/src/main/java/com/mycar/music/MainActivity.kt`：主界面、播放器控制、歌词/律动显示、设置与广播接收
- `app/src/main/java/com/mycar/music/MusicRepository.kt`：音乐、播客、有声书与广播数据请求与解析
- `app/src/main/java/com/mycar/music/EqualizerView.kt`：均衡器视图
- `app/src/main/java/com/mycar/music/AssetCrypto.kt`：加密资源包（`core.pak`）解密加载

---

## 🛠️ 编译构建

工程根目录下提供 `build.bat`（会先加密资源打包生成 `core.pak`，再分 ABI 构建）：

```bat
:: Debug 构建
build.bat assembleDebug --no-daemon

:: Release 构建（已启用 minifyEnabled + shrinkResources）
build.bat assembleRelease --no-daemon
```

输出产物位于 `app/build/outputs/apk/debug/` 与 `app/build/outputs/apk/release/`（按 `armeabi-v7a`、`arm64-v8a`、`x86_64` 分包）。
