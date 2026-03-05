## 构建与二次开发

本页面介绍如何在本地构建 AuthWithQq 插件，以及对源码进行二次开发的基础流程。

---

## 1. 项目结构与构建工具

- 构建工具：**Gradle**
- 主要脚本：
  - `build.gradle`
  - `gradlew` / `gradlew.bat`（Gradle Wrapper）

从 `build.gradle` 可见：

- 使用 Java 21 进行编译；
- 依赖 Paper API（例如 `io.papermc.paper:paper-api:1.21.1-R0.1-SNAPSHOT`）；
- 使用 Shadow 插件打包（`shadowJar`），并关闭了默认 `jar` 任务。

---

## 2. 准备开发环境

1. **安装 JDK**
   - 安装 **Java 21 或更高版本** 的 JDK；
   - 配置好 `JAVA_HOME` 与 `PATH` 环境变量。

2. **获取源码**
   - 克隆仓库：
     - `git clone <仓库地址>`
   - 或在 GitHub 上下载 ZIP 后解压。

3. **导入 IDE**
   - 推荐使用：
     - IntelliJ IDEA（推荐）；
     - Eclipse / VS Code + Gradle 插件等。
   - 以 Gradle 项目方式导入，等待依赖下载完成。

---

## 3. 使用 Gradle 进行构建

在项目根目录下运行：

```bash
./gradlew build
```

Windows 环境也可以使用：

```bash
gradlew.bat build
```

构建成功后：

- 生成的插件 JAR 位于：
  - `build/libs/`
- 一般文件名类似：
  - `AuthWithQq-1.11-SNAPSHOT.jar`（具体版本以 `build.gradle` 中 `version` 为准）

将该 JAR 放入 Minecraft 服务器的 `plugins` 目录即可使用。

---

## 4. Shadow 打包与发布

在 `build.gradle` 中可见：

- 使用了 `com.gradleup.shadow` 插件；
- 禁用了默认 `jar` 任务，改用 `shadowJar` 结果：

```groovy
shadowJar {
    archiveClassifier.set('')
    relocate 'io.papermc.lib', 'shadow.io.papermc.paperlib'
}

jar.enabled = false
assemble.dependsOn(shadowJar)
```

这意味着：

- `build` 任务完成后，会生成一个已经携带依赖的最终 JAR；
- 直接把该 JAR 部署到服务器即可。

项目中还定义了一个简易的 `release` 任务，用于在非 SNAPSHOT 版本时对 JAR 做重命名（根据实际仓库需要使用）。

---

## 5. 降低 API 版本（适配旧服务端）

如果你需要在较旧的 Minecraft 服务端版本（如 1.16.5、1.12.2）上运行此插件，通常需要：

1. 修改 `build.gradle` 中的 Paper API 依赖版本，例如：
   - 将 `1.21.1-R0.1-SNAPSHOT` 改为适配你目标版本的 Paper API；
2. 根据编译报错情况，调整代码中使用的 API 调用（低版本可能缺少某些新特性）；
3. 重新构建插件，并在目标版本的测试服中进行充分测试。

> 警告：不建议在生产环境中直接使用未经充分测试的“降版本”构建。

---

## 6. 代码规范与静态检查

在 `build.gradle` 中启用了：

- Checkstyle（代码风格检查）；
- SpotBugs + FindSecBugs（静态代码/安全扫描）。

其中部分任务可能被临时关闭（例如 `spotbugsMain.enabled = false`），你可以根据团队需要开启或调整这些检查。

建议在提交前至少保证：

- 项目能成功编译通过；
- 主要的单元测试（若有）能正常通过；
- 不引入明显的 Checkstyle 严重违规。

---

## 7. 贡献与协作

如果你希望向项目提交改进或新特性，推荐流程：

1. Fork 仓库到自己的 GitHub 账户；
2. 在本地新建分支进行开发；
3. 完成修改后：
   - 运行 `./gradlew build` 确认构建通过；
   - 简要自测主要功能；
4. 在 GitHub 提交 Pull Request（PR）：
   - 说明改动内容；
   - 标注可能影响的功能模块。

同时，建议遵循仓库中已有的：

- `CONTRIBUTING.md`；
- `CODE_OF_CONDUCT.md`；

以保持社区协作友好、有序。

