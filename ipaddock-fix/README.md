# 程序坞 · iPad（修复版）3.1.1 — jinsb 源

F1Z 的 iPadDock（`com.xiemu.ipaddock` v3.1）修复版，修复 App 资源库卡死与手势丢失，供 jinsb 使用。
本目录是独立的 jinsb 源，与仓库根目录的其他源无关。

## 上游

- 原作者：F1Z
- 上游项目：`Xiemu129/jinsb-tweaks` 中的 `com.xiemu.ipaddock`「iPad 程序坞」v3.1
- 本目录仅包含修复后的 v3.1.1 包与源索引，版权归原作者所有。

## v3.1.1 修复内容

1. 移除对 `SBSystemGestureManager` `addGestureRecognizer:withType:` 的系统手势屏蔽。
2. 移除 `createModalLibraryController` / `setModalLibraryController`（修复 App 资源库卡死）。
3. 移除 `applyDock()` 中无条件的 `ensureModalLibrary()` 调用；开关关闭时不再强行初始化资源库。
4. 资源库按钮改用 iPhone 原生的 `overlayLibraryViewController` / `presentLibraryFromOverlayControllerAnimated:` 打开。

## 在 jinsb 中使用

在 jinsb → Sources 中添加源地址：

```
https://raw.githubusercontent.com/mitang-tal/clock-diag/main/ipaddock-fix/repo.json
```

然后安装「程序坞 · iPad（修复版）」v3.1.1。打开 Tweaks 页的开关；如果程序坞没有出现，请重新 Inject 一次。

## 目录内容

| 文件 | 说明 |
| --- | --- |
| `repo.json` | jinsb 源索引 |
| `packages/com.xiemu.ipaddock-3.1.1.json` | 包文件（id `com.xiemu.ipaddock`，version `3.1.1`），路径相对 `repo.json` 解析 |

`repo.json` 中记录的 sha256：`e54fecfc2fac67b9f39726eb8ff115464b7caa1a3aac7a90f4800e916d6305e8`
