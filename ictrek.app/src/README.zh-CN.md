# V-Burst VOS 应用

升级时保留应用存储，为旧 `amd` 和 `arm` 分别选择 `amd-cpu` 和 `arm-cpu`。通过 VOS API 升级时显式传入新 `profiles`。回退时选择旧版本对应选项。应用 API 保持一致。

在 VOS 的「应用管理 → 应用抽屉 → V-Burst」分组中打开「API 接入指南」。

V-Burst 提供基于 aria2 的下载任务管理 Web UI。

## 访问方式

安装后通过平台侧边栏进入，页面由 VOS 网关代理到：

```text
/app/com.ictrek.motrix-next/
```

应用不需要宿主机外映端口。

## 数据持久化

安装时只选择一个 V-Burst 公共根目录：

```text
${MOTRIX_SHARED_PATH:-/data/vos_workspace/motrix}
```

下载文件和 aria2 会话状态放在该根目录的 `downloads/` 子目录，容器内映射路径为 `/downloads`，aria2 session 文件为 `/downloads/.aria2/aria2.session`。`MOTRIX_SHARED_PATH` 使用 `com.ictrek.download.storage` 共享提示，其他应用声明相同 hint 后可选择同一个公共目录。

在使用 Traefik v3 的 VOS 上，从浏览器直接打开应用根地址会跳转到 VOS 应用页面。嵌入页面和 API 请求沿用原有路由。

## 离线启动与存储

离线启动需要本机已缓存所选平台的镜像，且原存储已挂载并可写。应用会自动重建临时运行目录。请保留数据中的隐藏文件 .vos-volume-id。若日志出现 VOS storage not ready，请恢复原存储和标记后重新启用应用。离线时依赖外网的功能仍需联网。API、端口和认证方式保持不变。 请确保选定的共享目录下已有 downloads 子目录。 首次启动中断后，若数据目录里只有空的 .vos-volume-id，且独立校验文件尚未生成，应用会在下次启动时自动恢复。若已有其他数据或校验文件不匹配，请保留现场并核对原存储卷，切勿删除标记。
