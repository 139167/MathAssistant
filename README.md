# MathAssistant · 数学小导师

一个面向中学生的 Android 数学学习助手：知识点树、水平自测、错题复习、AI 在线问答、拍照批改作业。

用 **Kotlin + Jetpack Compose** 从零实现，单 Activity + Compose Navigation，无后端依赖（AI 能力通过 Dify API 接入）。

---

## 功能

| 模块 | 说明 |
|---|---|
| **知识广场** | 知识点树状图（章节 → 子主题 → 知识点），点击进入讲解页 |
| **知识点详情** | 概念讲解 + LaTeX 公式渲染 + 关联教学视频（`VideoView` 读 assets） |
| **水平测试** | 知识点级自测，记录掌握/薄弱状态 |
| **复习** | 按薄弱知识点生成复习清单，汇总历史错题 |
| **在线问答** | 接 Dify 对话应用，SSE 流式输出，自动过滤 `<think>` 思考片段 |
| **图片识别** | CameraX 拍照 / 相册选图 → 上传 → AI 批改作业，流式返回讲解 |
| **我的空间** | 学习统计、错题库、薄弱知识点 |

底部导航共 6 项，与上表一一对应。

---

## 技术栈

| 层 | 选型 |
|---|---|
| 语言 / UI | Kotlin · Jetpack Compose · Material 3 |
| 导航 | Navigation Compose（单 Activity） |
| 网络 | OkHttp 4（手写 SSE 流式解析） |
| 相机 | CameraX 1.3 |
| 视频 | 框架自带 `VideoView` + `MediaPlayer`（从 assets 读） |
| 公式渲染 | AndroidMath（LaTeX → 原生渲染）+ 自写降级渲染器 |
| 图片加载 | Coil |
| 权限 | `rememberLauncherForActivityResult`（androidx.activity） |

最低 API 24（Android 7.0），target API 36。

> `build.gradle.kts` 里的 **Room / Retrofit / Media3 / Accompanist** 目前只是声明了依赖，代码里没有任何引用——详见文末「已知限制」。

---

## 目录结构

```
app/src/main/java/com/example/mathassistant/
├── MainActivity.kt                  单 Activity + Compose NavHost + 底部导航
├── api/
│   ├── ChatApiService.kt            Dify 对话（SSE 流式）
│   └── ImageApiService.kt           图片上传 + 批改
├── data/
│   ├── KnowledgePointManager.kt     知识点树数据与查询
│   ├── KnowledgePointDetail.kt
│   └── VideoManager.kt              知识点与教学视频映射
├── ui/
│   ├── screens/                     各功能页面
│   └── theme/                       Material 3 主题
└── utils/
    ├── AndroidMathRenderer.kt       AndroidMath 渲染封装
    ├── LatexRenderer.kt
    └── SimpleLatexRenderer.kt       AndroidMath 不可用时的降级
```

---

## 构建与运行

### 1. 环境

- Android Studio（Ladybug 或更新，自带 JDK 17 用于跑 Gradle）
- Android SDK：compileSdk 36，minSdk 24
- 源码编译目标是 **Java 11**（`compileOptions` / `kotlinOptions.jvmTarget`）

### 2. 配置 API Key

项目不使用任何硬编码密钥。密钥放在仓库根目录的 `config.properties`（该文件已被 `.gitignore` 忽略，不会提交）。

```bash
# Windows
Copy-Item config.properties.example config.properties

# macOS / Linux
cp config.properties.example config.properties
```

然后填入自己的值：

```properties
DIFY_CHAT_API_KEY=app-xxxxxxxxxxxxxxxx
DIFY_IMAGE_API_KEY=app-xxxxxxxxxxxxxxxx
DIFY_BASE_URL=http://your-dify-host/v1
```

Gradle 会读取这个文件并注入 `BuildConfig.DIFY_CHAT_API_KEY` 等字段，代码里通过 `BuildConfig` 取用。**没有 `config.properties` 也能编译**，只是联网功能不可用。

获取 Key：Dify 控制台 → 应用 → 访问 API → API 密钥。

### 3. 编译

```bash
./gradlew assembleDebug
# 或直接在 Android Studio 里 Run
```

### 4. 关于 HTTP 明文

`res/xml/network_security_config.xml` 允许对 Dify 主机使用明文 HTTP（因为自建实例常常只有内网域名）。如果换成 HTTPS 服务，请把该域名从白名单移除，并把 `DIFY_BASE_URL` 改成 `https://`。

---

## 已知限制

- **数据全部在本地内存**：知识点、错题、学习记录没有持久化，杀掉进程就没了。`Room` 依赖已声明但没用上，这是下一步最该补的一块。
- **视频资源不在仓库内**：教学视频需要放到 `app/src/main/assets/teaching_video/`（`VideoManager` 按这个目录名找）。仓库里没有视频，所以知识点详情页的视频区域是空的。
- **视频路径有两套写法**：`VideoManager.getVideoPath()` 拼的是 `android.resource://.../raw/xxx`，但详情页实际用 `assets.openFd()` 读，两者对不上。目前能跑的只有 assets 那条路。
- **两个页面没接入导航**：`SettingsScreen` 和 `LatexTestScreen` 写好了但没有任何路由指向它们，属于死代码。
- **Dify 是唯一的外部依赖**：换服务商只需改 `config.properties` 与两个 `*ApiService` 的请求体格式。

---

## 后续计划

- [ ] Room 落地（依赖已声明，代码还没接）
- [ ] 清掉未使用的依赖：Retrofit / Media3 / Accompanist
- [ ] 补回 SettingsScreen 的导航入口，或删掉死代码
- [ ] 视频路径统一到 assets 一套
- [ ] 知识点数据外置为 JSON，支持热更新
- [ ] 单元测试覆盖 `KnowledgePointManager`

---

## 许可证

[MIT](LICENSE) © 2025 MMiter
