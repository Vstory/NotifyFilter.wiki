# 构建

## 环境

- Android Studio Ladybug+ / JDK 21
- AGP 9.4.1、Gradle 9.7.1、Kotlin 2.4.20
- `compileSdk 37`、`targetSdk 36`、`minSdk 33`（Android 13 起）
- 仅 arm64-v8a，R8 压缩

## 本地构建

```bash
git clone https://github.com/Vstory/NotifyFilter.git
cd NotifyFilter
./gradlew assembleRelease
```

开发分支为 `ui-miuix`（默认分支），`main` 用于承载应用内更新源 `latest.json`。

## 模型训练

训练脚本与样本位于 `training/`：

```bash
pip install -r training/requirements.txt
python training/train.py --extra training/data/*.csv --extra-weight 30
```

产物 `training/model_out/model.bin` 需拷入 `app/src/main/resources/model/` 后重新打包。

## CI 与发版

- `.github/workflows/build-ci.yml`：手动触发，可产出 debug / release 测试包，用于验证 R8 裁剪与签名配置。
- `.github/workflows/build-release.yml`：打标签触发正式发布，产出 `NotifyFilter.<版本>.<versionCode>.release.apk`，并在发布成功后回写 `main` 分支上的 `latest.json`（应用内更新源）。

签名通过仓库 Secrets 注入：`KEY_BASE64`、`SIGNING_STORE_PASSWORD`、`SIGNING_KEY_ALIAS`、`SIGNING_KEY_PASSWORD`。

## 测试

```bash
./gradlew test
```
