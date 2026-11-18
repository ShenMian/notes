---
icon: simple/gnome
---

# GNOME 相关

## 分数倍缩放 (Fractional scaling)

**关键字**: HiDPI.

自 **GNOME 50** 起, 分数倍缩放已正式脱离实验性状态并默认启用, 可直接在 `Settings | Displays | Scale` 中选择分数倍缩放倍率.  
同时 GTK 4.14+ 已通过 Wayland 的 `wp_fractional_scale_v1` 协议原生支持分数倍缩放, 大部分现代 GNOME 原生应用已不再需要通过超采样降采样渲染; 但部分旧版 GTK3 或 XWayland 应用仍可能出现模糊.

对于仍在使用 **GNOME 49 及更早版本**的用户, 可按以下方式手动开启实验性分数倍缩放:

- **GNOME 47 – 49**:

    ```sh
    gsettings set org.gnome.mutter experimental-features '["scale-monitor-framebuffer", "xwayland-native-scaling"]'
    ```

- **GNOME 46 及以下版本**:

    ```sh
    gsettings set org.gnome.mutter experimental-features "['scale-monitor-framebuffer']"
    ```

禁用实验性特性:

```sh
gsettings reset org.gnome.mutter experimental-features
```

## 插件

| 名称            | 描述                                 |
| --------------- | ------------------------------------ |
| [Blur my Shell] | 添加模糊透明等视觉效果.              |
| [TopHat]        | 显示 CPU/内存/网络/外存使用率等信息. |
| [GSConnect]     | KDE Connect.                         |

[blur my shell]: https://extensions.gnome.org/extension/3193/blur-my-shell/
[tophat]: https://extensions.gnome.org/extension/5219/tophat/
[gsconnect]: https://extensions.gnome.org/extension/1319/gsconnect/

## 无线投屏

```sh
pamac build gnome-network-displays
```

## 故障排除

### GNOME Terminal 上程序颜色显示异常

勾选 `Profile | Colors | Palette | Show bold text in bright colors`.

### 桌面显示异常

比如任务栏被桌面遮挡, 可以从 Layouts 中重新设置桌面布局, 便可恢复正常.

## 默认文件管理器

打开文件夹的默认程序被设置为 VSCode.

```sh
xdg-mime default org.gnome.Nautilus.desktop inode/directory
xdg-mime query default inode/directory
```

## 参见

- [GNOME Project Handbook](https://handbook.gnome.org/).
- [GNOME 插件管理](https://extensions.gnome.org/): 安装插件后可以直接利用浏览器管理 GNOME 插件.
