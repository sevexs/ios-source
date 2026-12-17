# 0513软件源

面向**未越狱**设备的 iOS 应用源（AltStore / SideStore 格式），分发本人开发或获授权分发的未签名 IPA。仅做应用分发，不含任何越狱插件。

**源地址**：`https://sevexs.github.io/ios-source/source.json`
**源标识**：`com.sevexs.iossource`（勿改，改了会被客户端当成新源）

添加方式：AltStore → Sources → 加号 → 粘贴上面地址；SideStore 同理。

## 收录应用

| 应用 | Bundle ID | 说明 | 版本 |
| :--- | :--- | :--- | :--- |
| PostBox | `com.simplycode.PostBox` | 越狱源浏览器 · deb 下载器 | 0.8.1 |
| 航映 | `com.hangying.player` | 本地视频播放器 | 1.2.3 |
| 慧生活 | `com.hobson.huilife` | 校园生活服务 | 1.3.2 |

## 目录结构

| 路径 | 说明 |
| :--- | :--- |
| `source.json` | 源清单，声明名称、图标、应用列表与各版本下载地址 |
| `icons/` | 源图标与各应用图标 |

## 发布新版本

1. 在 Releases 上传 `xxx.ipa`，拿到 `downloadURL`
2. 在 `source.json` 对应应用的 `versions` **数组首位**插入新版本（`version` / `date` / `downloadURL` / `size` / `minOSVersion`）
3. 同步更新 `featuredApps`（首页推荐位）
4. 提交后 GitHub Pages 即时生效，AltStore 下拉刷新即可看到更新

> 越狱插件请走另一个源：[0513源](https://sevexs.github.io/)（仓库 [sevexs.github.io](https://github.com/sevexs/sevexs.github.io)）
