# 聆境音乐 · Android 电视播放器 2.0.2

2.0.2 新增关联目录扫描、视频播放与自动隐藏控件，扩展歌词与封面来源，并支持识别 WMA 等媒体格式。

2.0.1：修复桌面图标底板、手机图标裁切和启动页矩形背景；启动页停留 3 秒后平滑淡出。

2.0：在线匹配仅更新歌词与封面，首次播放、列表预览及重新匹配均不覆盖歌名和歌手。

1.9.1：新增可记忆的深浅光感玻璃主题，默认亮色；统一弹窗、列表及菜单图标，适配摄像头区域。修复设置返回闪烁、亮色进度可读性、歌词手动匹配和当前曲目重复点击重播。

音乐源支持群晖 NAS 和本地目录。通过系统目录选择器授权本地文件夹，递归导入并去重；鸿蒙卓易通的目录可见范围取决于其文件提供程序。

群晖未登录时进入设置会扫描当前 IPv4 网段的 DSM 5000/5001 端口，支持手动地址。登录后显示账号卡片，退出清除本机凭据并阻止自动登录；当前头像与名称使用账号首字和账号名。

主题页提供深浅预览，切换后保留当前页面。修复快速方向键切换时的多行焦点残留；重新匹配歌词和封面保留已有歌名、歌手和专辑信息。

已移除阿里云盘支持。已移除云盘登录、接口和专用播放链路；升级后自动清除旧云盘凭据，并过滤原有云盘曲目。群晖配置、曲目、收藏及元数据继续保留。

当前播放的曲目在列表右侧显示音柱，播放时跳动、暂停时静止；选择焦点与当前播放标记独立。验证脚本：`test/playing_marker_regression.py`。

1.6：列表选中项放大约 4.5%，增加 190ms 缩放与卡面过渡，焦点光圈加粗并预留裁剪边距。滚动容器不参与焦点缩放，首页冷启动不再重复构建。音乐资料库卡片、顶部入口直接进入播放列表。专项验证：`python3 test/focus_presentation_regression.py`。

1.5 更新：歌曲、队列、目录、搜索结果和分类网格改为原生可回收虚拟列表。设置 → 音乐目录 → 自定义首页页签，可创建相声、听书等页签，独立导入 群晖 NAS目录，支持重命名、排序和删除。首页菜单也保留管理快捷入口。删除页签保留服务器源文件。

电视统一使用遥控器返回键：设置详情返回分类，分类返回首页；目录返回上级，到根目录后退出。设置、目录与新建页签不显示关闭、返回、上级或取消按钮；保存和导入等业务操作保留。

长列表回归：先启动 `YY_VIRTUAL_TRACKS=2000 python3 test/fake_dsm.py 18081`，再运行 `test/virtual_list_regression.py`、`test/home_modules_regression.py` 和 `test/layout_clipping_regression.py`。覆盖 2000+ 条数据、遥控器连续选择、返回恢复位置、模块生命周期和短屏按钮裁剪。

原生 Android 应用，默认进入音乐首页。按照最新电视截图改为深灰背景、灰色卡片、白色遥控焦点；所有音乐源和配置集中在设置。

## 系统截图

### 播放页

专辑封面、歌词与播放控制集中展示，支持收藏、切歌、队列及音效操作。

![聆境音乐播放页](assets/screenshots/player.png)

### 音乐目录

浏览群晖目录并导入音乐或听书，也可管理独立的首页页签。

![音乐目录与首页页签](assets/screenshots/music-directory.png)

### 主题外观

提供深色和亮色两套光感玻璃主题，切换后自动保存选择。

![深浅主题预览](assets/screenshots/themes.png)

## 安装与使用

安装 `YunYingMusic-2.0.2-tv.apk`，支持同签名覆盖升级。

```bash
adb connect <电视IP>:5555
adb install -r YunYingMusic-2.0.2-tv.apk
```

1. 启动进入音乐首页；按遥控器菜单键选择「设置」或「播放列表」。
2. 配置群晖 NAS 并保存。
3. 目录列表按右键可直达底部导入按钮，末项按下进入确认；确认按上回到列表。在「音乐目录」打开「添加音乐目录」，进入文件夹，选择「导入音乐」或「导入听书」，添加单个文件或当前目录。重复内容跳过，导入包含所有子目录。
4. 关闭设置，播放列表选曲。播放页可收藏、切换模式、上一首/下一首、定位进度、打开队列与音效。
5. 播放工具栏的「音效」直接切换五种模式；「更多」中调整播放偏好。首页菜单中的「我的」提供收藏、历史、歌单、听书和服务设置。「搜索」提供五列遥控键盘、首字母/全拼检索、建议和双列结果。

## 已实现

- 通过 DSM FileStation 浏览、导入和播放群晖文件。
- 后台播放、前台通知、MediaSession 媒体键；列表/单曲循环、随机播放。
- 收藏、最近播放、听书历史、播放列表、队列和进度保存本机。恢复上次队列时保持暂停。
- 在线歌词/封面/歌手头像及缓存。推荐、数量与资料库使用真实状态；没有虚构会员和已购资源。
- 原声、3D丽音、超重低音、HiFi现场、3D环绕。使用 Equalizer/BassBoost/Virtualizer/PresetReverb 处理解码后的音频；设备不支持的处理器自动降级。
- 播放页音效按钮直接打开五种模式单选，立即生效并记忆选择；设置页已移除重复音效分类。
- 各页面标题与滚动内容隔离，白色聚焦、底部渐隐、页面/抽屉过渡，尊重系统关闭动画。

## 构建与验证

需要 JDK、`~/android-sdk/platforms/android-34` 和 build-tools34.0.0。

```bash
bash build.sh
```

继续使用 `keystore/yunying.jks`，生成1.9版本 APK（minSdk21，targetSdk34）。不要替换签名文件。

测试探针是独立 APK，不进入正式包。模拟器 NAS 指向 `10.0.2.2:18080`，测试账号任意。

```bash
YY_SCROLL_TRACKS=20 python3 test/fake_dsm.py 18080
bash test/ui-probe/build.sh
adb install -r YunYingMusic-2.0.2-tv.apk
python3 test/tv_smoke.py
python3 test/scroll_regression.py
python3 test/motion_regression.py
python3 test/playback_regression.py
python3 test/effects_dialog_regression.py
adb shell am instrument -w com.yunying.music.test/.NasOnlyProbe
adb shell am instrument -w com.yunying.music.test/.SoundProbe
```

音效探针的7种格式夹具需要预先位于 `/tmp/yy-effects-formats/tone.*`（MP3、FLAC、AAC、M4A、WAV、OGG、OPUS）。测试源额外提供20条可播放的音频用于长列表滚动验证，正式 APK 不附带这些测试数据。

群晖升级兼容验证：`NasOnlyProbe` 检查旧凭据清理、混合来源过滤和群晖收藏/元数据保留。

新版直接截图：`screenshots/reference-*.png`。布局依据及内容约定见 DESIGN.md、PRODUCT.md，拼音字典许可见 THIRD_PARTY_NOTICES.md。

## 限制

解码和音效最终取决于电视设备；未新增 APE/DSD 解码器。在线元数据可能匹配同名版本。没有商业平台购买、会员、付费听书或在线推荐接口；已购区域为真实空状态。真实电视遥控器和硬件帧率仍需实机验证。

## 1.5 更新

- 音乐首页采用补充参考图排版；顶部第三个按钮进入当前播放，播放音柱随播放/暂停状态变化。
- 设置全屏布局、表单间距及白色焦点统一到首页风格。
- 导入目录固定确认区，明确连接遥控器右键、上下键的焦点路径。无音频目录显示说明。
- 首页返回或菜单退出均先确认，默认「继续使用」，确认退出会停止播放。
- 本次回归：`python3 test/settings_home_regression.py`（先启动 fake_dsm）。

## Git 仓库与签名

仓库仅跟踪源码、资源、脚本、测试和文档；构建输出、运行截图、备份、APK 与 `keystore/` 均留在本地；README 展示截图保存在 `assets/screenshots/` 并随源码提交。要生成可覆盖现有安装的 APK，须自行安全备份并恢复原 `keystore/yunying.jks`。缺少密钥时构建脚本会生成新的开发签名，该签名不能覆盖原签名安装。请勿将私钥或真实账号凭据提交到仓库。
