# pdfforge（纸匠）

> 中文软件名「**纸匠**」——以纸为料的匠人，把 PDF 当工件打磨。
> pdfforge is a fork of Stirling-PDF, extended with ideas and code from BentoPDF and SnapOtter.

pdfforge 是一个自托管的 PDF 工具平台，目标：**一个发行物覆盖 PDF 全部高频操作，全程开源免费**。

- 基于 [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) 的 MIT core（剔除全部专有模块）
- 融合 [BentoPDF](https://github.com/alam00000/bentopdf) 的浏览器端编辑能力（文字编辑/表单/书签等）
- 融合 [SnapOtter](https://github.com/snapotter-hq/SnapOtter) 的图片基础工具

## 许可

本项目以 **[GNU AGPL-3.0](LICENSE)** 发行。Portions of this software derive from Stirling-PDF (MIT License, Copyright (c) 2025 Stirling PDF Inc.)，其代码在本项目的 AGPLv3 条款下再分发。

## 开发

```bash
task dev                    # 后端 + 前端并发起（自由端口）
task backend:dev:bundled    # 单服务模式：前端打进后端 ：8080
task check                  # 质量门（lint / typecheck / test）

# 全量打包（含前端，需 task CLI 在 PATH）
./gradlew :stirling-pdf:bootJar -PbuildWithFrontend=true
```

运行时要求 **JDK 25**（见 `gradle.properties` 的 `org.gradle.java.home` 与上游 CI 配置）。

## 致谢

- [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) 及其社区
- [BentoPDF](https://github.com/alam00000/bentopdf) / [SnapOtter](https://github.com/snapotter-hq/SnapOtter)
- 上游依赖：PDFBox, LibreOffice, Tesseract, qpdf 等开源工具链
