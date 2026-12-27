<h1 align="center"><strong>重要免责声明</strong></h1>

<h2 align="center"><strong>本项目存在较高法律、账号、隐私和车辆安全风险。使用前请完整阅读本声明。</strong></h2>

<p>
  <strong>
    本仓库是个人修改版（fork），非官方项目。本项目不是 问界、享界、智界、尚界、尊界、华为、AITO、华为乾坤或鸿蒙智行官方项目，也未获得上述品牌、厂商或平台的授权、认可或支持。
    本项目仅用于个人 Home Assistant 集成开发、技术验证和学习研究。车辆属于高风险联网设备，相关数据可能涉及车辆安全、隐私数据、云端服务规则以及辅助驾驶相关场景。
    任何使用、传播、修改或部署行为均由使用者自行判断并承担全部责任。
  </strong>
</p>

<p>
  <strong>
    请勿将本项目用于商业用途、批量调用、绕过限制、未授权账号、未授权车辆、公开服务或任何可能违反法律法规、平台规则、车辆服务条款的用途。
    请勿公开日志、诊断文件、Home Assistant 存储文件、备份、账号信息、车辆信息、位置数据、截图或任何敏感凭据。
  </strong>
</p>

---

<p align="center">
  <img src="custom_components/huawei_auto_cloud/brand/icon.png" alt="Huawei Auto Cloud" width="160" />
</p>

<h1 align="center">Huawei Auto Cloud</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Home%20Assistant-Custom%20Integration-41BDF5" alt="Home Assistant Custom Integration" />
  <img src="https://img.shields.io/badge/status-experimental-orange" alt="Experimental" />
  <img src="https://img.shields.io/badge/build-personal%20fork-lightgrey" alt="Personal Fork" />
</p>

<p align="center">
  <em>本仓库为个人修改版（fork），非官方项目，与任何品牌、厂商或平台无关。上游项目见文末“致谢与上游项目”。</em>
</p>

## 支持车型

下表的车型分类以[鸿蒙智行官网](https://hima.auto/)各品牌页面为准；“接入状态”仅表示本集成当前经验证的实际能力，不代表对同品牌全部车型或年款的支持承诺。

| 品牌 | 官网当前车型/系列 | 本集成当前接入状态 |
| --- | --- | --- |
| 问界 | M5、M6、M7、M8、M9 | **已接入**：M5（`SERES-X1`、`SERES-X1-23-H`、`SERES-X1-24-U`、`SERES-X1-24-C`、`SERES-X1EV-24-C`）、M6（`AITO-A15`）、M7（`SERES-F1`、`SERES-F1EV-L`、`SERES-F1-24-H`、`SERES-F1-24-U`）、M8（`SERES-F3`、`SERES-F3EV`）、M9（`SERES-F2`、`SERES-F2-A`） |
| 享界 | S9、S9T、G9 | **已接入**：S9T 纯电Max（`C72KS`） |
| 智界 | S7、R7、V9 | **已接入**：S7（`EH3`）、R7（`EHY`、`EHY-REEV`、`EHY-REEV-2025MY`、`EHY-2025MY`、`EHY-2026MY1`） |
| 尚界 | H5、Z7、Z7T | **已接入**：H5（`SAIC-H5`） |
| 尊界 | S800、V800、V680 | **已接入**：S800（`CYC011-REEV`） |

经实车验证，2026 年及以后年款（含 2026 年）的车型，以及尊界品牌的车辆控制采用独立安全模型。**本项目尚未实现这些受保护控制，因此不会为其发布控制实体。**

## 快速上手

### 1. 安装

将 `custom_components/huawei_auto_cloud` 复制到 Home Assistant 配置目录：

```text
/config/custom_components/huawei_auto_cloud
