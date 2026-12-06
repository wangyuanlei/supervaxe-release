# Supervaxe 发布仓库（GitHub 镜像）

本仓库只存放 **Supervaxe 编译产物**（不含源码），供海外客户与服务器直接下载，不需要 Rust 工具链。
每个版本的安装包与升级包以 **Release 附件**形式提供，同目录 `releases/download/<tag>/<文件名>`。

- 主下载渠道（中国大陆）：Gitee 发布仓 `wangyuanlei2/supervexa-release`
- 镜像渠道（海外/备份）：本仓库 Releases

## 授权说明

- Supervaxe 采用 **机器码绑定授权**：每套部署首次启动生成唯一机器码，需按机器码签发 `license.key`。
- 未授权或授权不匹配时按免费版运行（仅 H5 渠道、单管理员），不是故障。
- 本仓库公开仅为方便下载产物；未经授权不得商用，请勿分发授权文件。

## 校验

每个包都附带同名 `.sha256` 文件。下载后请核对：

```bash
sha256sum -c supervaxe-v<版本>-linux-x86_64.tar.gz.sha256
```

升级客户端自身也会向官网签名接口核对校验值，镜像被篡改会被拒绝安装。

## 安装与升级

见官网文档中心：安装步骤（解压 → `./supervaxe init` → 申领授权 → `./supervaxe.sh start`）与
容器化部署（Docker Compose 整套起服）。
