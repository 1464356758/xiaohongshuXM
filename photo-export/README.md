# 美妆图文工具（普通图片版）

独立的 Android 美妆图文工具，不修改旧的「美妆实况图文工具」。包含单品选题、笔记文案、参考风格海报与普通图片修图导出。

## 功能

- DeepSeek 一次生成 10 个具体单品选题，结果在本机保留；点击使用后才进入文案。
- 生成笔记标题、正文、标签和海报要点，支持修改、复制和本机保存。
- 本地生成封面、色号解析、上妆对比、适合人群四类 1080×1440 海报，无需额外生图 API。
- 批量导入 JPG、PNG、WebP，最多同时保留 20 张。
- 3:4、4:5、1:1 和原比例裁切，支持拖动调整构图。
- 清透、裸粉、冷蓝、奶油四种预设。
- 亮度、对比度、饱和度、色温、锐化、颗粒微调。
- 标准或高清 JPG，可调质量，支持保存当前与批量导出。
- Android 10 及以上通过 MediaStore 保存到 `Pictures/清透图片`。
- 可选备份到原仓库 `1464356758/xiaohongshuXM` 的 `photo-export/exports/`；默认关闭，Token 仅保存在本机。

## 参数与隐私

图片完全在本地通过 Canvas 重新绘制并编码为 JPG。导出会去掉原图 EXIF 等元数据；不会写入虚假的手机品牌、机型、镜头或拍摄参数，也不承诺绕过任何平台的 AI 内容识别。发布 AI 生成内容时应遵守平台声明规则。

## 源码位置

- Web 界面：`index.html`，构建时自动复制到 Android assets。
- Android 壳：`app/src/main/java/com/xhs/photoexport/MainActivity.java`
- 应用 ID：`com.xhs.photoexport`
- 版本：2.0（versionCode 2）

旧版应用及旧仓库文件均不改动。本项目放在原仓库的 `photo-export/` 独立目录。
